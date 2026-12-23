# Implementation Plan

See `README.md` for scope, differentiation strategy, data source, and stack. This file tracks phased progress.

## Phase 0 — Snowflake setup, dbt scaffold, ingestion design
- [ ] Create dedicated Snowflake warehouse/database/schema for this project
- [ ] Create a dedicated Snowflake service user for CI, with key-pair auth (RSA key pair generated locally; public key registered to the service user; private key stored as a GitHub Actions secret — never committed)
- [ ] Scaffold dbt project (`dbt init`, folder structure, `profiles.yml` — not committed) pointed at that Snowflake database/schema
- [ ] Design the ingestion checkpoint: a control table in Snowflake holding the last-processed event timestamp, read/updated by each run
- [ ] Write the ingestion script: connect to `https://stream.wikimedia.org/v2/stream/recentchange`, resume from the checkpoint (`?since=`), filter out `meta.domain === 'canary'` events, write new events, update the checkpoint, exit
- [ ] Set up the GitHub Actions scheduled workflow running the ingestion script

## Phase 1 — Staging models
- [ ] One staging model for `recentchange` events (typed columns, canary events already filtered at ingestion)
- [ ] Classify `user` as anonymous (IP-pattern match) vs. identified (username)
- [ ] dbt tests: not-null/unique on keys, accepted values on `type`, freshness

## Phase 2 — Sessionization
- [ ] Gap-based session windows per editor (resolved identity key) per `wiki` (confirm gap threshold — start from GA4's common default of 30 minutes of inactivity)
- [ ] Session-level mart: start/end timestamp, duration, event count, distinct pages touched, anonymous-vs-identified flag

## Phase 3 — Identity segmentation
- [ ] Editor-level dimension: anonymous vs. identified, first-seen/last-seen
- [ ] Document the scope limit explicitly in the model/metric docs: this is segmentation, not cross-session stitching of anonymous editors to a later identity (see README's "Honest scope note on identity")

## Phase 4 — Feature usage / lifecycle metrics
- [ ] DAU/MAU equivalent (distinct editors per day/month, by wiki)
- [ ] Edit-type mix (`type`, namespace) over time — feature-usage proxy
- [ ] Anonymous-vs-identified edit-mix trend
- [ ] Known-editor retention cohorts (week-N retention from first edit)

## Phase 5 — Semantic layer
- [ ] Define standardized metrics via MetricFlow: `daily_active_editors`, `avg_session_duration`, `pct_anonymous_edits`, `week_n_retention`, `edits_by_type`
- [ ] Confirm these are queryable via the MetricFlow CLI against the Snowflake project (no dbt Cloud dependency)

## Phase 6 — Event tracking plan
- [ ] Document naming conventions, event schema, and ownership for the `recentchange` event contract as modeled here, alongside the dbt docs site

No hard deadline.
