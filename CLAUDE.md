# CLAUDE.md — Customer Risk API Execution Contract

## System Intent
This system accepts a `customer_id` via HTTP GET, looks up a pre-populated Postgres database, and returns the customer's risk tier and risk factors as structured JSON. It does not compute, update, or derive risk values — all assessed data is read-only and pre-seeded. Success means `docker compose up` produces a fully working, authenticated API and browser UI with no manual steps beyond providing a `.env` file.

---

## Hard Invariants
Every condition below is a structural constraint. If an implementation decision conflicts with any invariant, the invariant wins. Flag the conflict — do not resolve it silently.

**INV-01:** The API must return `risk_tier` and `risk_factors` exactly as stored in the database. Type conversion for serialisation (e.g. `TEXT[]` → JSON array) is permitted. No computation, reordering, filtering, or transformation of stored values is permitted. This is never negotiable.

**INV-02:** A `200` response must be returned if and only if the `customer_id` exists and was successfully retrieved. A `404` must be returned if and only if the query executed successfully and found no record. A `404` must never be returned as a result of a database failure, connection error, or any other system fault. This is never negotiable.

**INV-03:** The database role used by the API service must have `SELECT`-only privileges enforced at the database level. The application must not execute `INSERT`, `UPDATE`, `DELETE`, or any DDL statement. Read-only enforcement must be structural, not reliant on application convention alone. This is never negotiable.

**INV-04:** All routes under `/api/` must require a valid `X-API-Key` request header. Any request with a missing or invalid key must receive `401 Unauthorized` and must never receive customer data. The UI route (`/`) is explicitly exempt. This is never negotiable.

**INV-05:** The API key must not appear in any API response body, error message, or structured log output. The sole permitted exposure is within the server-rendered UI page via startup-time injection. This is never negotiable.

**INV-06:** API error responses must contain only an HTTP status code and a static, pre-defined error message string. Responses must never contain stack traces, database error text, SQL query strings, internal hostnames, environment variable values, library names, or any dynamic content derived from system state. This is never negotiable.

**INV-07:** The system must not make outbound network calls to any service outside the Docker Compose environment. All runtime behaviour occurs entirely within the local container network. This is never negotiable.

**INV-08:** Every successful `200` API response must contain exactly three fields: `customer_id` (string), `risk_tier` (string), and `risk_factors` (JSON array). No additional fields may appear. Type and structure must be identical across all valid requests. This is never negotiable.

**INV-09:** The `risk_tier` field in every API response must be exactly one of: `LOW`, `MEDIUM`, `HIGH`. This constraint must be enforced at the database level via a `CHECK` constraint and at the application level via a runtime guard. No other value may be returned. This is never negotiable.

**INV-10:** After `docker compose up` completes, the system must be fully operational: schema initialised, seed data loaded covering all three risk tiers, API accepting requests, UI accessible in a browser. No manual setup step may be required beyond providing the `.env` file. This is never negotiable.

**INV-11:** API key validation must be performed before any database query is initiated. A request with a missing or invalid key must receive `401` without the application executing any database operation. This is never negotiable.

**INV-12:** The system must not contain hardcoded fallback values for any required environment variable. If a required variable is absent or empty at startup, the service must fail immediately with an explicit error message identifying the missing variable. Silent defaults are never permitted. This is never negotiable.

---

## Scope Boundary
Claude Code is permitted to create and modify only the following:

```
docker-compose.yml         .env.example          .gitignore            README.md
db/init/01_schema.sql      db/init/02_seed.sql
api/Dockerfile             api/requirements.txt
api/app/__init__.py        api/app/main.py        api/app/db.py
api/app/models.py          api/app/constants.py
api/app/test_db_connection.py   api/app/test_auth_ordering.py
api/app/test_credential_safety.py   api/app/test_error_surface.py
api/test_env_validation.sh
ui/index.html              ui/test_ui_fetch.sh
scripts/smoke_test.sh      scripts/verify_invariants.sh
```

Claude Code must not: add new routes, add write endpoints, introduce ORMs or migration tools, add external service calls, create additional containers or services, add TLS or rate limiting, modify `.env` (operator-managed), or expand scope beyond the files listed above.

If a task prompt conflicts with an invariant: the invariant wins. Flag the conflict — do not resolve it silently.

---

## Execution Contract
- Execute one task at a time. Do not begin the next task until the current task's verification command passes.
- Do not expand scope beyond the current task's stated output. If completing a task correctly requires touching something outside its stated scope, flag it — do not proceed silently.
- If any task prompt is ambiguous with respect to an invariant, stop and surface the ambiguity. Do not interpret your way to compliance.
- Sessions are strictly sequential. Do not begin a session until the previous session's integration check passes.
- Test cases and verification commands in the execution plan are acceptance criteria, not suggestions.

---

## Fixed Stack

| Component | Specification |
|---|---|
| Orchestration | Docker Compose (single `docker compose up` start) |
| Database | `postgres:16-alpine` |
| DB access | `psycopg2-binary==2.9.9` — no ORM, no async driver |
| API runtime | `python:3.11-slim`, FastAPI `0.111.0`, Uvicorn `0.29.0` |
| UI | Single `ui/index.html` — plain HTML + vanilla JavaScript, no framework, no CDN |
| API port | `8000` |
| Auth header | `X-API-Key` |
| API key comparison | `hmac.compare_digest` — not `==` |

**Required environment variables (all must be present; no fallbacks permitted):**

| Variable | Purpose |
|---|---|
| `POSTGRES_USER` | Postgres superuser (used for seeding) |
| `POSTGRES_PASSWORD` | Postgres superuser password |
| `POSTGRES_DB` | Database name |
| `API_KEY` | Shared API key for `X-API-Key` authentication |
| `API_DB_USER` | Read-only application role name (`api_user`) |
| `API_DB_PASSWORD` | Read-only application role password |

**Configuration assumptions treated as fixed:** Postgres service name in Compose is `postgres` (used as `POSTGRES_HOST` default). DB init scripts run via `/docker-entrypoint-initdb.d/`. The `api_user` role has `SELECT`-only grants enforced by explicit `REVOKE`. The Compose network is `internal: true`. The UI template placeholder is `{{API_KEY}}`, replaced exactly once at startup. The HTML file is mounted at `/app/ui/index.html` read-only.