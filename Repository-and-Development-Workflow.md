# Repository and Development Workflow

## Repository

[Qaryati on GitHub](https://github.com/insherahdwikatt/Qaryati)

The repository contains the backend, frontend, database migrations,
automated tests, curated datasets, import scripts, and technical documentation.

The `main` branch is the integration branch. Feature work is developed
on team branches and integrated through the repository's collaboration workflow.

## Repository Structure

| Path | Contents |
|---|---|
| `src/main/java/com/qaryati/` | Backend feature modules and shared infrastructure. |
| `src/main/resources/` | Application configuration, database migrations, and packaged backend resources. |
| `src/test/` | Backend automated tests and test configuration. |
| `frontend/` | React application, styles, map assets, and frontend utility tests. |
| `docs/` | Requirements, architecture, database design, workflows, datasets, and technical guides. |
| `docs/adr/` | Architecture Decision Records. |
| `scripts/` | PowerShell village-data import, export, and verification tools. |
| `perf/` | k6 workloads and performance-testing instructions. |
| `pom.xml` | Backend dependencies and Maven build configuration. |
| `mvnw` and `mvnw.cmd` | Maven Wrapper entry points. |
| `Dockerfile` | Backend container build. |
| `compose.yaml` | Backend and PostgreSQL development environment. |
| `compose.starter.yaml` | Explicit starter-import configuration. |
| `README.md` | Project overview and entry point to setup and documentation. |

## Development Approach

Qaryati was developed incrementally around the problem of organizing
scattered, incomplete, and sometimes conflicting village information.

The implemented work covers the following areas:

| Area | Implemented Response |
|---|---|
| Structured information | Relational village, geography, population, history, heritage, economy, and facility models. |
| Traceability | Sources, citation links, and actor-attributed audit records. |
| Controlled contributions | Authentication, ownership checks, pending submissions, and independent review. |
| Conflicting evidence | Multiple population claims, explicit comparison contexts, and correction lineage. |
| Reliable APIs | Versioned routes, validated DTOs, pagination, and consistent errors. |
| External service failures | Geocoding abstraction, timeouts, pacing, bounded retries, and caching. |
| Read performance | Measured suggestion-query optimization and bulk analytics queries. |
| User access | Arabic RTL browsing, map exploration, printable cards, and comparison tools. |

This table describes implemented problem-solving areas rather than
assigning undocumented dates or individual contributions.

## Feature Workflow

The documented team workflow is:

1. Update the intended base branch.
2. Create or use the relevant feature branch.
3. Implement a focused change.
4. Run checks appropriate to the affected functionality.
5. Review the diff and stage the intended files.
6. Commit and push the feature branch.
7. Open a pull request targeting the integration branch.
8. Review and resolve relevant feedback before merging.

Git history and pull requests provide evidence of the actual work performed.
This workflow description does not claim that every historical commit
followed an identical process.

## Change Verification

Applicable checks include:

- Backend compilation and automated tests.
- Frontend utility tests, lint, and production build.
- Database constraint and migration verification.
- Authorization and visibility checks.
- Import repeat-run verification.
- Manual checks of affected user workflows.
- Performance measurements when changing query behavior.

Test results must be associated with the revision and environment that
produced them. Historical results do not automatically verify later changes.

## Architecture Decision Records

The repository contains eight ADRs.

| ADR | Decision Area |
|---|---|
| ADR-001 | Technology stack. |
| ADR-002 | Modular monolith architecture. |
| ADR-003 | Session authentication. |
| ADR-004 | Transactional provenance and auditing. |
| ADR-005 | Population review and competing evidence. |
| ADR-006 | External geocoding. |
| ADR-007 | Explainable content-based recommendations. |
| ADR-008 | Multi-village comparison preserving competing evidence. |

ADRs explain the context, considered options, decisions, and consequences.
Earlier records retain their historical context and should be read
alongside the current implementation.

[Browse Architecture Decision Records](https://github.com/insherahdwikatt/Qaryati/tree/main/docs/adr)

## Database Change Policy

Flyway migrations are versioned with the application.

Applied migrations are preserved. New schema changes should be introduced
through a new migration rather than rewriting an applied migration.

Database constraints, service rules, and tests work together to protect
existing information.

## Dataset and Database Distinction

Versioned dataset files can be shared through Git.
A running PostgreSQL database is separate from the repository.

The following are not automatically transferred by pushing code:

- Local user accounts and credentials.
- Local review decisions and approvals.
- Database changes made only through the running application.
- Records that have not been exported into a versioned dataset.

A fresh environment therefore requires explicit configuration and
the appropriate documented data-import process.

## Documentation Organization

Documentation is divided between:

- **README:** Quick project overview and setup entry point.
- **Repository guides:** Detailed implementation and operating instructions.
- **ADRs:** Reasons behind architectural decisions.
- **Wiki:** Navigable explanation of the system.
- **Final report:** Instructor-required project narrative and evaluation evidence.
- **Progress report:** Development progress and substantiated team contributions.

Public Postman or Apidog documentation is a separate submission item.
The wiki's API overview does not replace that public documentation link.

## Contribution Traceability

Individual contributions should be described using commits, pull requests,
and relevant work records.

The final report and progress report should identify actual responsibilities
without assigning work solely from file ownership or the presence of a branch.

## Related Repository Guides

- [Requirements](https://github.com/insherahdwikatt/Qaryati/blob/main/docs/requirements.md)
- [Use Cases](https://github.com/insherahdwikatt/Qaryati/blob/main/docs/use-cases.md)
- [Architecture](https://github.com/insherahdwikatt/Qaryati/blob/main/docs/architecture.md)
- [Team Handoff](https://github.com/insherahdwikatt/Qaryati/blob/main/docs/team-handoff.md)