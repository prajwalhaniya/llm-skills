# Python Production Readiness

Read this before deploying a Python service to production, hardening one already running there, or reviewing a PR that touches deployment/ops config.

## Contents
1. Python version and dependency locking
2. ASGI/WSGI servers and worker models
3. Statelessness
4. Structured logging and correlation IDs
5. Health checks and graceful shutdown
6. Monitoring and APM
7. Memory and resource limits
8. Production checklist

## 1. Python version and dependency locking

- Run a maintained, non-EOL Python version in production (check the official end-of-life schedule) and pin it explicitly (`requires-python` in `pyproject.toml`, a `.python-version` file) — don't let the effective version drift based on whatever interpreter happens to be on a base image.
- Install from the committed lockfile with a command that fails loudly on drift: `uv sync --frozen`, or `poetry install --sync`, rather than a loose `pip install -r requirements.txt` that silently re-resolves versions if the lockfile and `pyproject.toml` disagree.

## 2. ASGI/WSGI servers and worker models

- Never run a framework's development server in production (`flask run`, `python manage.py runserver`, `uvicorn` with `--reload`). These are explicitly documented as unsuitable for production — single-threaded or lightly concurrent, no process management, verbose debug output.
- Use a real production server: **Gunicorn** for WSGI apps (Flask, Django), typically paired with **Uvicorn** workers for ASGI apps (`gunicorn -k uvicorn.workers.UvicornWorker`), or a plain **Uvicorn**/**Hypercorn** process for an ASGI-only app with no WSGI parts.
- Worker count: `(2 × core_count) + 1` is the standard starting point for synchronous (WSGI) workers. For async (Uvicorn) workers, fewer processes are usually needed since one process handles many concurrent connections through the event loop — size by measured throughput, not by copying the sync formula.
- Put a reverse proxy (nginx) in front for TLS termination, static files, and request buffering — same reasoning as any other backend stack: the app server shouldn't do this itself.

## 3. Statelessness

- Treat every worker process as disposable — killing and restarting any one of them should lose no data and affect no other in-flight request.
- Common violations to check for: uploaded files written to local disk instead of object storage (S3, Blob Storage); sessions stored in an in-process dict instead of Redis/a shared store; an in-process cache (`lru_cache`, a module-level dict) assumed to be shared across requests.
- The specific Python trap: each Gunicorn/Uvicorn **worker is a separate process with its own memory**. An in-process cache is *not* shared across workers — a value written by worker 1 is invisible to worker 3. If a cache needs to be consistent across workers, it has to live outside the process (Redis), not in a module-level variable.

## 4. Structured logging and correlation IDs

- Use `structlog` or stdlib `logging` configured with a JSON formatter (`python-json-logger`) — not bare `print()` or unstructured string messages — so log aggregators can query by field instead of grepping substrings.
- The application should only write to `stdout`/`stderr`. Routing logs to a file, Elasticsearch, or anywhere else is an infrastructure concern (a Docker log driver, a Kubernetes log collector); hardcoding a destination in app code breaks the moment the "server" is an ephemeral container.
- Attach a request/correlation ID to every log line in a request's call tree using `contextvars`, not thread-locals — an asyncio task is not a thread, so a thread-local silently fails to propagate across `await` boundaries the way a `ContextVar` does.

```python
import contextvars

request_id_var: contextvars.ContextVar[str] = contextvars.ContextVar("request_id", default="")

class RequestIdMiddleware:
    async def __call__(self, request: Request, call_next):
        request_id_var.set(request.headers.get("x-request-id", str(uuid4())))
        return await call_next(request)
```

## 5. Health checks and graceful shutdown

- Expose liveness and readiness as separate endpoints: `/healthz` answers "is this process up," `/readyz` answers "can it serve traffic right now" (DB reachable, cache reachable). A Kubernetes liveness probe tied to a flaky downstream dependency causes unnecessary restarts; readiness should fail there instead, pulling the pod out of the load-balancer rotation without killing it.
- On `SIGTERM`: stop accepting new connections, let in-flight requests finish within the grace period, close DB/connection pools, then exit. Uvicorn/Gunicorn handle the signal plumbing, but any shutdown hook you register (FastAPI `lifespan`, Django's `request_finished`) must actually close pools and flush buffers — a hook that does nothing means "graceful" shutdown isn't actually closing anything.

## 6. Monitoring and APM

- Sentry for error tracking and distributed tracing — low setup cost, catches unhandled exceptions in production even when nothing else does.
- `prometheus-client` exposing a `/metrics` endpoint scraped by Prometheus/Grafana, or a hosted APM (Datadog, New Relic) for teams that want managed dashboards and alerting without running the scraping infra themselves.
- At minimum, track the same four signals regardless of tool: **error rate**, **latency** (p50/p95/p99, not just average), **throughput**, and **saturation** (how close the service is to its resource ceiling). If an incident would only be discovered from a user complaint, monitoring isn't wired up yet.

## 7. Memory and resource limits

- Set a container memory limit and watch actual RSS against it — a memory leak in a long-lived worker process grows unbounded until the container is OOM-killed, potentially mid-request.
- Use Gunicorn's `--max-requests`/`--max-requests-jitter` to recycle workers periodically as a safety net against slow leaks — this bounds the damage, it does not fix an actual leak, and shouldn't be treated as a substitute for finding and fixing one.
- Profile memory with `tracemalloc` or `memray` when RSS grows unexpectedly, rather than guessing from symptoms alone.

## 8. Production checklist

Fast pass before calling a service production-ready:

- Pinned Python version, lockfile-driven install (`--frozen`/`--sync`), no bare `pip install -r` with loose ranges.
- Gunicorn/Uvicorn (or equivalent) in front — never a framework's dev server, never `--reload` in a deployed image.
- Stateless workers: no local-disk uploads, no in-process session/cache state assumed shared across workers.
- Structured JSON logs to stdout only, carrying a request/correlation ID via `contextvars`.
- Liveness and readiness checks are separate endpoints with different failure semantics.
- Error rate, latency percentiles, throughput, and saturation are all visible on a dashboard someone actually watches.
- `SIGTERM` triggers an actual graceful drain — in-flight requests finish, pools close — not an abrupt kill.
