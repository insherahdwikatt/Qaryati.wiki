# Database Design

## Database and Persistence

Qaryati uses PostgreSQL 17 as its relational database.

Spring Data JPA and Hibernate handle ordinary persistence operations.
Selected search, reporting, and analytics queries use native SQL and Spring JDBC.

Flyway manages schema changes through migrations V1–V8.
Hibernate validates the schema rather than creating or updating it automatically.

## Design Rationale

The relational model supports:

- Structured village information and administrative relationships.
- Multiple dated population claims rather than one permanent population value.
- Source-backed evidence and citation details.
- Contribution ownership and independent review.
- Correction history and competing population claims.
- Referential integrity and transactional auditing.

Unknown information can remain null instead of being replaced with invented values.

## Schema Overview

The migrations define 15 application tables.

| Table | Purpose |
|---|---|
| `governorates` | Administrative governorates. |
| `villages` | Core village identity and geographic information. |
| `village_names` | Alternative names and transliterations. |
| `village_neighbors` | Directed relationships between villages. |
| `sources` | Publications, websites, reports, and other references. |
| `village_sources` | Village-level source associations and citations. |
| `population_records` | Dated population evidence, reviews, and corrections. |
| `history_entries` | Historical descriptions and dated events. |
| `heritage_items` | Cultural and heritage information. |
| `economic_activities` | Economic activities and agricultural information. |
| `facilities` | Public facility information. |
| `users` | User accounts and password hashes. |
| `roles` | Application roles. |
| `user_roles` | User-to-role assignments. |
| `audit_logs` | Actor-attributed records of supported changes. |

## Identity and Geography Tables

| Table | Important Columns |
|---|---|
| `governorates` | `id`, `name_ar`, `name_en`, `created_at` |
| `villages` | `id`, `governorate_id`, `name_ar`, `name_en`, `name_origin`, `local_affiliation`, `location_description`, `latitude`, `longitude`, `elevation_m`, `land_area_km2`, `created_at`, `updated_at` |
| `village_names` | `id`, `village_id`, `name`, `language_code`, `name_type`, `notes` |
| `village_neighbors` | `id`, `village_id`, `neighbor_village_id`, `relationship_description` |

A governorate can contain many villages. The village's governorate
foreign key is nullable to support incomplete administrative information.

A village can have multiple alternative names.

Neighbor relationships are directed: a relationship from A to B does not
automatically create a relationship from B to A. Self-links and duplicate
directed pairs are rejected.

## Sources and Citations

| Table | Important Columns |
|---|---|
| `sources` | `id`, `title`, `source_type`, `author_or_organization`, `url`, `publication_date`, `citation_details`, `created_at` |
| `village_sources` | `id`, `village_id`, `source_id`, `citation_details`, `linked_at` |

`village_sources` implements a many-to-many relationship between villages
and sources. Each village/source pair is unique.

Individual evidence records also reference their supporting source.
This distinguishes a general village reference from the source supporting
a specific population figure or content record.

A source may support multiple records.

## Population Evidence

`population_records` stores historical observations independently from
the village profile.

| Column Group | Columns |
|---|---|
| Identity and relationships | `id`, `village_id`, `source_id` |
| Observation | `population_value`, `reference_year`, `reference_date`, `comparison_context` |
| Documentation | `citation_details`, `notes` |
| Ownership and timestamps | `created_by`, `created_at`, `updated_at` |
| Review | `verification_status`, `workflow_managed`, `reviewed_by`, `reviewed_at`, `decision_reason`, `version` |
| Corrections and legacy handling | `revision`, `supersedes_id`, `legacy_verification_status` |

Important rules:

- Population values cannot be negative.
- A temporal reference is required.
- When both a year and exact date exist, their years must agree.
- Workflow-managed claims require a source, author, year, and nonblank comparison context.
- Different sources may provide different values for the same village and year.
- Claim identity includes the village, year, exact date, source, comparison context, and revision.
- Corrections create successor records through `supersedes_id`.
- A record can have at most one direct successor.
- Existing legacy evidence is retained rather than automatically approved.

There is no global unique constraint on `(village_id, reference_year)`,
because that would prevent the preservation of competing evidence.

## Reviewed Content Tables

| Table | Main Content Columns |
|---|---|
| `history_entries` | `entry_type`, `title`, `description`, `event_date`, `event_year` |
| `heritage_items` | `name`, `item_type`, `description`, `latitude`, `longitude` |
| `economic_activities` | `activity_type`, `name`, `description` |
| `facilities` | `name`, `facility_type`, `description`, `latitude`, `longitude` |

These tables also contain:

- `id`, `village_id`, and `source_id`.
- `created_by`, `created_at`, and `updated_at`.
- `verification_status` and `workflow_managed`.
- `reviewed_by`, `reviewed_at`, and `decision_reason`.
- `version` for concurrent-update protection.

Some source and actor columns remain nullable at the schema level for
legacy compatibility. Database workflow constraints require them for
managed submissions.

## Review State and Concurrency

Workflow-managed evidence uses these states:

- `PENDING`
- `APPROVED`
- `REJECTED`

Pending records have no completed review metadata.
Reviewed records require a reviewer and review timestamp.
The reviewer must differ from the author, and rejection requires a reason.

Public visibility is enforced by application queries and services:
only approved, workflow-managed evidence is publicly exposed.

Version fields and expected-version checks protect against stale updates
and review decisions.

