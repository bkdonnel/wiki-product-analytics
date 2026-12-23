# Implementation Plan

See `README.md` for scope, differentiation strategy, data sources, and stack. This file tracks phased progress.

## Phase 0 — Ingestion path + project scaffold
- [ ] Decide: query BigQuery directly via `dbt-bigquery`, or export the public dataset into Snowflake and run dbt there
- [ ] Set up Snowflake account/warehouse (if exporting) or BigQuery project access
- [ ] Scaffold dbt project (`dbt init`, folder structure, `profiles.yml` — not committed)
- [ ] Confirm access to both source datasets:
  - `firebase-public-project.analytics_153293282` (Flood-It!, primary)
  - `bigquery-public-data.ga4_obfuscated_sample_ecommerce` (Merchandise Store, stretch)

## Phase 1 — Staging models
- [ ] Flatten nested `event_params` and `user_properties` arrays (`UNNEST`)
- [ ] One staging model per meaningful event type
- [ ] dbt tests: not-null/unique on keys, accepted values on `event_name`, freshness

## Phase 2 — Sessionization
- [ ] Gap-based session windows per `user_pseudo_id` (session ends after N minutes of inactivity — confirm N against GA4's own default of 30 minutes)
- [ ] Session-level mart: start/end timestamp, duration, event count, entry/exit event

## Phase 3 — Identity resolution
- [ ] Map `user_pseudo_id` (anonymous/device-level) to `user_id` (logged-in) where present
- [ ] Decide handling for users who never log in vs. multi-device same-user cases

## Phase 4 — Feature usage / lifecycle metrics
- [ ] DAU/MAU
- [ ] Retention cohorts (day/week N retention)
- [ ] Feature/event adoption by `event_name`

## Phase 5 — Semantic layer
- [ ] Define standardized metrics (dbt metrics or MetricFlow) for the above so they're queried consistently, not re-derived per dashboard

## Phase 6 — Event tracking plan
- [ ] Document naming conventions, event schemas, and ownership for the events modeled, as a deliverable alongside the dbt docs site

## Phase 7 — Stretch: second app + cross-app identity
- [ ] Bring in the Merchandise Store ecommerce dataset as a second "app"
- [ ] Cross-app identity resolution if a shared identifier exists; otherwise document why it doesn't and what would be needed in a real multi-app setup

No hard deadline.
