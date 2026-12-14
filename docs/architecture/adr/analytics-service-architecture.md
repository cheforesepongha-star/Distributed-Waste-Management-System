# ADR: Analytics service architecture and read model

## Status
Proposed. Decisions listed as open in the "For the Feature 45 documenter" table of `services/analytics/README.md` must be updated here when they are resolved.

## Context
Feature 45 (waste-volume analytics) gives supervisors and administrators summaries of reported waste volume. The reports are owned by the reports service (Feature 18). Analytics queries can be heavy and must not slow down everyday report requests, and the platform rule is that a service never reads another service's database.

## Decision
Run analytics as its own service, `analytics`, listening on port 8006, with these design choices:

1. **Own read model.** A poller container regularly requests changed waste reports from Feature 18 (`GET /reports?updated_since=…`, agreed in Discussion #196) and keeps its own copy.
2. **Own database schema.** The copy is stored in PostgreSQL 16 with PostGIS 3.4, in a separate `analytics` schema, managed with Alembic migrations.
3. **Answers from the copy.** The API serves three endpoints (summary, timeseries and areas) from the read model, never from another service's database.
4. **Gateway authentication.** Tokens are issued through the gateway (Feature 12) and verified as RS256 JWTs. Access rules are described in [ADR: analytics access control](analytics-access-control.md).

### Technology
Exact versions are pinned in `services/analytics/pyproject.toml`, which is the source of truth.

| Area | Choice |
| --- | --- |
| Language and image | Python 3.11+, Docker image `python:3.12.8-slim` |
| Web framework | FastAPI 0.115.12 on Uvicorn 0.34.2 |
| Configuration and validation | Pydantic 2.11.4, pydantic-settings 2.9.1 |
| Database access | SQLAlchemy 2.0.41, psycopg 3.2.9, GeoAlchemy2 0.17.1 |
| Migrations | Alembic 1.15.2 |
| Database | PostgreSQL 16 with PostGIS 3.4 |
| Tokens and HTTP calls | PyJWT 2.10.1, HTTPX 0.28.1 (calls to Feature 18) |
| Quality | pytest 8.3.5 (127 unit tests), Ruff 0.11.8, mypy 1.15.0 in strict mode |
| Runtime | Docker and Docker Compose |

```mermaid
flowchart LR
    C[Client] --> G[API gateway]
    G --> A[analytics API :8006]
    P[poller] -->|GET /reports?updated_since| R[Feature 18 reports service]
    P --> D[(analytics schema, PostGIS)]
    A --> D
```

## Alternatives considered
**TO CONFIRM** with the implementer against the README decision table.

| Option | Benefit | Drawback |
| --- | --- | --- |
| Read the reports database directly | No copy to keep in sync | Couples analytics to another service's schema and breaks the rule above |
| Call Feature 18 on every analytics request | Always current | Slow for large periods and adds load to the reports service |

## Consequences
- Analytics can be scaled, deployed and tested separately from the reports service.
- Results can lag behind the reports service by up to one polling interval.
- There are two more containers to run and monitor: the API and the poller.
- A change to the Feature 18 `updated_since` contract affects analytics and must be coordinated.
