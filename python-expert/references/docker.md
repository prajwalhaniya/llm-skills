# Docker for Python Services

Read this when containerizing or reviewing a Dockerfile for a Python service.

## Contents
1. Prefer `slim` over `alpine` for Python
2. Multi-stage builds
3. Lockfile-driven, reproducible installs
4. PID 1 and signal forwarding
5. Build cache ordering
6. `.dockerignore`
7. Non-root user
8. Image tagging
9. Scan the final image

## 1. Prefer `slim` over `alpine` for Python

- `python:<version>-slim` (Debian-based, minimal) is the pragmatic default base image — much smaller than the full `python:<version>` image, without the compatibility trap `alpine` brings for Python specifically.
- Unlike Node, where `alpine` is usually fine, Python's `alpine` images use musl libc, and a large share of popular packages ship pre-built wheels only for glibc (NumPy, `psycopg2`, `pydantic-core`, `cryptography`, and more). On Alpine, pip falls back to compiling these from source — slow builds, a much larger set of build dependencies needed at build time, and occasional outright incompatibility. `slim` avoids this entirely for a modest size difference.

```dockerfile
FROM python:3.12-slim
```

## 2. Multi-stage builds

- Split "things needed to build" (a C compiler for any wheel without a prebuilt binary, the full dependency set including dev tools) from "things needed to run" (the installed virtual environment, application source). Only the final stage ships.

```dockerfile
FROM python:3.12-slim AS build
WORKDIR /app
RUN pip install --no-cache-dir uv
COPY pyproject.toml uv.lock ./
RUN uv sync --frozen --no-dev

FROM python:3.12-slim
WORKDIR /app
COPY --from=build /app/.venv /app/.venv
COPY src ./src
ENV PATH="/app/.venv/bin:$PATH"
CMD ["uvicorn", "my_service.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

- If a wheel genuinely needs compiling, install `build-essential`/`gcc` only in the build stage — never carry a compiler toolchain into the runtime image.

## 3. Lockfile-driven, reproducible installs

- Install with a command that fails loudly on drift between the lockfile and the manifest: `uv sync --frozen` (errors if the lockfile is out of date rather than silently re-resolving), or `pip install --no-deps -r requirements.txt` compiled with `pip-compile --generate-hashes` so pip verifies package hashes at install time.
- Avoid a bare `pip install -r requirements.txt` built from loose version ranges in CI/Docker — it can resolve a different transitive dependency version on every build, breaking the "builds are reproducible" guarantee that makes rollbacks and debugging trustworthy.

## 4. PID 1 and signal forwarding

- Use the exec form of `CMD` (`CMD ["uvicorn", "my_service.main:app", ...]`), never a shell-string form (`CMD uvicorn my_service.main:app ...`). The shell form runs a shell as PID 1 that does **not** forward `SIGTERM` to the actual Python process — the orchestrator's shutdown signal never arrives, and the process gets hard-killed after the grace period instead of shutting down cleanly.
- Gunicorn and Uvicorn both handle `SIGTERM` gracefully on their own once they actually receive it (stop accepting new connections, finish in-flight requests) — the exec-form `CMD` is what makes sure they receive it in the first place.

## 5. Build cache ordering

- Copy only `pyproject.toml` and the lockfile and run the dependency install *before* copying the rest of the source. Source changes on every commit; dependencies don't — this keeps the (slow) install step cached across most builds.

```dockerfile
COPY pyproject.toml uv.lock ./
RUN uv sync --frozen --no-dev
COPY src ./src
```

- Install OS-level packages (`apt-get install`) near the top of the Dockerfile, not interleaved with app steps, so they aren't reinstalled on every build.

## 6. `.dockerignore`

- Without a `.dockerignore`, a blanket `COPY . .` can pull `.env`, `.git`, local virtual environments, and compiled caches into the build context and from there into image layers.

```
.venv/
__pycache__/
**/*.pyc
.git
.env
.pytest_cache/
tests/
```

- Excluding bulky, irrelevant directories also shrinks the build context and improves cache reuse.

## 7. Non-root user

- Unlike the official Node images (which ship a ready-made `node` user), the official Python images don't include a pre-made unprivileged user — create one explicitly rather than running as root.

```dockerfile
RUN useradd --create-home --uid 1000 appuser
USER appuser
WORKDIR /home/appuser/app
COPY --chown=appuser:appuser . .
```

## 8. Image tagging

- `:latest` is just Docker's default tag, not "the newest version" — any build without an explicit tag silently overwrites it. Tag explicitly (semver, git SHA) and pin that exact tag in deployment manifests, so "what's running" is unambiguous and a rollback is just re-pointing to an older tag.

## 9. Scan the final image

- Dependency scanning at the code level (`pip-audit`) doesn't catch OS-level vulnerabilities (the base image's shell, OpenSSL, libc) or anything introduced during the build itself. Scan the assembled image with Trivy or Grype right before it ships, as a CI gate with a severity threshold (fail only on HIGH/CRITICAL) rather than drowning in low-severity noise.

```bash
trivy image company/my-service:1.4.2
pip-audit                           # catches pure-Python package CVEs image scanners sometimes miss
```
