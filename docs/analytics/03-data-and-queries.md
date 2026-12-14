# Data and queries

!!! warning "Draft"
    Table and column names are **TO CONFIRM** with the PostGIS schema owner.

## Input
Waste reports, each with a location, an estimated volume in cubic metres, a date and a tenant.

## Calculation
For the requested period and the caller's tenant:

- `total_volume_m3` is the sum of the estimated volumes.
- `report_count` is the number of reports included.

## Rules
- Both dates are inclusive.
- Reports from other tenants are never included.
- The service only reads data.
