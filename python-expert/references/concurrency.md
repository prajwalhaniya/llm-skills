# Python Concurrency

Read this when choosing or reviewing a concurrency model — asyncio, threads, or processes — or reasoning about whether the GIL actually matters for a given piece of code.

## Contents
1. The GIL: what it actually means
2. asyncio for I/O-bound concurrency
3. Threading is still useful despite the GIL
4. Multiprocessing for CPU-bound work
5. Don't mix blocking calls into async code
6. Avoiding shared-state bugs
7. Free-threaded Python and what changes
8. Picking the right model

## 1. The GIL: what it actually means

- CPython's Global Interpreter Lock lets only one thread execute Python bytecode at a time, even on a multi-core machine. It does **not** mean threads are useless — it means threads give no parallel speedup for CPU-bound pure-Python code.
- The GIL is released around blocking I/O (file, socket, most DB drivers) and inside many C-extension calls (NumPy's heavy lifting, for example) — so threads still deliver real concurrency, and sometimes real parallelism, for that class of work.
- Treat "is the GIL a problem here" as a question about what the code is actually waiting on, not a blanket rule — I/O-bound code barely notices it; tight pure-Python numeric loops are exactly where it bites.

## 2. asyncio for I/O-bound concurrency

- Best fit for high fan-out, I/O-bound workloads — many concurrent network calls, a web server handling many simultaneous requests. Single-threaded cooperative multitasking: no GIL contention between tasks, no locks needed for state only touched between `await` points.
- Use async-native libraries end to end inside async functions: `httpx.AsyncClient`, `asyncpg`/an async SQLAlchemy engine, `motor` for MongoDB — not their synchronous counterparts, which block the whole event loop for the duration of the call (see §5).

```python
async def fetch_all_rates(shipment_ids: list[str]) -> list[Rate]:
    async with httpx.AsyncClient() as client:
        responses = await asyncio.gather(*(client.get(f"/rates/{sid}") for sid in shipment_ids))
    return [Rate.model_validate(r.json()) for r in responses]
```

## 3. Threading is still useful despite the GIL

- Reach for threads when you have blocking, non-async I/O you can't swap for an async equivalent — a legacy synchronous SDK, a library with no async client — and need several such calls in flight at once.
- `asyncio.to_thread(...)` or a `ThreadPoolExecutor` lets you call a blocking function from async code without stalling the event loop, by running it on a worker thread instead.
- Also genuinely useful for CPU-bound calls into C extensions that release the GIL internally (much of NumPy, zlib, hashlib) — those specific calls do run in parallel across threads even though pure Python doesn't.

```python
async def resize_image(path: str) -> bytes:
    return await asyncio.to_thread(blocking_image_library.resize, path)
```

## 4. Multiprocessing for CPU-bound work

- The actual way to get CPU-bound parallelism in standard CPython — each process has its own interpreter and its own GIL, so N processes genuinely use N cores.
- Costs: inter-process communication and serialization overhead (arguments and results are pickled across the process boundary), higher memory (a full interpreter per process), and no shared mutable state without explicit shared memory (`multiprocessing.shared_memory`, a `Manager`).
- Use `ProcessPoolExecutor` for embarrassingly parallel CPU work — image processing, data transforms, report generation over a large batch. Not worth it for many small/fast tasks, where IPC overhead dominates the actual work.

```python
with ProcessPoolExecutor() as pool:
    results = list(pool.map(compute_expensive_metric, large_batch))
```

## 5. Don't mix blocking calls into async code

- A single synchronous call (`requests.get(...)`, `time.sleep(...)`, a blocking DB driver call) inside an `async def` route blocks the entire event loop for its duration — stalling *every other concurrent request* on that worker, not just the one that made the call. This is the same failure mode as Node's "don't block the event loop," and it's easy to introduce by accident when a library doesn't clearly document whether it's actually async.
- Fix by using the async-native equivalent library, or by wrapping the blocking call in `asyncio.to_thread`/a thread pool so the event loop stays free.
- Suspects to grep for inside `async def` functions: `requests.*`, `time.sleep`, `open()`/file I/O without `aiofiles`, synchronous ORM calls, `subprocess.run` without `asyncio.create_subprocess_exec`.

## 6. Avoiding shared-state bugs

- A mutable module-level global or cache shared across asyncio tasks or threads is the main source of concurrency bugs in Python services.
- For asyncio specifically: a read-modify-write split across an `await` point is a race even on a single thread, because another task can run during that `await` and observe or mutate the same state in between. `await` is a yield point, not just a syntax marker.
- For threads with genuine shared mutable state, the same discipline applies as in any language: name what a `threading.Lock` protects, hold it for the shortest scope that preserves correctness, and prefer a thread-safe queue (`queue.Queue`) or message passing over threads reading and writing shared fields directly.
- Never hold a lock across a blocking call or an `await` — it turns an unrelated slow operation into contention for everyone else waiting on that lock.

## 7. Free-threaded Python and what changes

- PEP 703 introduced an opt-in build of CPython without the GIL (`--disable-gil`), officially available starting with 3.13 and maturing through subsequent releases. It lets threads provide real parallel speedup for CPU-bound code without reaching for multiprocessing.
- As of recent releases it's still an opt-in build with a measurable single-threaded performance cost, and a large share of the C-extension ecosystem is still catching up on thread-safety guarantees under it. Track it for future CPU-bound workloads; don't depend on it as the default for anything shipping broadly yet.

## 8. Picking the right model

| Workload | Model |
|---|---|
| I/O-bound, want maximum concurrency, library has an async client | `asyncio` |
| I/O-bound, stuck with a synchronous-only library | threads (`asyncio.to_thread` / `ThreadPoolExecutor`) |
| CPU-bound (pure Python) | `multiprocessing` / `ProcessPoolExecutor`, or push the hot path into a native extension |
| CPU-bound, already in a C extension that releases the GIL | threads parallelize it for free |

Don't reach for `asyncio` to speed up CPU-bound numeric code — nothing is actually waiting on I/O, so there's no `await` point for other work to run during, and it won't parallelize anything.
