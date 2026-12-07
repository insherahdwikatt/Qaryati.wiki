# System Architecture

## Architectural Style

Qaryati uses a modular monolith for its Spring Boot backend, with a separately deployed React frontend.

The backend is one application organized into feature-based packages. These features share a PostgreSQL database and common infrastructure for security, validation, error handling, caching, and auditing.

Deploying the frontend and backend separately does not make the backend a microservices architecture.

## Why This Architecture Was Chosen

A modular monolith fits the project's scope and team size. It provides clear organization without requiring distributed service communication or multiple backend deployments.

The shared database supports relationships between villages, sources, contributions, users, and audit records. Related changes can be handled within database transactions.

Feature-based organization also makes it easier for team members to develop different parts of the system while following shared conventions.

## Deployment Structure

```mermaid
flowchart TD
    U["User's Browser"] --> V["React Frontend on Vercel"]
    V --> P["Vercel /api Rewrite"]
    P --> B["Spring Boot Backend on Microsoft Azure"]
    B --> D[("PostgreSQL Database on Microsoft Azure")]
    B --> N["Nominatim Geocoding"]
    U --> O["OpenStreetMap Tiles"]
    A["Public Apidog Documentation"] -. "Documents backend endpoints" .-> B
```

| Component | Responsibility |
|---|---|
| React frontend | Displays village information, maps, contribution forms, review tools, and exploration features. |
| Vercel | Hosts frontend assets and forwards requests under `/api` to the Azure backend. |
| Spring Boot backend | Processes requests, applies business and security rules, and accesses the database. |
| PostgreSQL | Stores application data and enforces relational constraints. |
| Microsoft Azure | Hosts the Spring Boot backend and PostgreSQL database. |
| Nominatim | Provides coordinate lookup results through the backend geocoding integration. |
| OpenStreetMap | Supplies map tiles requested by the browser. |
| Apidog | Publishes the API contract and request examples. |

Apidog is a documentation and API exploration tool; it is not an intermediate component in the website's normal request flow.

## Frontend-to-Backend Communication

The frontend reads its API base URL from `VITE_API_URL`. If the variable is absent, it falls back to the local development backend.

The repository includes `frontend/vercel.json`, which forwards:

```text
/api/:path*
```

to:

```text
https://qaryati-api-mh.azurewebsites.net/api/:path*
```

When the frontend uses `/api/v1` as its API base, browser requests go through the Vercel origin and are forwarded to the backend.

The backend can also be accessed directly using its Azure URL. Cross-origin browser requests remain subject to the backend's configured CORS policy.

## Backend Layers

Most feature workflows follow a controller, service, and repository structure.

```mermaid
flowchart TD
    C["Controller"] --> S["Service"]
    S --> R["Repository or SQL Query"]
    R --> D[("PostgreSQL")]
    S --> A["Audit Recording"]
    A --> D
```

### Controllers

Controllers define HTTP endpoints and accept request parameters and request bodies.

They use request and response DTOs to define the API representation. Validation and exception handling produce consistent responses for invalid requests.

### Services

Services implement business rules, including:

- Checking related villages and sources.
- Applying contribution ownership and review rules.
- Managing transactions.
- Recording audited changes.
- Selecting information permitted for public responses.
- Computing recommendations, comparisons, timelines, and data-quality results.

### Repositories and SQL Queries

Spring Data JPA repositories handle persistence and common database queries.

Selected read operations use dedicated SQL queries through Spring JDBC where bulk retrieval or aggregation is useful.

Some simple read-only operations access repositories directly from controllers. The layer structure describes the main organization rather than an identical call sequence for every endpoint.

## Feature-Based Modules

| Area | Responsibility |
|---|---|
| Governorates and villages | Core geographic profiles and village management. |
| Population | Population records, review, corrections, and conflict handling. |
| History and heritage | Historical entries and cultural information. |
| Economic activities and facilities | Economic information and documented facilities. |
| Alternative names and neighbors | Village names and documented village relationships. |
| Sources and references | Source records and links supporting village information. |
| Authentication and authorization | Accounts, sessions, roles, and access rules. |
| Audit | Recording attributable changes. |
| Geocoding | External coordinate lookup and controlled application of results. |
| Exploration and analytics | Recommendations, comparison, timelines, nearby suggestions, and completeness indicators. |
| Data import | Importing documented datasets using supported workflows. |

## Contribution and Review Workflow

Workflow-managed content uses pending, approved, and rejected states.

Contributors submit information with supporting sources. Authorized reviewers assess submissions, and public endpoints expose approved content according to their visibility rules.

The system separates submission from approval and prevents users from approving their own contributions where the review rules apply.

Population corrections preserve links to earlier records rather than silently replacing reviewed historical values.

## Shared Infrastructure

### Security

Spring Security applies explicit endpoint access rules.

Authentication uses server-side HTTP sessions. User accounts and roles are stored in PostgreSQL; this does not imply that HTTP sessions are persisted in the database.

CSRF protection applies to state-changing requests, including authentication operations. Passwords are hashed using BCrypt.

### Validation and Error Handling

Request validation and business checks reject invalid inputs.

Errors use structured Problem Detail responses. Internal implementation details are kept out of client-facing error messages.

### Auditing and Transactions

Audited changes record the actor, action, affected entity, and change information.

Audit recording participates in the relevant database transaction so that required audit records and business changes succeed or fail together.

### Caching

Caffeine caches selected public reads, including governorate information and village details.

Caching is applied selectively; it does not cover every query or analytical feature.

### External Integration Reliability

The geocoding integration uses configurable timeouts, pacing, retries for eligible failures, and caching.

Coordinate lookup and applying coordinates are separate operations. An external result does not automatically overwrite village information.

## Deployment Configuration

The application provides development, test, and production configuration profiles.

The production configuration requires database connection settings through environment variables and enables secure session cookies by default. API documentation endpoints can be enabled or disabled through configuration.

Repository defaults describe supported behavior. The active hosting settings determine which profile and options are used by a particular deployment.

## Public Links

- Website: https://qaryati-five.vercel.app/
- Backend: https://qaryati-api-mh.azurewebsites.net
- API documentation: https://ydz42ovs0s.apidog.io/

## Architecture Decisions

Architecture Decision Records in `docs/adr/` explain significant choices, including the backend structure, authentication, auditing, population workflows, geocoding, recommendations, and comparison.

## Related Pages

- [Technology Stack](Technology-Stack)
- [Database Design](Database-Design)
- [Security and Authorization](Security-and-Authorization)
- [External Integrations](External-Integrations)
- [Installation and Running](Installation-and-Running)