# Python Testing

Read this when writing or reviewing tests for a Python service — unit, integration, or API-level.

## Contents
1. Name tests as a spec, structure them with AAA
2. Use pytest fixtures over `setUp`/`tearDown`
3. Parametrize instead of copy-pasting near-identical tests
4. Mock at the boundary, not the internals
5. Each test creates its own data
6. Property-based testing for edge cases
7. Markers and CI quality gates
8. Testing async code

## 1. Name tests as a spec, structure them with AAA

A test name is a requirements statement for someone who's never read the code. Pack the unit, the scenario, and the expectation into the function name rather than a generic `test_classify` that forces a reader into the body:

```python
def test_classify_customer_as_premium_when_spend_exceeds_500():
    customer = Customer(id=1, spent=505, joined=date.today())

    result = classify_customer(customer)

    assert result == "premium"
```

- Structure the body as Arrange-Act-Assert, even without comment banners — one build-the-scenario block, one call to the unit under test (usually one line), one assertion block.
- One logical assertion per test. Several unrelated assertions bundled into one test function usually means it's testing several behaviors at once — split it so a failure immediately says which behavior broke.
- Anti-pattern: `test_classify()` with five different customers and five assertions in one function body — a single failure gives no signal about which case broke without reading the whole thing.

## 2. Use pytest fixtures over `setUp`/`tearDown`

- `unittest`-style `setUp`/`tearDown` methods run unconditionally for every test in the class, even tests that don't need that setup, and can't be composed or parametrized cleanly.
- pytest fixtures are explicit dependencies: a test only gets the setup it actually asks for by naming the fixture as a parameter, and `yield` cleanly separates setup from teardown.

```python
@pytest.fixture
def db_session():
    session = Session()
    yield session
    session.rollback()
    session.close()

def test_create_order_persists_row(db_session):
    order = create_order(db_session, sku="ABC123")
    assert db_session.query(Order).count() == 1
```

- Share fixtures across a directory via `conftest.py` rather than importing them between test modules.
- Pick the narrowest scope that's correct (`function` by default; `module`/`session` only for genuinely expensive, read-only setup like spinning up a test container) — an overly broad scope is how state leaks between tests that look independent.

## 3. Parametrize instead of copy-pasting near-identical tests

Five copy-pasted test functions that differ in one input and one expected output are five places to update when the rule changes, and the actual variable under test is buried in each body.

```python
@pytest.mark.parametrize(
    "spend,expected",
    [(0, "regular"), (501, "premium"), (10_000, "vip")],
)
def test_classify_customer_by_spend(spend, expected):
    customer = Customer(id=1, spent=spend, joined=date.today())
    assert classify_customer(customer) == expected
```

Failures report which parameter set failed individually, and adding a new case is a one-line addition, not a copy-paste.

## 4. Mock at the boundary, not the internals

- Isolate the unit under test by intercepting the network call it makes (`respx` for `httpx`, `responses` for `requests`), not by patching your own code's internal method calls — mocking at the network boundary keeps the test exercising the real request-building logic instead of bypassing it.
- When mocking with `unittest.mock.patch`, patch the name *where it's looked up*, not where it's defined — `patch("my_service.orders.service.send_email")`, not `patch("my_service.email.send_email")`, if `service.py` imported it with `from my_service.email import send_email`.
- Prefer the `pytest-mock` `mocker` fixture over bare `unittest.mock.patch` as a context manager — it auto-reverts after the test, so a forgotten `stop()` can't leak a patch into the next test.

```python
def test_order_failure_notifies_admin(mocker, respx_mock):
    respx_mock.post("https://mailer.internal/send").mock(return_value=httpx.Response(202))
    mocker.patch("my_service.orders.service.charge_card", side_effect=PaymentDeclined())

    with pytest.raises(PaymentDeclined):
        create_order(sku="ABC123", customer_id=1)
```

- Downside: network-level mocking can't detect when the real collaborator's contract changes. Compensate with a small number of contract or end-to-end tests — don't rely on mocks alone for integration confidence.

## 5. Each test creates its own data

Shared, pre-seeded fixtures loaded once for a whole test session create coupling: tests start assuming records exist, and one test mutating that data breaks unrelated tests that happen to run after it.

- Each test creates exactly the data it needs, then acts on that data — never on data a different test left behind.
- For database tests, wrap each test in a transaction that rolls back afterward (`pytest-django`'s `db` fixture, or a manual savepoint) so writes never leak between tests regardless of execution order.
- Use a factory library (`factory_boy`, `polyfactory`) to build realistic objects tersely, rather than hand-writing every field of every test object or reusing a shared global instance.

```python
class OrderFactory(factory.django.DjangoModelFactory):
    class Meta:
        model = Order

    sku = factory.Sequence(lambda n: f"SKU{n}")
    status = "pending"

def test_cancel_order_sets_status(db):
    order = OrderFactory()
    cancel_order(order.id)
    order.refresh_from_db()
    assert order.status == "cancelled"
```

## 6. Property-based testing for edge cases

Example-based tests only cover the cases a human thought to write. For parsing, serialization, or any function with a wide input domain, `hypothesis` generates many inputs (including the edge cases people forget — empty strings, Unicode, negative numbers, boundary values) and shrinks a failure to a minimal reproducing example automatically.

```python
from hypothesis import given, strategies as st

@given(st.integers(min_value=0))
def test_classify_customer_never_crashes_on_any_nonnegative_spend(spend):
    customer = Customer(id=1, spent=spend, joined=date.today())
    assert classify_customer(customer) in {"regular", "premium", "vip"}
```

Reach for this on functions with genuinely wide or adversarial input spaces (parsers, validators, anything touching money or dates) — it's overkill for a function with two or three discrete branches that parametrize already covers.

## 7. Markers and CI quality gates

- Tag slow or integration-only tests with a custom marker (`@pytest.mark.slow`, `@pytest.mark.integration`) and register them in `pyproject.toml`/`pytest.ini` so `pytest -m "not slow"` gives a fast local loop while CI runs the full suite (`pytest -m ""`).
- Gate coverage in CI with `pytest-cov` and `--cov-fail-under=<threshold>` so a PR that drops coverage fails loudly instead of drifting down slowly.
- Run `ruff`/`mypy` as their own CI steps, separate from the test run — a lint or type failure shouldn't look like a test failure in the CI output, and either should be able to fail independently.

## 8. Testing async code

- Use `pytest-asyncio` (`asyncio_mode = "auto"` in config avoids needing `@pytest.mark.asyncio` on every test) to let `async def test_...` functions run directly.
- Test async FastAPI/Starlette routes with `httpx.AsyncClient` against the app's ASGI interface, not the synchronous `TestClient`, so the test actually exercises the async code paths (including anything scheduled with `asyncio.create_task` inside the request).

```python
async def test_create_order_returns_201(async_client: httpx.AsyncClient):
    response = await async_client.post("/orders", json={"sku": "ABC123"})
    assert response.status_code == 201
```
