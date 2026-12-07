# Database Design

## Database Choice

Qaryati uses PostgreSQL to store village information, sources, contributions, accounts, roles, and audit records.

A relational database fits the system because its records have clear relationships. A contribution belongs to a village, references a source, and can be associated with its creator and reviewer.

PostgreSQL provides foreign keys, uniqueness constraints, transactions, and indexing. These features support data consistency and complement application-level validation.

## Schema Management

Flyway manages schema changes through versioned SQL migrations in:

```text
src/main/resources/db/migration/
```

Hibernate uses `ddl-auto: validate` to check entity mappings against the database schema. It does not automatically create or update the schema.

The migrations introduce the core schema, source links, contribution review workflows, and text-search indexes.

## Core Geographic Relationships

```mermaid
erDiagram
    governorates o|--o{ villages : groups
    villages ||--o{ village_names : has
    villages ||--o{ village_neighbors : origin
    villages ||--o{ village_neighbors : destination
    villages ||--o{ village_sources : references
    sources ||--o{ village_sources : supports
```

A village can reference a governorate. Alternative names belong to individual villages.

`village_neighbors` represents directed relationships between villages. A reverse relationship requires a separate record.

`village_sources` connects villages to sources and stores citation details for each link.

## Contribution Relationships

```mermaid
erDiagram
    villages ||--o{ population_records : has
    villages ||--o{ history_entries : has
    villages ||--o{ heritage_items : has
    villages ||--o{ economic_activities : has
    villages ||--o{ facilities : has
    sources ||--o{ population_records : supports
    sources o|--o{ history_entries : supports
    sources o|--o{ heritage_items : supports
    sources o|--o{ economic_activities : supports
    sources o|--o{ facilities : supports
```

Population records require a source at database level.

Other contribution tables allow nullable source references to preserve compatibility with older records. Their workflow-managed records require a source through additional database constraints.

## Accounts and Roles

```mermaid
erDiagram
    users ||--o{ user_roles : assigned
    roles ||--o{ user_roles : grants
    users o|--o{ audit_logs : performs
```

The `user_roles` table implements the many-to-many relationship between accounts and roles.

Contribution tables also reference users through creator and reviewer fields.

## Geographic Tables

| Table | Main Fields | Purpose |
|---|---|---|
| `governorates` | `id`, `name_ar`, `name_en`, `created_at` | Stores governorate names. |
| `villages` | `id`, `governorate_id`, `name_ar`, `name_en`, `name_origin`, `local_affiliation`, `location_description`, `latitude`, `longitude`, `elevation_m`, `land_area_km2`, timestamps | Stores core village profiles. |
| `village_names` | `id`, `village_id`, `name`, `language_code`, `name_type`, `notes` | Stores alternative village names. |
| `village_neighbors` | `id`, `village_id`, `neighbor_village_id`, `relationship_description` | Stores documented directed relationships between villages. |

Missing geographic values can remain null. Unknown coordinates or areas are not represented as zero.

## Sources and Citations

| Table | Main Fields | Purpose |
|---|---|---|
| `sources` | `id`, `title`, `source_type`, `author_or_organization`, `url`, `publication_date`, `citation_details`, `created_at` | Stores bibliographic information. |
| `village_sources` | `id`, `village_id`, `source_id`, `citation_details`, `linked_at` | Links sources to villages. |

A village-source link documents a general association. Contribution-level `source_id` fields identify the source supporting a particular record.

## Content Tables

| Table | Content-Specific Fields | Purpose |
|---|---|---|
| `population_records` | `population_value`, `reference_year`, `reference_date`, `comparison_context`, `citation_details`, `notes`, `revision`, `supersedes_id`, `legacy_verification_status` | Stores dated population claims and their correction history. |
| `history_entries` | `entry_type`, `title`, `description`, `event_date`, `event_year` | Stores historical descriptions and events. |
| `heritage_items` | `name`, `item_type`, `description`, `latitude`, `longitude` | Stores cultural and heritage information. |
| `economic_activities` | `activity_type`, `name`, `description` | Stores documented economic activities. |
| `facilities` | `name`, `facility_type`, `description`, `latitude`, `longitude` | Stores documented facilities. |

