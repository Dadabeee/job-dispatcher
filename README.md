# job-dispatcher

A compact prototype of a dispatch service built on FastAPI and PostgreSQL. Courier capacity is reserved according to a
greedy score that combines distance, load and staleness, and each assignment is stored as a receipt that can be replayed.
It is a simulation with no authentication: putting it into deployment would require access control, operational tuning
and a full delivery lifecycle.

## Running it locally

CI covers Python 3.11 and 3.12 together with PostgreSQL 16 and 17. A local PostgreSQL 16 instance can be started with
Docker Compose, or you can use a PostgreSQL server that already exists. The Compose port is bound to loopback, and the
volume keeps the name `job_dispatcher_pgdata`. These credentials exist only for local development.

```bash
docker compose up -d --wait
python -m venv .venv
```

Activate `.venv` (`source .venv/bin/activate` on POSIX or
`.venv\Scripts\Activate.ps1` in PowerShell), then:

```bash
python -m pip install -c constraints.txt -e ".[dev]"
```

Before migrations or the server are run, set the database URL for the application:

```bash
# POSIX
export DATABASE_URL='postgresql+psycopg://dispatch:dispatch@127.0.0.1:5432/dispatch'
```

```powershell
# PowerShell
$env:DATABASE_URL='postgresql+psycopg://dispatch:dispatch@127.0.0.1:5432/dispatch'
```

