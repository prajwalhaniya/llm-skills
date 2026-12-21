# Python Security

Read this when designing, implementing, or reviewing security for a Python service — input handling, secrets, deserialization, dependencies, or outbound requests.

## Contents
1. Common security checklist
2. Input validation
3. Never `eval`/`exec`/`pickle.loads` on untrusted input
4. SQL and NoSQL injection
5. Secret management
6. Password hashing
7. SSRF and safe outbound requests
8. YAML/XML deserialization
9. Secure headers and CORS
10. Dependency vulnerability scanning

## 1. Common security checklist

- **TLS everywhere.** Terminate HTTPS at the app or a reverse proxy; never accept plaintext HTTP for anything carrying auth or user data.
- **Timing-safe comparisons.** Use `hmac.compare_digest(a, b)` for comparing secrets, HMACs, or tokens. A plain `==` short-circuits on the first mismatching byte, leaking information via response timing.
- **Cryptographic randomness.** Use the `secrets` module (`secrets.token_urlsafe()`, `secrets.token_hex()`) for tokens, session IDs, and reset codes — never `random`, which is a predictable, non-cryptographic PRNG.
- **Auth (OWASP A2):** require MFA for privileged accounts, rate-limit login attempts, return a generic "invalid credentials" message that never reveals whether the username or password was wrong, prefer OAuth/OIDC over rolling your own.
- **Access control (OWASP A5):** least privilege per service account; never run infrastructure as a root/admin account; assign permissions to groups, not individual users.
- **Sensitive data (OWASP A3):** TLS-only, secrets in a vault (AWS KMS, HashiCorp Vault, GCP KMS), never log secrets, never store or render plaintext passwords.
- **Known vulnerabilities (OWASP A9):** scan dependencies and container images continuously, not just at audit time.
- **PII:** encrypt personally identifiable data at rest, know which data-protection law applies (GDPR, etc.).

## 2. Input validation

- Validate every external input (request body, query params, headers, CLI args, LLM tool-call arguments) against an explicit schema before any handler logic runs.
- Use Pydantic models at the boundary — FastAPI does this automatically from type-hinted parameters; for Flask/Django, validate explicitly with Pydantic, Marshmallow, or DRF serializers rather than ad-hoc `if` checks scattered through the view.
- Fail with a 4xx status on validation failure; never let unvalidated data reach a DB query, a shell command, or a template.

## 3. Never `eval`/`exec`/`pickle.loads` on untrusted input

- **`eval()`/`exec()` on any string influenced by user input is remote code execution** — there's no sanitization that makes this safe. If you need to evaluate a restricted expression (e.g. a formula field), use a dedicated safe-evaluation library with an explicit allowlisted grammar, not `eval`.
- **`pickle.loads()` on untrusted bytes is equally RCE** — pickle can instantiate arbitrary objects and execute arbitrary code via a crafted `__reduce__`. Never unpickle data from a source you don't fully trust (an external API, a user upload, a message from a queue another team controls). Use JSON or a Pydantic model for data interchange across any trust boundary instead.
- The same caution extends to `subprocess` with `shell=True` and untrusted input — shell metacharacters (`&&`, `;`, `|`) let an attacker chain arbitrary commands. Pass arguments as a list (`subprocess.run(["cmd", arg])`) rather than a single shell string, and avoid `shell=True` entirely when any part of the command is derived from input.

```python
# Never
pickle.loads(response.content)                 # RCE if response is attacker-influenced
eval(user_formula)                              # RCE

# Prefer
MyModel.model_validate_json(response.content)   # structured, no code execution
```

## 4. SQL and NoSQL injection

- Use parameterized queries always. An ORM (Django ORM, SQLAlchemy) parameterizes by default — the risk reappears the moment someone drops to raw SQL built with an f-string or `.format()` from user input, even in an "internal" script or a one-off migration.
- NoSQL is not immune: MongoDB operators like `$where` accept arbitrary JavaScript and can be injected with the same carelessness as string-built SQL if a query filter is built directly from unvalidated input.
- Rule of thumb: validate what you're about to query with, and let the data-mapping library handle escaping/parameterization — never build a query from raw string interpolation in either SQL or NoSQL.

```python
# Avoid
cursor.execute(f"SELECT * FROM orders WHERE customer_id = {customer_id}")

# Prefer
cursor.execute("SELECT * FROM orders WHERE customer_id = %s", (customer_id,))
```

