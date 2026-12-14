# Using waste-volume analytics

## Purpose
Read waste-volume summaries, time series and area breakdowns for your district.

## Before you start
- You have the `supervisor` or `admin` role. All other roles receive `403`.
- You have a token issued through the gateway. This guide uses `<YOUR_API_TOKEN>` as a placeholder; never paste a real token into documentation or chat.
- You know your district (`tenant_id`). Only an `admin` can read another district.

## Steps
1. Choose the view you need.

    | View | Use it to |
    | --- | --- |
    | Summary | See the overall waste volume for a period |
    | Timeseries | See how waste volume changes over time |
    | Areas | Compare waste volume between areas |

2. Send the request with your token in the `Authorization` header. The exact paths, parameters and responses are in the contract below.

    ```bash
    curl -H "Authorization: Bearer <YOUR_API_TOKEN>" \
      "http://localhost:8006/<ENDPOINT_PATH>"
    ```

    Replace `<ENDPOINT_PATH>` with a path from the contract.

3. Read the response and check the period and district it covers.

## API contract
<swagger-ui src="../../api/analytics.yaml"/>

## Verify
A successful request returns status `200` with data for your district only.

## Troubleshoot
| Problem | What to do |
| --- | --- |
| `401` | The token is missing or expired. Get a new one through the gateway |
| `403` | Your role cannot read analytics, or the district is not yours. Ask an `admin` |
| Recent reports are missing | The service copies reports from the reports service at regular intervals, so new reports can take a short time to appear |
| Connection refused | The analytics service is not running on port 8006 |

## Related
- [ADR: analytics service architecture](../../architecture/adr/analytics-service-architecture.md)
- [ADR: analytics access control](../../architecture/adr/analytics-access-control.md)
