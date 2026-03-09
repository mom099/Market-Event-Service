## Market-Events-Service

Backend service that exposes a small HTTP API for querying normalized market events.

---

### 1. Stack snapshot

- **Runtime**: Python 3.12
- **Framework**: FastAPI
- **DB**: PostgreSQL (async SQLAlchemy)
- **Cache**: Redis
- **Process**: Uvicorn
- **Deps**: Poetry

---

### 2. Runbook (local)

#### 2.1. Clone

```bash
git clone https://github.com/mom099/Market-Event-Service.git
cd market-events-service
```

#### 2.2. Environment

Create `.env` in the repo root:

```bash
DATABASE_URL=postgresql+asyncpg://postgres:postgres@localhost:5432/postgres
REDIS_URL=redis://localhost:6379/0

PROVIDER_A_API_KEY=test-key
PROVIDER_B_API_KEY=test-key

SYNC_TTL_SECONDS=3600
CACHE_TTL_SECONDS=120
PROVIDER_DAYS_AHEAD=30
```

#### 2.3. Infra (Postgres + Redis)

```bash
docker compose up -d
```

#### 2.4. Install + serve API

```bash
poetry install
poetry run uvicorn app.main:app --reload --port 8000
```

API root: `http://127.0.0.1:8000`  
Docs: `http://127.0.0.1:8000/docs`

---

### 3. Layout (high level)

```text
app/
  api/
    v1/
      router.py
      endpoints/
        events.py
        health.py
  core/          # settings
  db/            # engine + Base + init
  integrations/  # external providers
    providers/
      provider_a.py
      provider_b.py
  models/        # ORM models
  repositories/  # DB access
  schemas/       # Pydantic models
  services/      # domain logic + caching
tests/
docker-compose.yml
pyproject.toml
```

---

### 4. HTTP API (v1)

Base path: `/api/v1`

| Method | Path                  | Description                  |
|--------|----------------------|------------------------------|
| GET    | `/health`            | DB + Redis health snapshot   |
| POST   | `/events/sync`       | Trigger provider sync        |
| GET    | `/events`            | List events (filterable)     |
| GET    | `/events/{event_id}` | Single event by UUID         |

#### 4.1. `GET /events` filters

All filters are optional.

| Name       | Type     | Example              |
|------------|----------|----------------------|
| `symbols`  | string   | `AAPL,MSFT`          |
| `event_type` | string | `earnings`           |
| `from_date`  | date   | `2026-01-01`         |
| `to_date`    | date   | `2026-12-31`         |
| `limit`      | int    | `50`                 |
| `offset`     | int    | `0`                  |

Sample:

```http
GET /api/v1/events?symbols=AAPL,MSFT&limit=50
```

Response shape:

- `data`: list of events
- `total`: total rows for the filter
- `limit`, `offset`, `has_more`

---

### 5. Sync behavior (POST `/events/sync`)

Input body:

```json
{
  "symbols": ["AAPL", "MSFT"],
  "force": false
}
```

High level:

- For each symbol:
  - Respect sync TTL unless `force=true`
  - Pull from multiple providers
  - Normalize payloads into a common schema
  - Upsert into `events` table using a dedupe key
- Clear cached event-list responses in Redis.

---

### 6. Observability hints

- **Health**: `GET /api/v1/health`
  - `status`: `"ok"` or `"degraded"`
  - `database`: `"ok" | "error"`
  - `redis`: `"ok" | "error"`
- **Cache**:
  - Responses from `GET /events` include `X-Cache: HIT | MISS`.

---

### 7. Testing

```bash
poetry run pytest
```

---

### 8. DB quick access

```bash
docker exec -it market-events-service-db-1 psql -U postgres -d postgres
```

Inside psql:

```sql
\dt
SELECT * FROM events LIMIT 5;
```

