# Developer quickstart

## Purpose
Run the `analytics` service and request a summary.

## Before you start
- Docker and Docker Compose
- A local clone of the repository
- A token for a user in your tenant (`<YOUR_API_TOKEN>`)

## What you can run now
| Step | Status |
| --- | --- |
| Start the service with Docker Compose | **TO CONFIRM** |
| Request a summary with `curl` | **TO CONFIRM** |
| Run the tests | **TO CONFIRM** |

## Steps
1. Start the service:

    ```bash
    docker compose up -d analytics
    docker compose ps
    ```

2. Request a summary:

    ```bash
    curl -H "Authorization: Bearer <YOUR_API_TOKEN>" \
      "http://localhost:<PORT>/analytics/volume?from=2026-01-01&to=2026-01-31"
    ```

## Verify
The service is `healthy` in `docker compose ps`, and the response matches the [API contracts](../reference/02-api-contracts.md).

## Troubleshoot
| Problem | What to check |
| --- | --- |
| Connection refused | The service is running and the port is correct |
| `401` | The token is missing or expired |