## 5. Secret management

- Secrets (API keys, DB credentials, signing keys) belong in environment variables or a vault, never hardcoded or committed to source. Litmus test: could this repo go open-source right now without leaking a credential?
- `python-dotenv`/a `.env` file is a local-development convenience only — don't ship a `.env` file into a deployed artifact; real environments inject actual environment variables.
- Load and validate secrets through one typed settings object (see `project-structure.md` §7), not scattered `os.environ["X"]` calls across the codebase.
- Use a pre-commit hook (`detect-secrets`, `git-secrets`) to block commits containing credential-shaped strings before they reach a shared remote.

## 6. Password hashing

- **Never store passwords as plaintext or with reversible encryption — always hash with a slow, salted KDF.** A fast general-purpose hash (`hashlib.sha256`, MD5) is crackable at billions of guesses/sec on commodity GPUs; the point of a password-hashing function is to make each guess expensive.
- **Argon2** (via `argon2-cffi`, `argon2.PasswordHasher`) — winner of the Password Hashing Competition, the current best default for new systems; memory-hard, which raises the cost of GPU/ASIC cracking.
- **bcrypt** — a well-established, widely-audited alternative when Argon2 isn't already in the stack; cost factor minimum `12`.
- Django's default (`PBKDF2`) is acceptable but weaker than Argon2/bcrypt for equivalent cost — switch `PASSWORD_HASHERS` to put Argon2 first if the `argon2-cffi` package is available.
- Let the hashing library manage per-user salting — don't hand-roll salt generation.

```python
from argon2 import PasswordHasher

hasher = PasswordHasher()
hashed = hasher.hash("myPassword")
hasher.verify(hashed, "attempt")  # raises VerifyMismatchError on failure
```

## 7. SSRF and safe outbound requests

- Any feature that fetches a URL supplied or influenced by a user (webhooks, "import from URL," link previews) is a server-side request forgery risk — an attacker can point it at your cloud provider's metadata endpoint (`169.254.169.254`) or an internal-only service and read back the response.
- Validate and allowlist the target before fetching: reject private/link-local IP ranges, reject non-HTTP(S) schemes, and resolve the hostname yourself to check the actual IP rather than trusting a hostname that could resolve differently at request time (DNS rebinding).
- Disable automatic redirect-following (or re-validate the redirect target) when fetching a user-supplied URL — a validated URL that redirects to an internal address bypasses an allowlist that only checked the original URL.

## 8. YAML/XML deserialization

- **Always use `yaml.safe_load()`, never the default `yaml.load()`** on untrusted input — the default loader can instantiate arbitrary Python objects from the YAML content, which is the YAML equivalent of `pickle.loads` on untrusted data.
- **XML entity expansion** ("billion laughs") and **XXE** (XML external entity) attacks affect the standard library's `xml.etree.ElementTree` when parsing untrusted XML. Use `defusedxml` as a drop-in replacement for stdlib XML parsing of anything that isn't fully trusted, rather than hand-rolling entity-expansion guards.

```python
import yaml
config = yaml.safe_load(untrusted_yaml_text)   # never yaml.load(...) on untrusted input
```

## 9. Secure headers and CORS

- Set security headers on every response — in FastAPI/Starlette or Flask, use a middleware (`secure`, `flask-talisman`) rather than hand-rolling HSTS, `X-Content-Type-Options`, `X-Frame-Options`, and a `Content-Security-Policy`.
- Configure CORS with an explicit origin list (`allow_origins=["https://app.example.com"]`); never `allow_origins=["*"]` combined with `allow_credentials=True` — browsers reject that combination, but a misconfiguration that gets close to it (a wildcard-matching regex, an echoed `Origin` header) effectively defeats CORS entirely.

## 10. Dependency vulnerability scanning

- **`pip-audit`** — the official PyPA tool; checks installed packages (and a lockfile/requirements file) against the Python Packaging Advisory Database. Run it in CI and fail the build on findings above a chosen severity.
- **`safety`** — an alternative scanner with its own vulnerability database; either is reasonable, pick one and run it continuously rather than as a one-off audit.
- Scan the lockfile, not just direct dependencies in `pyproject.toml` — most real vulnerabilities show up in transitive dependencies a developer never consciously chose.
- Pair with Dependabot/Renovate so patched versions arrive as an automatic PR rather than requiring someone to notice a CVE announcement.
