# Python Error Handling (Operational)

Read this when designing or reviewing how a Python service classifies, raises, logs, and recovers from errors in production — not when styling a single `try`/`except` (see the `readable-code` skill's `python.md` for that: narrowest exception type, `logger.exception`, chaining).

## Contents
1. Operational vs programmer errors
2. Build a small exception hierarchy, not one subclass per case
3. Centralize handling at the boundary
4. Chain exceptions with `raise ... from`
5. Fail fast: validate input before business logic runs
6. Logging exceptions correctly
7. Don't let broad `except` clauses hide bugs
8. Async error handling: tasks, gather, exception groups

## 1. Operational vs programmer errors

Classify every error before deciding what to do with it — the two types demand opposite responses.

- **Operational errors**: known failure modes in a working system — a downstream API timed out, a user submitted invalid data, a DB connection dropped. The app is still structurally sound. Log it, respond with an appropriate status code, keep running.
- **Programmer errors**: bugs — an unexpected `KeyError`/`AttributeError`, a broken invariant, a corrupted in-memory cache. The process may now be in an inconsistent state. There's no safe way to "continue" — the reliable fix is to let it surface loudly (and, for a worker process, crash and restart with a clean slate) rather than paper over it.

Mark the distinction on the exception itself so a centralized handler can decide without re-deriving it, rather than guessing from the exception type alone:

```python
class AppError(Exception):
    def __init__(self, message: str, *, code: str, status_code: int = 500):
        super().__init__(message)
        self.code = code
        self.status_code = status_code
```

Treating every error as "log and move on" eventually lets a corrupted-state bug run for hours before anyone notices. Treating every error as fatal turns routine, expected failures (bad input, a flaky upstream) into unnecessary downtime.

## 2. Build a small exception hierarchy, not one subclass per case

Extend a single `AppError` base and differentiate failure modes with a handful of real subclasses that callers are actually expected to catch and branch on — not a bespoke class for every individual failure string.

```python
class NotFoundError(AppError):
    def __init__(self, message: str):
        super().__init__(message, code="not_found", status_code=404)

class ValidationError(AppError):
    def __init__(self, message: str):
        super().__init__(message, code="validation_error", status_code=422)
```

A dozen one-off subclasses that nothing ever catches by type is pure ceremony. Keep the hierarchy flat — one base, a handful of meaningful categories — and reach for a new subclass only when a caller genuinely needs `except SomeSpecificError` to do something different.

## 3. Centralize handling at the boundary

One place owns "what do we do with an error": logging it, firing a metric, shaping the response. Every entry point (HTTP router, queue consumer, scheduled job, CLI command) forwards into it instead of re-implementing the decision inline.

```python
@app.exception_handler(AppError)
async def handle_app_error(request: Request, exc: AppError) -> JSONResponse:
    logger.error("request failed", exc_info=exc, extra={"error_code": exc.code})
    return JSONResponse(status_code=exc.status_code, content={"detail": str(exc)})

@app.exception_handler(Exception)
async def handle_unexpected_error(request: Request, exc: Exception) -> JSONResponse:
    logger.exception("unhandled exception")
    return JSONResponse(status_code=500, content={"detail": "internal server error"})
```

The common mistake is writing this logic directly inside a view function. It works for that one route, but a Celery task or a management command has no view to pass through, so its errors silently get different (or no) treatment. If you find the same "log + classify + shape response" logic duplicated across a view, a task wrapper, and a CLI command, that's the smell this practice targets.

Whatever the handler sends back to the client, never include the traceback or the raw exception — see `security.md` for why.

## 4. Chain exceptions with `raise ... from`

Wrapping a low-level exception in a domain-specific one without `from` discards `__cause__`, so the traceback shown to whoever debugs it loses the original failure.

```python
try:
    response = client.get_rates(shipment)
except httpx.HTTPStatusError as err:
    raise CarrierRateError(f"Rate lookup failed for shipment {shipment.id}") from err
```

If an exception is deliberately not relevant (e.g. you're replacing it with a more specific error and the original really is noise), use `raise NewError(...) from None` explicitly — that's a conscious choice, not an accident of a bare `raise NewError(...)`.

## 5. Fail fast: validate input before business logic runs

Validate arguments and payloads at the top of a function or at the request boundary, and raise immediately on anything invalid — don't let bad input travel deep into the call stack before something breaks in a confusing, unrelated place.

- At a web boundary, let the framework do this for you: a Pydantic model on a FastAPI route (or DRF/Marshmallow serializer) rejects malformed input before the handler body ever runs.
- In plain functions, validate at the top and raise a specific `ValidationError`/`ValueError` rather than letting a malformed argument propagate until it causes a `TypeError` three calls deeper.

A function that silently proceeds with a missing or malformed value produces a bug that's much harder to trace back than one that raised on entry.

## 6. Logging exceptions correctly

- Use `logger.exception(...)` inside an `except` block — it captures the traceback automatically, unlike `logger.error(...)`.
- Attach context as structured fields (`extra={...}`), not string-interpolated into the message, so logs stay queryable.
- Log an error once, at the point it's actually handled — don't log-and-reraise at every layer on the way up, which produces the same failure duplicated N times in the log stream.

```python
try:
    save_order(order)
except OrderRepositoryError:
    logger.exception("order save failed", extra={"order_id": order.id})
    raise
```

## 7. Don't let broad `except` clauses hide bugs

- Never use a bare `except:` — it also catches `KeyboardInterrupt` and `SystemExit`, swallowing things that should propagate.
- Catch the narrowest exception type the call site can actually recover from. Reserve `except Exception` for the one top-level boundary (a worker loop, a request handler, a task runner) that must not crash the whole process over one bad unit of work — and even there, log it, never `except Exception: pass`.
- An empty or pass-only `except` block is a request to come back and read the logs later, except nothing was logged — treat it as a defect in review, not a stylistic nit.

## 8. Async error handling: tasks, gather, exception groups

- An exception raised inside a fire-and-forget `asyncio.create_task(...)` is not raised anywhere the caller can catch it — it's stored on the task and only surfaces (as a "Task exception was never retrieved" warning) once the task is garbage collected. Keep a reference to background tasks and either await them or attach a done-callback that logs failures.
- `asyncio.gather(*coros)` re-raises the first exception and cancels the others by default; pass `return_exceptions=True` only when partial failure is genuinely acceptable, and then check each result for an exception instance explicitly — don't let a swallowed exception look like a normal result.
- On 3.11+, prefer `asyncio.TaskGroup` for structured concurrency: if one child task fails, the others are cancelled automatically and the failure(s) surface as an `ExceptionGroup` at the `async with` boundary, instead of leaking an orphaned task the way `create_task` does.

```python
async with asyncio.TaskGroup() as tg:
    tg.create_task(fetch_orders())
    tg.create_task(fetch_customers())
# if either fails, the other is cancelled and the error propagates as an ExceptionGroup here
```
