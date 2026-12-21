# Python Project Structure

Read this before laying out a Python package's folders, choosing a web framework, picking a dependency manager, or designing config.

## Contents
1. Use the src layout
2. Organize by component, not by technical layer
3. Choose the framework deliberately
4. Layer each component: entry-points, domain, data-access
5. Dependency management: lockfiles and virtual environments
6. `pyproject.toml` as the single source of truth
7. Config: typed, validated, fail-fast

## 1. Use the src layout

- A flat layout (`my_service/` sitting next to `pyproject.toml`, no wrapping folder) lets `import my_service` succeed from the repo root purely because the current directory is on `sys.path` — even if the package was never actually installed. Tests pass locally and then fail the moment the package is built, installed elsewhere, or run from a different working directory.
- The `src/` layout removes the package from the repo root, so nothing imports it accidentally. The only way to get `my_service` on the path is `pip install -e .`, which is exactly how it'll be installed in CI and production too — tests then exercise the real installed package, not an accidental shortcut.

```
my-service/
├─ src/
│  └─ my_service/
│     ├─ __init__.py
│     └─ ...
├─ tests/
├─ pyproject.toml
└─ uv.lock
```

## 2. Organize by component, not by technical layer

- Grouping by technical role (`views/`, `models/`, `serializers/`) feels tidy at first but means every feature change touches several far-apart folders, and nothing enforces a boundary between features.
- Split the codebase into self-contained business components (orders, users, payments), each owning its own API, logic, and data access. Other components call it through its public interface, never reach into its internals.
- Litmus test: does the top-level package layout describe the business domain, or the framework? Django's app-per-feature convention already nudges toward this — lean into it rather than collapsing every app into one `models.py`.

```
src/my_service/
├─ orders/        (api.py, service.py, repository.py, models.py)
├─ users/
├─ payments/
└─ shared/        (cross-component generic code: logging, auth, db session)
```

## 3. Choose the framework deliberately

- **FastAPI** — async-first, validation and serialization driven directly by type hints (Pydantic), automatic OpenAPI docs. Pick it for new services, I/O-heavy workloads, and teams that want type safety enforced at the boundary without extra ceremony.
- **Django** — the most batteries included: ORM, migrations, admin panel, auth, forms. Highly opinionated, synchronous by default (async views exist but much of the ecosystem assumes sync). Pick it for content-heavy or admin-heavy apps, or teams that want one blessed way to do everything; pair with Django REST Framework for APIs.
- **Flask** — minimal and unopinionated, with the largest extension ecosystem; synchronous by default. Pick it for small services, prototypes, or when you want to assemble your own stack piece by piece rather than take a framework's defaults.
- **Starlette/Litestar** — lighter-weight async frameworks than FastAPI, for teams that want async-native routing without Pydantic-driven validation baked in, or want more control over the request/response cycle.
- Don't pick by popularity alone — match it to team background and how much the app needs out of the box. A minimal framework on a team expecting a framework to supply validation/auth/structure means every missing concern gets reinvented ad hoc.

## 4. Layer each component: entry-points, domain, data-access

Inside every component, split by stage-of-request rather than by abstraction depth:

- **entry-points** — wherever a request enters (HTTP router/view, queue consumer, CLI command, scheduled job). Adapts the external payload into the app's internal shape, does first-pass validation, calls into `domain`, shapes the response. A few lines each.
- **domain** — framework-agnostic. Accepts and returns plain objects or dataclasses/Pydantic models, never a framework `Request`/`Response`. Holds services and business logic — this is where most development time should go.
- **data-access** — DB-only code (ORM queries, raw SQL, repository classes). Exposes an interface that returns domain objects, not ORM rows, so domain code stays persistence-agnostic.

```python
# Thin view — correct shape
@router.post("/orders")
async def create_order(payload: CreateOrderRequest) -> OrderResponse:
    order = await order_service.create_order(payload)
    return OrderResponse.model_validate(order)
```

- Payoff: the same `order_service.create_order` can serve an HTTP request, a queue message, or a CLI command without rewriting it, and swapping Flask for FastAPI only touches the entry-point layer.

## 5. Dependency management: lockfiles and virtual environments

- Always install into a virtual environment, never into the system Python. Several distros now refuse a bare `pip install` outside one (PEP 668, "externally-managed-environment") precisely because it causes real breakage — don't work around that with `--break-system-packages`.
- Pick one dependency manager deliberately and commit its lockfile: `uv` (fast, increasingly the default recommendation), `poetry` (mature, widely adopted), or `pip-tools`' `pip-compile` layered on plain `pip`. Don't mix two in the same repo.
- Commit the lockfile (`uv.lock`, `poetry.lock`, a compiled `requirements.txt`). `pyproject.toml`'s version ranges alone don't pin what's actually installed — the lockfile is what makes a CI build and a production install resolve to the exact same versions.
- Separate dependency groups: runtime deps vs. dev/test tooling (`[dependency-groups]` in `pyproject.toml`, or Poetry's `--group dev`), so a production install doesn't pull `pytest`, `mypy`, or `ruff`.

## 6. `pyproject.toml` as the single source of truth

- `pyproject.toml` (PEP 621) replaces the old `setup.py` / `setup.cfg` / loose `requirements.txt` sprawl — package metadata, dependencies, build backend, and most tool config (`ruff`, `mypy`, `pytest`) live in one file.
- Pin a minimum supported Python version explicitly (`requires-python = ">=3.11"`) — don't let the effective minimum drift based on whichever interpreter happens to be on a contributor's machine.

```toml
[project]
name = "my-service"
requires-python = ">=3.11"
dependencies = ["fastapi>=0.115", "pydantic-settings>=2.4"]

[dependency-groups]
dev = ["pytest", "ruff", "mypy"]

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"
```

## 7. Config: typed, validated, fail-fast

- Read environment/config values in exactly one place and export a validated, typed settings object — don't scatter `os.environ.get("X", "default")` across the codebase, which hides what's actually configurable and makes it impossible to see every required key in one place.
- Use `pydantic-settings` (or a comparable typed-config library) so a missing required variable crashes immediately at startup with a clear message, not three requests later with a cryptic `KeyError` or `None`-typed bug.

```python
class Settings(BaseSettings):
    database_url: str
    redis_url: str
    debug: bool = False

    model_config = SettingsConfigDict(env_file=".env")

settings = Settings()  # raises at import time if a required var is missing
```

- Treat `.env` as a local-dev convenience only — real environments (CI, staging, prod) should inject actual environment variables, not ship a `.env` file into the deployment artifact.
