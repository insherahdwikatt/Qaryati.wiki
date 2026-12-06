# System Architecture

## Architectural Style

Qaryati uses a **modular monolith**: one Spring Boot application connected
to one PostgreSQL database, with backend code organized into feature packages.

The React frontend is a separate application that communicates with the
backend through REST endpoints under `/api/v1`.

This structure supports the project's size and team workflow while keeping
deployment and transactions simpler than a distributed microservices system.

## High-Level Architecture

```mermaid
flowchart TD
    A["React Arabic RTL Frontend"] --> B["Security and Request Filters"]
    B --> C["REST Controllers and Validated DTOs"]
    C --> D["Feature Services"]
    D --> E["JPA Repositories and Native SQL"]
    E --> F["PostgreSQL Database"]
    D --> G["Transactional Audit Service"]
    G --> F
    D --> H["Geocoding Provider Interface"]
    H --> I["Nominatim Adapter"]
    I --> J["External Nominatim API"]
```

The frontend also requests OpenStreetMap tiles for map display.
Map tiles are separate from the backend's geocoding integration.

## Layer Responsibilities

| Component | Responsibility |
|---|---|
| Controllers | Handle HTTP requests, validate request DTOs, and return responses. |
| Services | Apply business rules, authorization, ownership checks, and transaction boundaries. |
| Repositories | Retrieve and persist data using JPA, Spring JDBC, and selected native SQL. |
| Entities | Map persistent application data to database tables. |
| Request and response DTOs | Define API inputs and outputs and control exposed information. |
| Shared infrastructure | Provide consistent errors, security, caching, rate limiting, and logging. |

The backend follows these layers in general. Some read-only aggregates
access repositories directly from their controllers. Package boundaries
are maintained through code organization and conventions rather than
independently deployed services.

## Feature Modules

| Package | Main Responsibility |
|---|---|
| `governorate` | Administrative governorate lookup and protected creation. |
| `village` | Village profiles, search, alternative names, source links, and neighbor relationships. |
| `population` | Dated population claims, review, corrections, conflicts, and summaries. |
| `history` | Source-backed historical records and review. |
| `heritage` | Cultural and heritage records and review. |
| `economy` | Economic and agricultural information and review. |
| `facility` | Public facility information and review. |
| `source` | Source management and public source references. |
| `audit` | Actor-attributed change records and protected audit queries. |
| `user` | Registration, persisted accounts, roles, and authentication support. |
| `geography` | External geocoding suggestions and administrator-approved coordinate application. |
| `dataquality` | Evidence coverage scoring and administrative gap reports. |
| `recommendation` | Explainable content-based village recommendations. |
| `comparison` | Side-by-side comparison of two to four villages. |
| `timeline` | Chronological presentation of dated history and population evidence. |
| `starter` | Explicit import of a curated starter dataset. |
| `seed` | Optional synthetic development fixtures for performance testing. |
| `config` and `shared` | Cross-cutting configuration and common application contracts. |

## Request Processing

A typical request follows this sequence:

1. Request filters establish a correlation ID and apply applicable security controls.
2. Spring Security checks the endpoint's access policy.
3. The controller accepts and validates the request.
4. The service checks business rules, ownership, and record state.
5. Repositories read or modify database records.
6. Supported mutations create audit records within the business transaction.
7. The application returns a response DTO or a consistent error response.

Public responses omit private author and review metadata where required
by the relevant module's visibility policy.

## Review and Data Integrity

New reviewable evidence starts as `PENDING`. Public readers see approved,
workflow-managed evidence.

Population review allows eligible verifiers and administrators.
History, heritage, economy, and facility review require an administrator.
Self-review is prohibited.

Updates and review decisions use version checks to reject stale requests.
Population corrections create successor claims instead of overwriting
reviewed evidence.

Required audit records are written in the same transaction as the business
change. If audit persistence fails, the business change is rolled back.

Database foreign keys and constraints complement application validation
and prevent unsafe deletion of referenced records.

## External Integration

Geocoding is isolated behind a `GeocodingProvider` interface and a Nominatim
adapter. This separates business logic from the external provider.

The integration includes:

- Connection and response timeouts.
- Bounded retries for eligible transient failures.
- Request pacing.
- Successful-result caching.
- Controlled service-unavailable responses.

Suggestions do not automatically modify village data. An administrator
must explicitly select a suggestion, and applying it records coordinate
provenance in the audit history.

## Analytics Design

Analytics are read-only and use approved evidence.

- Recommendations use seven similarity strategies with explicit
  missing-data handling and explainable scores.
- Comparison uses a fixed number of bulk queries to avoid per-village
  query growth.
- Coverage scoring measures whether evidence exists across six dimensions;
  it does not measure factual accuracy.
- Timelines retain the precision of documented dates.
- Geographic neighbor suggestions remain separate from documented
  neighbor relationships.

## Security and Caching

Authentication uses server-side sessions and BCrypt password hashing.
Unsafe requests require CSRF protection. Endpoint allowlisting,
method-level permissions, ownership rules, and workflow checks work together.

Caffeine caches selected public reads. Recommendation and comparison
results are not cached, avoiding stale analytics after evidence changes.

Caches and rate-limit state are local to each running application instance.

## Why This Architecture Was Chosen

- **Manageable complexity:** One backend deployment suits the project scope.
- **Feature organization:** Related code stays within identifiable modules.
- **Transactional consistency:** Business changes and audit records can commit together.
- **Testability:** Services, calculators, strategies, repositories, and APIs can be tested separately.
- **Provider independence:** The geocoding interface isolates external-service details.
- **Efficient reads:** Bulk SQL supports cross-module analytics without repeated per-record queries.

## Trade-offs

Modules share a database and are deployed together. Their boundaries are
not enforced as independent services.

The current in-memory caching and rate limiting are designed for a single
application instance. Multiple instances would require additional
coordination.

These are deliberate limits of the current implementation.