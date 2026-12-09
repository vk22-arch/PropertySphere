# PropertySphere

Property listings, rental lifecycle and facility management platform: owners, brokers, prospective and active tenants, facility managers and admins manage properties, units, listings, inquiries, visits, applications, leases, rent schedules, deposits, payments, documents and maintenance.

| Service | Tech | Role |
|---|---|---|
| `web/` | Next.js 14 App Router, TypeScript, Tailwind, TanStack Query, zod | User interface (all portals) |
| `api/` | Node 20, Express, PostgreSQL (`pg`), Redis/BullMQ, zod, JWT | Primary business API, workers, migrations |
| `analytics/` | Python 3.12, FastAPI, Pydantic, pytest | Stateless analytics + geospatial search |
| PostgreSQL 16 | | System of record |
| Redis 7 | | Search cache + job queue |

## Run it locally (Docker, about 5 minutes)

Prerequisites: Docker Desktop (or Docker Engine + Compose v2) and Git.

```bash
unzip propertysphere.zip && cd propertysphere
cp .env.example .env            # then edit .env: replace every "change-me" value
docker compose up -d --build    # builds and starts db, redis, api, worker, analytics, web
docker compose --profile seed run --rm seed    # optional demo users + 3 sample listings
```

Open:

- App: http://localhost:3000
- API: http://localhost:4000 (health: `/health`, readiness: `/ready`, metrics: `/metrics`)
- Swagger UI: http://localhost:4000/docs
- Analytics (FastAPI) docs: http://localhost:8000/docs

Demo logins (after seeding; password is `SEED_PASSWORD` in `.env`, default `Password#12345`, local demo only):

| Role | Email |
|---|---|
| Owner | owner@propertysphere.test |
| Broker | broker@propertysphere.test |
| Prospect | prospect@propertysphere.test |
| Facility manager | fm@propertysphere.test |
| Admin | admin@propertysphere.test |

Stop with `docker compose down` (add `-v` to wipe data).

## Try the full rental lifecycle (about 3 minutes)

1. Sign in as **prospect** → open a listing → *Submit application*.
2. Sign in as **owner** → Owner portal → Applications → *Approve* → *Create lease* (dates, deposit).
3. Back as **prospect** → My tenancy → *Sign lease (sandbox)* → *Pay deposit*.
4. As **owner** → Leases → *Activate*. The rent schedule is generated and the unit becomes occupied.
5. As the tenant (sign out and in again so the role refreshes to *tenant*) → pay rent, raise a maintenance request.
6. As **owner** → Maintenance → assign to *Farid Facility* → sign in as **fm** to progress it.

## Run without Docker (development)

```bash
# 1) infrastructure
docker compose up -d db redis
# 2) analytics
cd analytics && python -m venv .venv && . .venv/bin/activate && pip install -r requirements-dev.txt
ANALYTICS_API_KEY=dev-key uvicorn app.main:app --port 8000
# 3) api (new terminal)
cd api && npm install
export DATABASE_URL=postgres://propertysphere:change-me-db-password@localhost:5432/propertysphere  # port 5432 must be published; add `ports: ["5432:5432"]` to db in an override
export JWT_SECRET=dev-secret-dev-secret ANALYTICS_API_KEY=dev-key DISABLE_REDIS=true
npm run migrate && npm run seed && npm start
# 4) web (new terminal)
cd web && npm install && NEXT_PUBLIC_API_URL=http://localhost:4000 npm run dev
```

## Tests

```bash
cd api && npm install && npm test                                   # unit + API-contract tests (no DB rows needed)
TEST_DATABASE_URL=postgres://postgres:postgres@localhost:5432/propertysphere_test npm run test:integration   # needs Postgres
cd analytics && pip install -r requirements-dev.txt && pytest -q && python benchmark.py
cd web && npm install && npm test && npm run typecheck && npm run build
cd web && npm run e2e                                                # needs the stack running (see Run it locally)
```

Captured results from the authoring environment are in `docs/evidence/`. The GitHub Actions workflow (`.github/workflows/ci.yml`) runs everything, including the Postgres integration tests and Playwright.

## Production-like deployment

```bash
# on a VM with Docker; DNS A record for $DOMAIN must point at it; open ports 80/443 only
cp .env.example .env   # set strong secrets, DOMAIN=your.domain, NEXT_PUBLIC_API_URL=https://your.domain, CORS_ORIGIN=https://your.domain
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d --build
./scripts/smoke.sh https://your.domain
```

Caddy terminates HTTPS (automatic certificates) and is the only public entry point. Details, backups and monitoring: `docs/DEPLOYMENT.md`.

## What is in this repository

```
api/            Express API, migrations, workers, tests, openapi.yaml
analytics/      FastAPI service, tests, benchmark, samples
web/            Next.js app, Vitest + Playwright tests
deploy/         Caddyfile, Prometheus config, example alert rules
scripts/        backup, restore validation, deploy, smoke test
docs/           ARCHITECTURE, ASSESSMENTS (15-item evidence matrix), INCIDENTS, DEPLOYMENT, TESTING, Postman collection, evidence/
.github/        CI, staging deploy, release workflows, PR/issue templates, CODEOWNERS, Dependabot
```

## Honest status of integrations

| Integration | Status in this build |
|---|---|
| Payments | **Sandbox mock** (always succeeds). Idempotency, webhook signature verification, replay protection and refunds are real and tested; the provider call is not. |
| E-signature | **Sandbox mock**, explicitly not legally binding. |
| Notifications | **Mock** (structured log lines only). |
| Object storage | **Local disk volume** behind a `put/get` interface; swap in S3/MinIO. |
| Maps | Coordinates + OpenStreetMap link; geospatial search is a documented haversine approximation (FastAPI). |

See `docs/ASSESSMENTS.md` for exactly what is implemented, what is verified, and what you must still do yourself (GitHub history, live URL, screenshots).
