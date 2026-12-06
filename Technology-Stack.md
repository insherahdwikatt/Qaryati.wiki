# Technology Stack

Qaryati uses the following technologies and tools.

## Backend

| Technology | Purpose in Qaryati |
|---|---|
| Java 21 | Main backend programming language. |
| Spring Boot | Application configuration and backend runtime. |
| Spring Web MVC | Versioned REST endpoints under `/api/v1`. |
| Jakarta Bean Validation | Request validation before processing. |
| Spring Security | Session authentication, role-based authorization, and CSRF protection. |
| BCrypt | Secure password hashing. |
| Maven and Maven Wrapper | Dependency management, compilation, testing, and packaging. |

## Database and Persistence

| Technology | Purpose in Qaryati |
|---|---|
| PostgreSQL 17 | Relational storage for villages, evidence, sources, users, and audit records. |
| Spring Data JPA and Hibernate | Entity mapping and ordinary persistence operations. |
| Native SQL and Spring JDBC | Search suggestions, population summaries, and bulk analytics queries. |
| Flyway | Versioned database migrations from V1 to V8. |

## Frontend

| Technology | Purpose in Qaryati |
|---|---|
| React | Interactive Arabic user interface and reusable components. |
| JavaScript and CSS | Interface behavior, responsive styling, and RTL presentation. |
| Vite | Frontend development server and production build. |
| Leaflet and MarkerCluster | Interactive village maps and marker clustering. |
| Browser Print API | Printing village cards or saving them as PDF. |

## External Geographic Services

| Service | Purpose in Qaryati |
|---|---|
| OpenStreetMap Nominatim | Coordinate suggestions that administrators can explicitly apply. |
| OpenStreetMap map tiles | Background map imagery in the interactive interface. |

Geocoding and map tiles serve different purposes. Geocoding retrieves location
suggestions, while map tiles provide the visual map background.

## Performance and Observability

| Technology | Purpose in Qaryati |
|---|---|
| Caffeine and Spring Cache | Caching selected public reads and successful geocoding lookups. |
| Spring Boot Actuator | Application health and information endpoints. |
| SLF4J and application logging | Request correlation and operational troubleshooting. |
| k6 | Read-heavy and write-oriented HTTP load-testing scenarios. |

## Testing and Code Quality

| Technology | Purpose in Qaryati |
|---|---|
| JUnit | Automated backend tests. |
| Spring Boot Test and MockMvc | Application integration and HTTP API tests. |
| Testcontainers | Disposable PostgreSQL databases for integration tests. |
| Node.js Test Runner | Frontend utility tests. |
| ESLint | Static checks for frontend code. |

## Development and Packaging Tools

| Tool | Purpose in Qaryati |
|---|---|
| Git and GitHub | Version control, feature branches, pull requests, and collaboration. |
| Docker and Docker Compose | Containerized backend and PostgreSQL environment. |
| springdoc-openapi and Swagger UI | Generated API schemas and interactive API documentation. |
| PowerShell | Explicit village-data export, import, and verification scripts. |
| IntelliJ IDEA | Java development environment. |

## Recommendation Implementation

Village recommendations use a deterministic, content-based algorithm implemented
in Java with the Strategy Pattern. They do not depend on an external AI service,
a trained machine-learning model, or an LLM.