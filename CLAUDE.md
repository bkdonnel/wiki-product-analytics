# CLAUDE.md

## Project

Wiki Product Analytics — see `README.md` for full project scope, differentiation strategy, data source, stack, and build sequencing, and `IMPLEMENTATION.md` for the phased build plan and current progress.

As of 2026-12-23: pivoted from an earlier plan (static GA4 "Flood-It!" sample dataset — the repo was originally named `flood-it-product-analytics`) to Wikimedia EventStreams' live `mediawiki.recentchange` feed, specifically to support a real incremental-ingestion story the static dataset couldn't. Repo and local folder renamed to `wiki-product-analytics`. No code yet. Starting Phase 0: Snowflake setup (warehouse/database/schema, key-pair-authenticated CI service user), dbt project scaffold, and ingestion-script/checkpoint design. Snowflake account is a paid account through a third-party educator (not an employer account) — confirmed fine to build on.
