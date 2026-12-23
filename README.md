# Wiki Product Analytics

A personal analytics-engineering portfolio project: builds an analytics-ready product data layer — sessions, identity segmentation, feature usage, and lifecycle metrics — on top of a real, continuously-updating event stream, using dbt and Snowflake.

## Why this project exists

Scoped specifically to close gaps identified against a target role (Senior Analytics Engineer, Product Analytics) that existing portfolio projects don't cover: hands-on dbt development, event-stream data modeling, session reconstruction, identity resolution, and a semantic layer over standardized product metrics. Existing projects (Whoop Analytics, Stock Market Analytics) demonstrate pipeline engineering and orchestration, but on health/market data, not event-stream data, and without dbt.

An earlier version of this plan used Google's static GA4 "Flood-It!" sample dataset (hence the repo's original name). That data doesn't update, so it couldn't support a genuine incremental-ingestion story — this pivoted to a live public event stream instead, specifically to build real incremental/idempotent ingestion, not just model a frozen file.

## Differentiation strategy

The differentiator here is the **analytics engineering**, not any novel insight:

- A real incremental ingestion job against a live stream — checkpointed, resumable, idempotent — not a one-time historical load
- Correct session reconstruction (gap-based windowing — a session ends after N minutes of inactivity — not a naive `DATE_TRUNC`)
- Identity segmentation between anonymous and identified activity
- A documented event tracking plan (naming conventions, event schemas, ownership) as a first-class deliverable, not just code
- A semantic layer exposing standardized metrics (DAU/MAU, retention, feature adoption) so consumers query one definition instead of re-deriving it per dashboard
- dbt tests enforcing data quality at each layer

## Data source

**Wikimedia EventStreams — `mediawiki.recentchange`**
- `https://stream.wikimedia.org/v2/stream/recentchange` — a public, unauthenticated Server-Sent-Events stream of every edit/log action across all public Wikimedia wikis, in real time
- Resumable via `Last-Event-ID` / `?since=<ISO-8601>`, ~7–31 day replay window, ~15 min connection timeout (reconnect required)
- Key fields: `user` (IP for anonymous edits, username for logged-in edits — the two are unambiguous by MediaWiki convention), `type` (edit/new/log/categorize/external), `wiki`/`server_name` (which site), `namespace`, `timestamp`, `bot`, plus log subtype fields
- **Honest scope note on identity**: this stream gives genuine anonymous-vs-identified *segmentation* (two real populations, inferred from whether `user` is an IP or a username), not identity *stitching* — there's no event linking a specific anonymous IP's past edits to the same person's later username. The project's identity-resolution work is scoped accordingly: classify and analyze anonymous vs. identified activity, not claim to de-anonymize editors.

## Stack

- **Ingestion**: Python — connects to the SSE stream on a schedule, resumes from a checkpoint, writes new events, exits (not a 24/7 listener)
- **Orchestration**: GitHub Actions scheduled workflow (cron) — run history is visible in the repo itself as evidence the job runs unattended
- **Checkpoint state**: a small control table in Snowflake (last-processed timestamp), not a local file — keeps the job idempotent/resumable
- **Warehouse**: Snowflake
- **Transform**: dbt-core + dbt-snowflake — staging → sessionization/identity marts → semantic layer
- **Testing**: dbt tests (+ possibly `dbt-expectations`) at each layer
- **Semantic layer**: MetricFlow, defining standardized metrics (`daily_active_editors`, `avg_session_duration`, `pct_anonymous_edits`, `week_n_retention`, `edits_by_type`, etc.)
- **Docs**: `dbt docs generate` site + a separate markdown event-tracking-plan document (naming conventions, event schema, ownership) describing the *source* event contract

**Deliverable is code/docs only** — no dashboard or app layer. This project's point is proving the modeling/dbt/semantic-layer side specifically; an existing project (Whoop Analytics) already demonstrates the dashboard-building side.

## Build sequencing

1. **Phase 0**: Snowflake setup (warehouse/database/schema, key-pair-authenticated service user for CI), dbt project scaffold, ingestion script + checkpoint design.
2. **Phase 1**: Staging models + data-quality tests.
3. **Phase 2**: Sessionization — gap-based session windows per editor per wiki.
4. **Phase 3**: Identity segmentation — anonymous (IP) vs. identified (username).
5. **Phase 4**: Feature usage / lifecycle metrics — DAU/MAU, retention cohorts, edit-type/namespace mix.
6. **Phase 5**: Semantic layer (MetricFlow) exposing standardized metric definitions.
7. **Phase 6**: Event tracking plan document.

No hard deadline — see `IMPLEMENTATION.md` for current progress.