## Users, Roles, and Auditing

| Table | Important Columns |
|---|---|
| `users` | `id`, `username`, `email`, `password_hash`, `enabled`, `created_at` |
| `roles` | `id`, `name` |
| `user_roles` | `user_id`, `role_id` |
| `audit_logs` | `id`, `actor_user_id`, `entity_type`, `entity_id`, `action`, `change_summary`, `occurred_at` |

`user_roles` uses the composite primary key `(user_id, role_id)`,
allowing users to hold multiple roles.

Passwords are stored as BCrypt hashes rather than plaintext.

Audit entries reference their actor through a user foreign key.
The audited target is identified by `entity_type` and `entity_id` without
a target foreign key, allowing audit history to remain after an allowed deletion.

Structured change summaries are stored as JSON text in `change_summary`.

Required audit entries and their business changes share the same transaction.

## Entity Relationship Diagrams

The diagrams focus on relationships. Column details are documented above.

### Village Identity and Source Associations

```mermaid
erDiagram
    GOVERNORATES |o--o{ VILLAGES : contains
    VILLAGES ||--o{ VILLAGE_NAMES : has
    VILLAGES ||--o{ VILLAGE_NEIGHBORS : origin
    VILLAGES ||--o{ VILLAGE_NEIGHBORS : destination
    VILLAGES ||--o{ VILLAGE_SOURCES : cites
    SOURCES ||--o{ VILLAGE_SOURCES : supports
```

### Village Evidence

```mermaid
erDiagram
    VILLAGES ||--o{ POPULATION_RECORDS : has
    VILLAGES ||--o{ HISTORY_ENTRIES : has
    VILLAGES ||--o{ HERITAGE_ITEMS : has
    VILLAGES ||--o{ ECONOMIC_ACTIVITIES : has
    VILLAGES ||--o{ FACILITIES : has
    SOURCES ||--o{ POPULATION_RECORDS : supports
    SOURCES |o--o{ HISTORY_ENTRIES : supports
    SOURCES |o--o{ HERITAGE_ITEMS : supports
    SOURCES |o--o{ ECONOMIC_ACTIVITIES : supports
    SOURCES |o--o{ FACILITIES : supports
    POPULATION_RECORDS |o--o| POPULATION_RECORDS : supersedes
```

Source relationships shown as optional reflect legacy-compatible columns.
Managed content requires a source.

### Accounts and Attribution

```mermaid
erDiagram
    USERS ||--o{ USER_ROLES : holds
    ROLES ||--o{ USER_ROLES : assigned
    USERS |o--o{ AUDIT_LOGS : performs
    USERS |o--o{ POPULATION_RECORDS : authors_or_reviews
    USERS |o--o{ HISTORY_ENTRIES : authors_or_reviews
    USERS |o--o{ HERITAGE_ITEMS : authors_or_reviews
    USERS |o--o{ ECONOMIC_ACTIVITIES : authors_or_reviews
    USERS |o--o{ FACILITIES : authors_or_reviews
```

Author and reviewer attribution use separate foreign-key columns,
summarized together in the diagram.

## Data Types and Integrity

- Generated `BIGINT` identifiers are used for most primary keys.
- `TIMESTAMPTZ` stores timestamps.
- `DATE` and integer year fields preserve documented temporal precision.
- `NUMERIC` stores coordinates and geographic measurements.
- `TEXT` stores descriptions, citations, and audit summaries.
- Foreign keys prevent references to nonexistent records.
- Referenced records are protected by non-cascading foreign keys.
- Latitude and longitude have database range checks.
- Village land area must be positive when provided.
- Required names and descriptions have nonblank checks.

Application validation adds rules such as requiring coordinate pairs.
Not every application rule is implemented as a database constraint.

## Indexing and Native SQL

Indexes support common access patterns, including:

- Village filtering by governorate.
- Alternative-name lookup.
- Population history by village and year.
- Historical entries by village and year.
- Reviewed-content visibility.
- Audit lookup by target and time.

V8 adds `pg_trgm` GIN indexes for village and alternative names.

Selected native queries provide:

- Ranked village-name suggestions.
- Governorate population summaries preserving competing claims.
- Bulk evidence-coverage calculations.
- Recommendation feature retrieval.
- Multi-village comparison data.

The documented small-fixture search improvement primarily came from
rewriting the suggestion query. The measured PostgreSQL plan did not
select the new GIN indexes at that dataset size.

## Migration History

| Migration | Purpose |
|---|---|
| V1 | Initial schema, relationships, constraints, and indexes. |
| V2 | Village-to-source associations. |
| V3 | Population review, correction lineage, and legacy handling. |
| V4 | History review workflow. |
| V5 | Heritage ownership and review workflow. |
| V6 | Economic activity sources, ownership, and review workflow. |
| V7 | Facility sources, ownership, and review workflow. |
| V8 | Trigram indexes for village-name suggestions. |

Applied migrations are preserved. Future schema changes should use a new migration.

## Current Boundaries

Recommendations, comparisons, timelines, and coverage reports derive
results from existing tables; they do not introduce separate analytics tables.

The schema does not include PostGIS, a general soft-delete mechanism,
or a dedicated geocoding-history table. Applied geocoding provenance is
recorded in audit entries.

Land-area records do not contain enough boundary and date metadata to
automatically verify alignment with population observations. Consequently,
derived population density is explicitly presented as indicative.