# ADR: Analytics access control

## Status
Proposed. Confirm the behaviour for an out-of-district request with the implementer.

## Context
Analytics shows waste volumes across districts. Access must follow the five roles the lecturer confirmed in issue #197: `citizen`, `field_agent`, `supervisor`, `admin` and `sensor`.

## Decision
- Only `supervisor` and `admin` can read analytics. Every other role receives `403`.
- Results are limited to the caller's district (`tenant_id`). Only an `admin` can read another district.
- The role and district come from the RS256 token issued through the gateway (Feature 12).

## Consequences
- Citizens, field agents and sensors cannot see aggregated data.
- A supervisor sees only their own district, which keeps district data separate.
- Role changes belong to the gateway, so analytics needs no user table.
