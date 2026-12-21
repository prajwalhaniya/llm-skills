# Python Performance

Read this when writing or reviewing performance-sensitive Python code: request handlers, DB access, data pipelines, and anything on a hot path.

## Contents
1. Measure before optimizing
2. Don't block the event loop
3. Avoid N+1 queries
4. Pool and reuse connections
5. Cache computed or fetched results
6. Choose the right data structure
7. Push hot numeric loops out of pure Python
8. Watch startup and import cost

## 1. Measure before optimizing

- Profile before changing anything. `py-spy` is a sampling profiler that attaches to a running process with no code changes and is safe to run against production for a few seconds — use it to find where time actually goes before guessing.
- `cProfile` for a deterministic, code-level breakdown during development; `line_profiler` once a specific function is implicated, to see which line inside it is slow; `scalene` when you need CPU, memory, and GPU time together in one pass.
- Nothing here is optional for anything beyond a trivial hot path — "this feels slow" is not evidence, and the actual bottleneck (a query, not the loop you assumed) is often somewhere other than where intuition points.

## 2. Don't block the event loop

- If the service is async (FastAPI, an asyncio worker), any single synchronous CPU-heavy operation on the request path — large JSON encode/decode, image processing, heavy regex, compression, hashing — blocks every other concurrent request on that worker for its duration, not just the one that triggered it. See `concurrency.md` §5 for the full reasoning.
- Offload it with `asyncio.to_thread`, a `ProcessPoolExecutor`, or a background job queue (Celery, `arq`, RQ) and return quickly (202 + poll/webhook, or a job id) instead of holding the request open.

## 3. Avoid N+1 queries

- Looping over a result set and issuing one query per item turns a single request into N+1 round trips to the database — latency scales with result size instead of staying flat. This is the single most common performance bug in ORM-backed code.
- Django: `select_related` (SQL join, for forward foreign keys / one-to-one) and `prefetch_related` (separate batched query, for reverse FK / many-to-many) collapse the N+1 into a fixed number of queries.
- SQLAlchemy: `joinedload`/`selectinload` in the query do the equivalent.
- Turn on query logging in development (Django Debug Toolbar, SQLAlchemy's `echo=True`) to catch an N+1 before it ships — it's far easier to spot in a request log showing 200 identical queries than to notice from the code alone.

```python
# Avoid: one query per order
for order in orders:
    order.customer = Customer.objects.get(id=order.customer_id)

# Prefer: one query for all of them
orders = Order.objects.select_related("customer").all()
```

## 4. Pool and reuse connections

- Create the DB engine/pool, HTTP client (`httpx.Client`/`AsyncClient`), and cache client once at module or application-startup scope, and reuse them across requests — not a fresh connection per request, which adds connect/TLS/auth latency to every call and can exhaust the database's max-connections limit under load.
- Size the pool to the database's connection limit, not to expected request volume — an oversized pool from many worker processes is a common way to accidentally exhaust a managed database's connection cap.

## 5. Cache computed or fetched results

- `functools.lru_cache` for in-process memoization of a pure, hot function with a small, hashable input space — be deliberate about `maxsize` (unbounded caches can leak memory) and don't cache a function whose output depends on mutable state the cache can't see.
- Redis/Memcached for anything that needs to be shared across processes or survive a restart — an `lru_cache` is local to one worker process and invisible to the others.
- Decide the invalidation strategy up front (TTL, explicit invalidation on write, or both) rather than bolting it on after a stale-data bug — a cache without a stated invalidation story is a liability, not a feature.

## 6. Choose the right data structure

- Membership checks: `x in some_set`/`x in some_dict` is O(1); `x in some_list` is O(n). A hot membership check against a list that's built once and checked many times should be a `set`.
- `collections.deque` for queue-like `append`/`popleft` — a plain `list.pop(0)` is O(n) because every remaining element shifts.
- `collections.Counter`/`defaultdict` over manual "check key, initialize if missing" loops.
- `@dataclass(slots=True)` cuts per-instance memory and attribute-access overhead when there are many instances of a class — worth it once instance count gets large, unnecessary for a handful of long-lived objects.
- Build strings with `"".join(parts)`, not repeated `+=` concatenation in a loop — each `+=` on an immutable `str` allocates a new string.

## 7. Push hot numeric loops out of pure Python

- A tight per-element loop doing numeric work in pure Python is slow by construction — the interpreter overhead per iteration dwarfs the actual arithmetic. Vectorize with NumPy (operate on whole arrays, not Python `for` loops over elements) wherever the problem is expressible that way.
- For tabular data at scale, `polars` is substantially faster than `pandas` on larger datasets and has a more predictable, Rust-backed performance model — worth defaulting to on new data-pipeline work rather than reaching for `pandas` out of habit.
- Once a specific pure-Python function is profiled as the actual bottleneck and can't be vectorized, `Cython`, `numba` (`@njit`), or a small Rust extension via `PyO3` are the escalation path — reach for them only after profiling identifies a real hot function, not preemptively.

## 8. Watch startup and import cost

- Importing a heavy, rarely-used dependency at module top-level pays its import cost on every process start, even for code paths that never use it. Lazy-import it inside the function that actually needs it when import cost matters — CLI tools, Lambda/cloud-function cold starts, anything short-lived.
- `python -X importtime your_script.py` prints a breakdown of what's slow to import — use it before guessing which dependency is the culprit.
- Keep a serverless/Lambda handler's import list minimal; cold-start import time is directly billed and directly visible in latency, unlike a long-lived server process where it's a one-time cost amortized over the process's life.
