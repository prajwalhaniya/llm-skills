---
name: python-expert
description: Use when designing, building, reviewing, or hardening a Python service, API, CLI, or package — FastAPI/Flask/Django apps, workers, data/ML pipelines, or anything headed to production or published to PyPI — including project/package structure, dependency management, error-handling architecture, testing strategy, concurrency (the GIL, asyncio, multiprocessing), performance, security, production readiness, and Docker. Covers architecture and operational decisions, not code formatting.
---

# Python Expert

A good Python service isn't just correct code: it's organized around the business domain, fails safely and visibly, is observable in production, resists common attacks, and uses the right concurrency model for the work it actually does. These references encode that, distilled from community-curated Python practice (PyPA packaging guidance, the CPython docs, and widely-adopted production patterns across FastAPI/Django/Flask deployments).

This skill covers **architecture and operational decisions**. For code-level style within a file — naming, type hints, comprehensions, docstrings, error messages — read the sibling `readable-code` skill's `references/python.md` instead. Read both when the task spans both levels; neither duplicates the other.

## Read the matching reference before acting

| Situation | Read |
|---|---|
| Laying out folders, picking a framework, choosing a dependency manager, designing config | `references/project-structure.md` |
| Designing how errors are classified, centralized, logged, and recovered from (not just `try/except` style) | `references/error-handling.md` |
| Writing or reviewing unit/integration tests, fixtures, mocking, CI gates | `references/testing.md` |
| Choosing between asyncio, threads, and processes; reasoning about the GIL; avoiding races | `references/concurrency.md` |
| Writing or reviewing code on a hot path: profiling, DB access, caching, data structures | `references/performance.md` |
| Auth, input validation, secrets, deserialization, dependency/SSRF risks | `references/security.md` |
| Preparing a service for production, or reviewing one already live (logging, monitoring, workers) | `references/production.md` |
| Writing or reviewing a Dockerfile for a Python service | `references/docker.md` |

Read every reference relevant to the task at hand — a "build me a production-ready API" request touches most of this table, not just one row. A narrow task (e.g. "add rate limiting") only needs the one matching row.

## Quick checklist

The highest-leverage items across all eight references, for a fast gut-check before deeper review:

- **Structure**: `src/` layout; organized by business component (`orders/`, `users/`), not technical role (`views/`, `models/`); one dependency manager with a committed lockfile; config loaded once through a validated, typed settings object.
- **Errors**: every error marked operational vs. programmer; a small exception hierarchy, not one subclass per case; one centralized handler per entry point (HTTP, queue, cron); exceptions chained with `raise ... from err`.
- **Testing**: descriptive `test_<unit>_<scenario>_<expectation>` names; AAA structure; each test creates its own data; external calls mocked at the network layer; `pytest.mark.parametrize` over copy-pasted tests.
- **Concurrency**: asyncio for I/O-bound fan-out, threads only for blocking I/O you can't make async, multiprocessing (or a native extension) for CPU-bound work — never asyncio expecting it to parallelize CPU-bound code.
- **Performance**: nothing optimized before it's profiled; no N+1 queries; connections and clients created once and reused; hot numeric loops pushed into vectorized/native code, not pure-Python iteration.
- **Security**: every external input validated with Pydantic (or equivalent) at the boundary; no `eval`/`exec`/`pickle.loads` on untrusted data; `yaml.safe_load` always; passwords hashed with argon2/bcrypt; secrets only in env vars/a vault.
- **Production**: a maintained, pinned Python version; `gunicorn`/`uvicorn` in front of the app, never the framework's dev server; stateless processes; structured JSON logs with a correlation ID; health and readiness checks separated.
- **Docker**: `slim`, not `alpine`, as the default base (wheel compatibility); multi-stage build; lockfile-driven install; exec-form `CMD`; non-root user; explicit image tags.

Each bullet is the one-line version — the matching reference has the reasoning, the failure mode it prevents, and a runnable example.
