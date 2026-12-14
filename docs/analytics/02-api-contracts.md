# API contracts

!!! warning "Proposed"
    These contracts are placeholders until they match the OpenAPI specification under `docs/api/`.

## Get a volume summary
`GET /analytics/volume`

| Parameter | Type | Description |
| --- | --- | --- |
| `from` | date (`YYYY-MM-DD`) | First day, inclusive |
| `to` | date (`YYYY-MM-DD`) | Last day, inclusive |

Request:

```bash
curl -H "Authorization: Bearer <YOUR_API_TOKEN>" \
  "http://localhost:<PORT>/analytics/volume?from=2026-01-01&to=2026-01-31"
```

Response `200` (synthetic data):

```json
{
  "from": "2026-01-01",
  "to": "2026-01-31",
  "total_volume_m3": 42.5,
  "report_count": 17
}
```

Error response (**TO CONFIRM** shape):

```json
{ "error": "invalid_date", "message": "`from` must be a date in YYYY-MM-DD format." }
```
