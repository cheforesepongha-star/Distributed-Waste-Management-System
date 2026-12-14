# Waste-volume analytics specification

!!! warning "Draft"
    **TO CONFIRM** items have not been verified against the implementation.

## Purpose
Summarise the estimated volume of waste reported in a chosen period.

## Design
The feature runs in the dedicated `analytics` service. It reads waste reports from PostGIS and does not modify them.

```mermaid
flowchart LR
    A[Client] --> B[API gateway]
    B --> C[analytics service]
    C --> D[(PostGIS)]
```

**TO CONFIRM:** stateless replicas behind the gateway, request-time calculation, tenant filtering.

## Configuration
| Variable | Purpose | Default | Example |
| --- | --- | --- | --- |
| `DATABASE_URL` | PostGIS connection | none | `postgresql://user:<PASSWORD>@db:5432/dwms` |

**TO CONFIRM:** the full list of variables.

## Errors
| Status | Meaning |
| --- | --- |
| 400 | Missing or invalid date |
| 401 | Missing or expired token |
| 503 | Database unavailable |

## Known limitations
- Totals are only as accurate as the volume estimates in the reports.
- Request-time calculation may slow down as data grows (**TO CONFIRM**).
