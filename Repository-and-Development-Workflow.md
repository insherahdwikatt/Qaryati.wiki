# Repository and Development Workflow

## Repository

The Qaryati repository is available at:

https://github.com/insherahdwikatt/Qaryati

It contains the backend, frontend, database migrations, tests, import tools, performance scripts, and project documentation.

The GitHub Wiki provides a structured explanation of the system:

https://github.com/insherahdwikatt/Qaryati/wiki

## Repository Structure

| Path | Contents |
|---|---|
| `src/main/java/com/qaryati/` | Backend application code, organized primarily by feature. |
| `src/main/resources/` | Application configuration and bundled resources. |
| `src/main/resources/db/migration/` | Versioned Flyway migrations. |
| `src/test/` | Backend automated tests and test resources. |
| `frontend/` | React application, frontend tests, assets, and build configuration. |
| `docs/` | Technical documentation, dataset references, and development notes. |
| `docs/adr/` | Architecture Decision Records. |
| `scripts/` | Data export, import, and verification scripts. |
| `perf/` | k6 workloads and execution instructions. |
| `.mvn/`, `mvnw`, `mvnw.cmd` | Maven Wrapper configuration and launchers. |
| `pom.xml` | Backend dependencies and Maven build configuration. |
| `Dockerfile` | Backend container build. |
| `compose.yaml` | Local backend and PostgreSQL orchestration. |
| `frontend/vercel.json` | Forwarding of frontend `/api` requests to Render. |

## Team Collaboration

The project was developed collaboratively by:

- Insherah Dwikat.
- Raya Barakat.
- Meera Istetieh.
- Masoud Hammouz.

Work included requirements analysis, architecture, backend modules, security, data preparation, frontend development, testing, performance investigation, deployment, and documentation.

Git history records implementation changes and integration activity. It does not capture every discussion, shared investigation, or review contribution.

The Progress Report provides the development milestones and contribution narrative.

## Branches and Integration

The repository uses `main` as the integrated project branch.

Team and task branches support development before integration. Commits and pull requests provide traceability for changes and their review.

Branch names identify development work; they are not application roles or independent runtime services.

## Updating a Local Checkout

Before updating, inspect the current branch and working tree:

```powershell
git branch --show-current
git status --short
git fetch origin
```

If the working tree is clean, a developer can bring the latest integrated changes into their current working branch:

```powershell
git merge origin/main
```

Review any conflicts before continuing.

Local modifications should be committed or deliberately preserved before integration. Discarding changes should be an explicit decision.

## Change Verification

Verification depends on the affected area.

| Change Area | Relevant Checks |
|---|---|
| Backend behavior | Unit and integration tests for the affected feature. |
| Security | Authentication, role, ownership, CSRF, and denied-operation checks. |
| Database schema | Flyway migration and constraint tests. |
| Frontend | Lint, production build, relevant tests, and visual checks. |
| Data import | Source matching, repeatability, and preservation of existing records. |
| Query optimization | Result equivalence, query plans, and comparable performance measurements. |
| Deployment | Public URL, API connectivity, configuration, and required account workflows. |
| Documentation | Agreement with the implemented code and published links. |

A successful build is not a substitute for running the relevant tests.

## Database Changes and Content Changes

Schema changes are recorded as Flyway migrations.

Curated dataset files and source documentation are stored separately from the live database.

Pushing code to GitHub does not transfer local records, accounts, or review decisions to the deployed database. Content import and account setup are separate operational steps.

Existing migrations should remain traceable. New schema changes should be introduced through appropriate new migrations.

## Deployment Configuration

The frontend is hosted on Vercel:

https://qaryati-five.vercel.app/

The backend is hosted on Render:

https://qaryati-xkls.onrender.com

The frontend supports `VITE_API_URL`, and the Vercel rewrite forwards `/api` requests to Render.

The repository provides the backend Docker build and production configuration options. Actual service settings and credentials are configured in the hosting environment.

## Documentation Maintenance

The repository and Wiki describe different aspects of the same implementation:

- The README introduces the project and its setup.
- The Wiki organizes the system explanation.
- Architecture Decision Records explain significant design choices.
- Dataset documentation records research sources and import behavior.
- The performance report records a specific measurement study.
- Apidog publishes the API contract.

Some repository documents describe earlier development milestones. Their dates and scope should be considered when reading historical test totals or policy notes.

When behavior changes, update the relevant documentation rather than carrying forward outdated claims.

## Public API Documentation

The published API reference is available at:

https://ydz42ovs0s.apidog.io/

Its environment points to the deployed backend.

Update the imported specification when API contracts change. Adding village records does not require a documentation update unless the contract also changes.

## Credentials and Generated Files

Passwords, session cookies, tokens, and private deployment values must not be committed or included in public documentation.

Generated dependency folders, build outputs, and local test reports are not substitutes for source files or reproducible instructions.

Raw performance evidence should be retained with enough context to identify the tested version, workload, and environment.

## Submission Links

| Resource | Link |
|---|---|
| GitHub Repository | https://github.com/insherahdwikatt/Qaryati |
| Project Wiki | https://github.com/insherahdwikatt/Qaryati/wiki |
| Live Website | https://qaryati-five.vercel.app/ |
| Public API Documentation | https://ydz42ovs0s.apidog.io/ |

Before submission, confirm that the repository, Wiki, and required report links are accessible to the evaluator without invitations.

## Related Pages

- [Technology Stack](Technology-Stack)
- [Architecture](Architecture)
- [Installation and Running](Installation-and-Running)
- [Testing and Performance](Testing-and-Performance)