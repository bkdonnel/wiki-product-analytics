# Flood-It Product Analytics

A personal analytics-engineering portfolio project: builds an analytics-ready product data layer — sessions, identity resolution, feature usage, and lifecycle metrics — on top of real mobile-app event data, using dbt and Snowflake.

## Why this project exists

Scoped specifically to close gaps identified against a target role (Senior Analytics Engineer, Product Analytics) that existing portfolio projects don't cover: hands-on dbt development, event/clickstream data modeling, session reconstruction, identity resolution across devices, and a semantic layer over standardized product metrics. Existing projects (Whoop Analytics, Stock Market Analytics) demonstrate pipeline engineering and orchestration, but on health/market data, not event/clickstream data, and without dbt.

## Differentiation strategy

The goal isn't to out-analyze Google's own published example for this dataset (a BigQuery ML churn-prediction walkthrough already exists for it) — trying to "discover" a better insight than that is a losing game. The differentiator here is the **analytics engineering**, not the insight:

- Correct session reconstruction (gap-based windowing — a session ends after N minutes of inactivity — not a naive `DATE_TRUNC`)
- Identity resolution between anonymous device IDs and logged-in users
- A documented event tracking plan (naming conventions, event schemas, ownership) as a first-class deliverable, not just code
- A semantic layer exposing standardized metrics (DAU/MAU, retention, feature adoption) so consumers query one definition instead of re-deriving it per dashboard
- dbt tests enforcing data quality at each layer

## Data sources

### Primary: Flood-It! GA4/Firebase sample
- `firebase-public-project.analytics_153293282` in BigQuery
- Real (obfuscated) GA4 event-export data from Flood-It!, a puzzle game on Android and iOS
- 114 days of event data, standard GA4 schema (`event_name`, `event_timestamp`, `user_pseudo_id`, nested `event_params`/`user_properties`, device/geo/traffic-source fields)
- Chosen over the more commonly-used GA4 ecommerce sample because it's **mobile app** data — a more direct match to a product-analytics role that explicitly covers mobile apps and Android

### Secondary / stretch: GA4 Merchandise Store ecommerce sample
- `bigquery-public-data.ga4_obfuscated_sample_ecommerce`
- Same GA4 schema, different app (ecommerce web, not mobile game)
- If time allows: layer this in as a second "app" to demonstrate cross-app/cross-platform identity resolution, closer to how a real product-analytics team at a multi-app company would need to stitch identity

## Stack (planned)

- **Source**: BigQuery public datasets. Open decision for Phase 0: query BigQuery directly via `dbt-bigquery`, or export into Snowflake first to work in the JD-required warehouse end-to-end — leaning toward the Snowflake path since directly demonstrating that stack is the point.
- **Transform**: dbt — staging models → sessionization/identity-resolution marts → semantic layer
- **Warehouse**: Snowflake
- **Docs**: a written event tracking plan (naming conventions, event schemas, ownership) alongside the dbt docs site

No dashboard/app layer is currently planned — this project's deliverable is the modeling layer and its documentation, not a UI.

## Build sequencing

1. **Phase 0**: Decide BigQuery → Snowflake ingestion path; scaffold dbt project.
2. **Phase 1**: Staging models (flatten nested `event_params`/`user_properties`) + data-quality tests.
3. **Phase 2**: Sessionization — gap-based session windows.
4. **Phase 3**: Identity resolution — anonymous `user_pseudo_id` → logged-in `user_id`.
5. **Phase 4**: Feature usage / lifecycle metrics — DAU/MAU, retention cohorts, feature adoption.
6. **Phase 5**: Semantic layer (dbt metrics / MetricFlow) exposing standardized metric definitions.
7. **Phase 6**: Event tracking plan document.
8. **Phase 7 (stretch)**: Add the Merchandise Store dataset; cross-app identity resolution.

No hard deadline — see `IMPLEMENTATION.md` for current progress.
