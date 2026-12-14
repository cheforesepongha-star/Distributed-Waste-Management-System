# ADR: Waste-volume analytics service

## Status
Proposed (draft). Items marked waste analysis must be checked against the implementation.

## Context
The Distributed Waste Management System records waste reports with a location and an estimated volume. Operators need summaries of that data, such as how much waste has been reported in an area over a period, to plan collection.

Feature 45 depends on the PostGIS schema (feature 21). Features 46 (SLA analytics) and 47 (heatmap and PDF export) also belong to the `analytics` service.

## Decision
Build waste-volume analytics in a dedicated service, `analytics`, with its own Dockerfile, port and healthcheck. It runs as at least two stateless replicas behind the API gateway.


- The service reads from PostGIS and does not modify waste reports.
- Totals are calculated when requested, not precomputed.
- Every query is restricted to the caller’s tenant.

## Alternatives considered
| Option | Benefit | Drawback |
| --- | --- | --- |
| Add analytics to an existing service | Fewer containers to run | Heavy queries could slow down everyday requests |
| Precompute totals with a scheduled job | Faster responses | Results can be out of date |

## Consequences
- Analytics can be scaled and deployed separately.
- There is one more service to run and monitor.
- Sharing the database means schema changes can break analytics, and heavy queries can still add database load.
- Calculating on request may become slow as the data grows.

---

# Tutorial: Using waste-volume analytics

> The service name comes from the project catalogue. The URL, parameters and response below are **placeholders** until the implementation is available.

## Prerequisites
- Docker and Docker Compose
- A local copy of the repository
- A login token for a user in a tenant

## Running the analytics service
```bash
docker compose up -d analytics
docker compose ps
```
Wait until the service is reported as healthy.

## Requesting waste-volume data
```bash
curl -H "Authorization: Bearer $TOKEN" \
  "http://localhost:PORT/analytics/volume?from=2026-01-01&to=2026-01-31"
```

## Understanding the results
Example response (illustrative only):
```json
{
  "from": "2026-01-01",
  "to": "2026-01-31",
  "total_volume_m3": 42.5,
  "report_count": 17
}
```
- `total_volume_m3`: the sum of the estimated volumes in the period.
- `report_count`: the number of reports included.

## Troubleshooting
| Problem | What to check |
| --- | --- |
| `401 Unauthorized` | The token is missing or expired |
| Connection refused | The service is running and the port is correct |
| Empty results | The date range contains reports for your tenant |

---

# Docstring template

```
