**Suggested title:** `docs(obj3): add feature 45 waste-volume analytics documentation`

Docs(obj3): complete Feature 45 analytics documentation

Author*

- Name: Esepongha Dornest
- Student ID: <YOUR_STUDENT_ID>
- Course: Distributed System
- GitHub username: cheforesepongha-star
- Branch: docs/obj3/analytics-adr

## Summary

**Feature 45: Waste-volume analytics (DOC).** Organises the analytics documentation as a role-based area under `docs/analytics/` with guides and technical references, plus an ADR. It distinguishes proposed behaviour from behaviour verified in the app.

**Base branch:** `<the module's upstream branch, or main>`
**Linked issue:** <issue number>
**Branch:** `docs/obj3/analytics-adr`

## Objective(s)

- [ ] **1** — Collect waste-location information
- [ ] **2** — Color-coded map of waste amount + road condition
- [x] **3** — Cloud service to view/update the map and request the SPF in real time
- [ ] `chore` — tooling, docs, CI, refactor (no objective)

**Services touched:** Documentation / analytics

## What changed

- Added a Feature 45 landing page with navigation to guides and references.
- Added an operator guide and a developer quickstart.
- Added the specification, API contracts and data pages as references.
- Added an ADR for the dedicated analytics service.

## Why this approach

Navigation is generated from the folder tree, so the pages live under `docs/analytics/` without changing shared site configuration. Guides and references are separated by audience. Unverified behaviour is labelled.

## How it was tested

```
mkdocs build --strict
```