Each content table includes an identity, a village reference, and source and workflow fields appropriate to its records.

## Review Workflow Fields

The contribution tables use the following shared fields:

| Field | Purpose |
|---|---|
| `verification_status` | Records the contribution's review state. |
| `workflow_managed` | Distinguishes records governed by the review workflow from legacy records. |
| `created_by` | References the submitting user. |
| `reviewed_by` | References the reviewing user. |
| `reviewed_at` | Records the review timestamp. |
| `decision_reason` | Stores the review explanation; rejection requires a nonblank reason. |
| `version` | Supports optimistic concurrency control. |
| `created_at`, `updated_at` | Track record creation and updates. |

Workflow-managed records use `PENDING`, `APPROVED`, or `REJECTED`.

Database constraints require pending records to have no completed review information. Reviewed records must identify a reviewer different from the creator and include a review timestamp.

Public visibility and permission checks are additionally enforced by application logic.

## Population Corrections and Conflicts

Population values are stored as source-backed claims rather than a single value overwritten on each update.

- `reference_year` and `reference_date` express the observation period.
- `comparison_context` distinguishes the population scope used for comparison.
- `supersedes_id` links a correction to an earlier record.
- `revision` identifies its revision level.
- A uniqueness constraint prevents multiple direct successors to the same record.
- A partial unique index prevents duplicate workflow-managed claims for the same village, time, source, context, and revision.

Different sources can provide competing claims. Their presence does not automatically establish which claim is correct.

## Account and Audit Tables

| Table | Main Fields | Purpose |
|---|---|---|
| `users` | `id`, `username`, `email`, `password_hash`, `enabled`, `created_at` | Stores accounts and password hashes. |
| `roles` | `id`, `name` | Stores role definitions. |
| `user_roles` | `user_id`, `role_id` | Assigns roles to accounts using a composite primary key. |
| `audit_logs` | `id`, `actor_user_id`, `entity_type`, `entity_id`, `action`, `change_summary`, `occurred_at` | Stores attributable change history. |

Audit entries reference the acting user. The `entity_type` and `entity_id` fields identify the affected business record; `entity_id` is not a foreign key to one specific table.

The schema stores accounts and roles. It does not define a database table for HTTP session persistence.

## Important Constraints

- Required names and descriptions cannot be blank where constrained.
- Latitude values must be between −90 and 90.
- Longitude values must be between −180 and 180.
- Recorded land area must be positive.
- Population values cannot be negative.
- Population records require a reference year or date.
- When both population year and date are supplied, their years must match.
- A village cannot be its own neighbor.
- Directed village-neighbor pairs must be unique.
- Village-source pairs must be unique.
- Usernames, supplied email addresses, and role names have uniqueness constraints.
- Workflow-managed review records enforce valid states and reviewer separation.

Foreign keys protect referenced records. The migrations do not configure cascading deletion of related village content.

## Indexing

Indexes support village lookup, source-reference checks, contribution visibility, and audit retrieval.

Examples include:

- Village governorate and name indexes.
- Population indexes by village and reference year.
- History indexes by village and event year.
- Contribution indexes for visibility and creator-based queries.
- Audit indexes by entity type, entity ID, and timestamp.
- GIN trigram indexes on Arabic, English, and alternative village names.

The `pg_trgm` extension supports substring name searches. The PostgreSQL query planner determines whether to use an index for a particular query.

## Derived Features

Recommendations, comparisons, timelines, geographic neighbor suggestions, and completeness indicators are calculated from existing records.

They do not require separate persistent tables in the current schema. Geographic suggestions do not automatically create documented neighbor relationships.

## Deployment and Data Import

The deployed backend connects to PostgreSQL using environment configuration. Connection credentials are not included in this documentation.

Schema migration and content import are separate operations. Deploying code or applying migrations does not automatically transfer all records from a developer's local database.

Bundled datasets and import scripts support controlled content loading. Imported workflow-managed contributions still follow the review process.

## Related Pages

- [Architecture](Architecture)
- [Security and Authorization](Security-and-Authorization)
- [API Documentation](API-Documentation)
- [Installation and Running](Installation-and-Running)