```bash
python -m alembic upgrade head
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Then open the [API documentation](http://127.0.0.1:8000/docs).
`GET /health` verifies that the database can be reached, and `/metrics` publishes Prometheus counters local to the
process. Logs for a match include the IDs of the order, the courier and the assignment.
The versions of direct dependencies that were tested are recorded in `constraints.txt`, which does not freeze every
transitive or platform-specific dependency. The `app` subpackages ship inside the application wheel, while migrations
and demo scripts are run from this repository.

## The API and its receipts

| Endpoint | What it does |
| --- | --- |
| `POST /couriers` | Create `{lat, lng, capacity}`; the default capacity is 1 |
| `GET /couriers/{id}` | Fetch one courier |
| `PATCH /couriers/{id}/location` | Set `{lat, lng}` and refresh its heartbeat |
| `PATCH /couriers/{id}/status?status=offline` | Set the status to `available`, `assigned` or `offline` |
| `POST /orders` | Create `{pickup_lat, pickup_lng, dropoff_lat, dropoff_lng}` |
| `GET /orders/{id}` | Fetch one order |
| `POST /dispatch/match?order_id={id}` | Reserve capacity, or replay the receipt that already exists |

A creation responds with HTTP 200 and is **not idempotent**. Matching, on the other hand, is idempotent per order ID:
a retry returns the same `assignment_id`, the same courier, the same score, timestamp, reason and explanation, and sets
`idempotent: true`. When an assignment has just been committed, `idempotent: false` is returned.
Receipts are kept across process restarts, and a replay does not score the courier's current location or heartbeat again.

```json
{
  "order_id": "...", "courier_id": "...", "assignment_id": "...",
  "score": 0.25, "assigned_at": "2026-09-29T12:00:00Z",
  "reason": "transactional_min_score",
  "explain": {"distance_km": 0.0, "load_ratio": 0.0, "staleness_min": 0.5},
  "idempotent": false
}
```

Coordinates have to be finite JSON numbers, with latitude within ±90 and longitude within ±180.
Capacity has to be an integer between 1 and 2,147,483,647; booleans, strings or fractional values are refused.
Identifiers in the path or query must be UUIDs.
When validation fails, the response is 422 with `{code: "invalid_request", detail: [...]}`.
Other failures also return a JSON `code` and `detail`:

| Status | Code | What it means |
| --- | --- | --- |
| 404 | `order_not_found` / `courier_not_found` | The ID is valid but no such resource exists |
| 409 | `order_not_eligible` | There is no receipt and the order is not unassigned |
| 409 | `no_couriers_available` | No eligible capacity remains |
| 503 | `database_unavailable` | Failure of database connectivity or of the pool |
| 500 | `internal_error` | An unexpected failure; details stay in the server logs |

A commit can be followed by a response that gets interrupted or by a database error; to find out the persisted outcome,
retry with the **same order ID**. When a match is rejected before commit, the changes to the order, the courier and the
assignment are rolled back together.

## Correctness of assignments, and scope

When matching, the order is locked first, followed by every courier that is currently available, taken in ascending
order of their immutable IDs. Writers that change status or location take that same row lock on the courier.
With PostgreSQL `READ COMMITTED` set explicitly, the load is counted by a fresh statement once those locks are held.
One slot is reserved by each stored assignment, and concurrent writers that follow this protocol cannot go beyond
capacity. The uniqueness constraint on the order still acts as a guard in the database. Recovery only recognises that
exact uniqueness violation, and any other integrity failure is still treated as an error.

A courier that is only partly filled remains available, and becomes assigned once it is full.
Setting a full courier back to available by hand does not remove its reservations, and couriers that are offline or
assigned are left out of new matches. Receipts that already exist are still replayed after their courier goes offline.
This prototype has **no completion step, no release of capacity, no cancellation API and no deletion of assignments**:
every assignment row is counted, historical ones included. Writers that issue arbitrary SQL from outside have to obey
the lock protocol, since database checks on their own do not enforce capacity.

The score is computed as `distance_km + 2*load_ratio + 0.5*staleness_min`, using one clock shared by each match.
When scores tie exactly, courier ID order decides. A heartbeat dated in the future counts as zero staleness, and the
great-circle distance copes with rounding at antipodal points. This is a heuristic; it is neither a model of routes or
traffic nor an optimal planner for a fleet. Because the whole eligible fleet is locked, matches that overlap are
serialised, which is fine for a small prototype; no claims are made about throughput or multiple regions.
Metrics belong to each process and start over when the API restarts.

## Upgrading existing data

IDs, statuses and the assignment history are preserved by the new Alembic revision. It adds `assignments.explain` as
nullable JSON, an index for courier lookups, and checks on coordinates and on positive capacity.
Older receipts carry `explain: null`, and no scoring explanation is invented for history.
If coordinates or capacity are invalid, or the history is already overbooked, the upgrade refuses to run **before any
DDL**, with an error that says what to do. Fix such data explicitly and then retry; the migration never deletes or
reassigns it.

Before upgrading, stop **every old writer of assignments, statuses and locations**. Old and new assignment protocols
must not be mixed. Take a database backup before changing the schema. Downgrading this revision drops the JSON
explanations, checks and index it added but keeps the old assignment records; explanations that were removed cannot be
rebuilt.

## Verification and a real HTTP demo

A dedicated disposable PostgreSQL database must be given explicitly for the tests, which truncate its dispatch tables
before and after each integration test. They never fall back to the application database.
Set `TEST_DATABASE_URL` separately, then run:

```bash
python -m ruff check .
python -m pytest -q --junitxml=reports/pytest.xml
python -m pip wheel --no-deps --wheel-dir reports/wheels .
python scripts/wheel_smoke.py reports/wheels/job_dispatcher-0.1.0-py3-none-any.whl
```

To prove that requests really overlap, the concurrency tests use independent request sessions, hold row locks in
PostgreSQL and watch `pg_stat_activity`, including cases where different orders compete for capacity.
Fixtures for legacy migrations live in isolated schemas, and when a migration refuses, they check that history and
schema are unchanged. The wheel smoke test installs into a separate environment and imports from outside the checkout,
reusing third-party dependencies that are already installed.

Run this against a server that uses a **fresh demo database dedicated to it**:

```bash
python scripts/http_demo.py
# Stop/restart the API with the same DATABASE_URL, then:
python scripts/http_demo.py --verify-receipts
```

The demo shows that four parallel requests for the same order share a single assignment, that two slots can be filled,
that couriers which are full or offline accept no more work, that errors come back as JSON, and that two saved receipts
replay identically once the service has restarted. It creates records, which stay in the demo database, and it does
not reset data arbitrarily. CI runs these checks on Python 3.11 and 3.12 with PostgreSQL 16 and 17, and uploads the JUnit
report, the wheel, the API log and the receipts as artifacts.

## License

MIT
