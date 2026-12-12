# ERP MIF Maroc — Backend API

REST API for managing technical interventions, equipment and maintenance operations
at an industrial services company. Built with FastAPI, SQLAlchemy and PostgreSQL.

Developed as my final-year engineering project (PFE) at IGA Casablanca, delivered to
MIF Maroc in September 2025.

**Status:** delivered as a project package. It runs locally and in Docker; it has not
been deployed to production or migrated with real business data.

---

## What it does

Field-service work at MIF Maroc was tracked across spreadsheets and email. This API
puts it behind one data model:

- **Interventions** — corrective and preventive, with status workflow, assignment and history
- **Equipment** — inventory, criticality, maintenance records and linked documents
- **Technicians** — skills, availability and workload
- **Planning** — scheduled interventions, generated on a recurring job
- **Clients and contracts** — customer sites and their service agreements
- **Documents** — controlled upload, encrypted at rest, with access rules
- **Notifications** — email on assignment and status change
- **Dashboard** — counts and filters for reporting

## Access control

JWT authentication with access and refresh tokens, and four roles:

| Role | Can do |
| --- | --- |
| `admin` | Everything, including user management |
| `responsable` | Manage interventions, equipment and technicians |
| `technicien` | Execute and update assigned interventions |
| `client` | Read interventions on their own sites |

Passwords are hashed with bcrypt. Uploaded documents are encrypted with Fernet (AES).

## Stack

| Layer | Choice |
| --- | --- |
| API | FastAPI, Pydantic v2 |
| Database | PostgreSQL, SQLAlchemy, Alembic migrations |
| Auth | python-jose (JWT), passlib + bcrypt |
| Jobs | APScheduler for planning generation |
| Email | fastapi-mail |
| Observability | OpenTelemetry tracing, Prometheus metrics, structured JSON logs, correlation IDs |
| Packaging | Docker, docker-compose, Nginx |
| Tests | pytest |

## Layout

```
app/
├── api/v1/        auth, users, techniciens, equipements, interventions,
│                  planning, documents, notifications, dashboard, filters, health
├── core/          config, security, logging, tracing
├── models/        SQLAlchemy models
├── schemas/       Pydantic request/response schemas
├── services/      business logic, one module per domain
├── tasks/         scheduled jobs
└── db/            session and base
tests/             pytest suite
deploy/ nginx/ monitoring/   deployment and observability config
```

## Running it

```bash
cp .env.example .env          # set DATABASE_URL, SECRET_KEY, mail settings
docker compose up --build
```

The API is then on `http://localhost:8000`, with interactive docs at `/docs`
and the OpenAPI schema at `/openapi.json`.

Without Docker:

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
alembic upgrade head
uvicorn app.main:app --reload
```

## Tests

```bash
pytest                        # full suite
pytest --cov=app              # with coverage
```

The suite covers authentication, role boundaries, the service layer and the API
routes. The delivered version in September 2025 reported 100 passing backend tests
at 86% coverage; re-run the commands above for current numbers.

## License

MIT — see [LICENSE](LICENSE).

## Author

Sabir Rochdi — Casablanca, Morocco
[linkedin.com/in/sabir-rochdi](https://www.linkedin.com/in/sabir-rochdi/) · saberrochdi509@gmail.com
