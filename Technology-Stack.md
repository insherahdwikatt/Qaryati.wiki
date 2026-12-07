# Technology Stack

Qaryati uses a Java backend, a React frontend, and a PostgreSQL relational database. The tools below support development, security, testing, documentation, and deployment.

## Backend

| Technology | Purpose |
|---|---|
| Java 21 | Main backend programming language. |
| Spring Boot | Application configuration, startup, and backend integration. |
| Spring Web MVC | REST endpoints and HTTP request handling. |
| Spring Data JPA and Hibernate | Entity mapping and repository-based database access. |
| Spring JDBC | SQL queries used by selected search and analytical features. |
| Jakarta Validation | Validation of incoming request data. |
| Spring Security | Session authentication, CSRF protection, and role-based authorization. |
| BCrypt | Hashing user passwords. |
| Caffeine | In-memory caching for selected public read operations. |
| Spring Boot Actuator | Application health and operational information. |
| Maven and Maven Wrapper | Dependency management, compilation, testing, and packaging. |

## Frontend

| Technology | Purpose |
|---|---|
| JavaScript and JSX | Frontend application logic and component definitions. |
| React | Interactive pages, reusable components, and application state. |
| Vite | Frontend development server and production build. |
| CSS | Styling, responsive layouts, Arabic RTL presentation, and print formatting. |
| Fetch API | Communication with backend endpoints. |
| Leaflet | Interactive map display. |
| Leaflet.markercluster | Grouping nearby village markers on the map. |
| Browser Print API | Printing village cards or saving them as PDF through the browser. |
| ESLint | Static checks for frontend code. |

The frontend API base URL is configurable through `VITE_API_URL`. When it is not supplied, the application falls back to the local development backend.

## Database

| Technology | Purpose |
|---|---|
| PostgreSQL | Persistent storage for village information, sources, accounts, roles, and audit records. |
| Flyway | Versioned database schema migrations. |

Foreign keys, uniqueness rules, and other database constraints complement application validation. Hibernate validates the schema rather than automatically creating or updating it.

## External Services and Data Sources

| Service or Source | Purpose |
|---|---|
| OpenStreetMap | Map tiles and map links. |
| Nominatim | Backend integration for looking up geographic coordinates. |
| Wikimedia Commons | Sources for village photographs, with attribution and licensing information maintained in the project. |
| ARIJ, PCBS, UNESCO, and other documented references | Research sources for village information. |

Research references are distinct from runtime API integrations. More details are provided in [External Integrations](External-Integrations).

## Testing and Verification

| Tool | Purpose |
|---|---|
| JUnit and Spring Boot Test | Automated backend tests. |
| MockMvc | Testing HTTP endpoints and security behavior. |
| Node.js Test Runner | Automated checks for selected frontend data-processing logic. |
| k6 | Read and write workload testing and performance comparisons. |
| PowerShell verification scripts | Testing data import behavior and repeatability. |
| Git diff checks | Detecting whitespace errors in changes. |
| Testcontainers | Disposable PostgreSQL instances for isolated backend integration tests. |

Test execution and performance results are documented separately in [Testing and Performance](Testing-and-Performance).

## Documentation

| Tool | Purpose |
|---|---|
| springdoc-openapi | Generating the OpenAPI specification from the backend. |
| Swagger UI | Interactive API exploration when enabled in the deployment configuration. |
| Apidog | Publishing public API documentation and configuring the deployed backend URL. |
| GitHub Wiki and Markdown | System documentation, setup instructions, and development notes. |
| Mermaid | Architecture and database diagrams. |
| Architecture Decision Records | Recording significant design decisions and their justification. |

Public API documentation: https://ydz42ovs0s.apidog.io/

## Deployment and Collaboration

| Tool or Platform | Purpose |
|---|---|
| Git | Version control and change history. |
| GitHub | Repository hosting, branches, pull requests, and team collaboration. |
| Docker | Building a container image for the Spring Boot backend. |
| Docker Compose | Running the backend and PostgreSQL together locally. |
| Vercel | Hosting the built frontend and forwarding `/api` requests to the backend. |
| Microsoft Azure | Hosting the Spring Boot backend and PostgreSQL database. |

The backend Dockerfile uses separate Java build and runtime stages. The frontend is built and deployed separately.

Deployment configuration and credentials are supplied through environment settings. Passwords and other secrets should not be included in published documentation.

## Related Pages

- [Architecture](Architecture)
- [Database Design](Database-Design)
- [External Integrations](External-Integrations)
- [Installation and Running](Installation-and-Running)