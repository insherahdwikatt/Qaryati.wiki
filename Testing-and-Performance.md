# Testing and Performance

## Testing Approach

Qaryati includes automated tests for business calculations, database behavior, HTTP endpoints, security, contribution workflows, and selected frontend logic.

Different checks provide different evidence. A successful frontend build or Docker image build does not establish that the complete automated test suite passed.

## Backend Test Coverage

| Area | Examples of Covered Behavior |
|---|---|
| Authentication and registration | Login, logout, CSRF, password validation, hashing, and registration permissions. |
| Authorization | Endpoint access, method security, role checks, and denied routes. |
| Contribution workflows | Ownership, pending-state updates, review, self-review prevention, and population corrections. |
| Database integrity | Constraints, migrations, source references, and relationship conflicts. |
| Village management | Creation, replacement, deletion restrictions, search, names, and neighbors. |
| Auditing | Attribution and recording of supported business changes. |
| HTTP protection | CORS, rate limiting, validation, and structured errors. |
| Geocoding | Provider responses, timeouts, retry behavior, caching, and request pacing. |
| Exploration features | Recommendations, comparison, timelines, completeness indicators, and geographic suggestions. |
| Query efficiency | Selected query-count and scale checks for analytical reads. |
| Data import | Import validation, repeatability, and transaction behavior for the starter importer. |
| Configuration | Profiles, caching, logging, and OpenAPI documentation. |

Database integration tests use disposable PostgreSQL instances through Testcontainers. Docker must be available for these tests.

Tests should be run against their isolated test infrastructure rather than the deployed application database.

## Running Backend Tests

From the repository root on Windows:

```powershell
.\mvnw.cmd test
```

Java 21 and Docker are required for the complete suite.

Maven writes test reports under:

```text
target/surefire-reports/
```

When reporting a test result, record the command, tested commit, environment, and actual summary. Earlier milestone totals should not be presented as the final total for a newer code revision.

## Frontend Checks

From the `frontend` directory:

```powershell
npm ci
npm run lint
npm run build
```

These commands check dependency installation, lint rules, and production bundling.

The repository also contains Node.js tests for selected frontend logic. For example:

```powershell
node --test src/villageCard.test.mjs
```

Village card presentation additionally requires browser or PDF inspection to assess Arabic rendering, print layout, and clipping.

## Data Import Verification

Import verification checks include matching records to their villages and sources and avoiding duplicate content when the same dataset is imported again.

The repository includes:

```text
scripts/village-data.ps1
scripts/test-village-data.ps1
```

The PowerShell importer performs multiple API requests. It should not be described as one database transaction covering the entire dataset.

The Java starter importer has separate transaction and atomicity tests.

Imported workflow-managed content remains subject to review; successful import does not mean automatic approval.

## Load Testing with k6

The repository provides the following workload scripts:

| Script | Workload |
|---|---|
| `perf/read-heavy.js` | Village search, suggestions, collection pages, and details. |
| `perf/write-oriented.js` | Authenticated creation of pending population and history contributions. |
| `perf/analytics-read.js` | Recommendations, comparison, timelines, and geographic neighbor suggestions. |

Execution instructions are available in:

```text
perf/README.md
```

Write workloads create records and audit events. Use a disposable environment for load testing.

The existence of a workload script does not by itself establish that a measured run was completed.

## Recorded Performance Study

`docs/performance.md` documents a local before-and-after study performed on 26 November 2026.

The study used Docker Compose, PostgreSQL, synthetic data, and k6 on the same Windows machine.

The read workload used 20 virtual users. The write workload used five virtual users. Both included think time.

These are local workload measurements, not measurements of the Vercel and Render deployment.

## Identified Bottleneck

The village-name suggestion query performed repeated work for every village, including a per-village LATERAL subquery.

The recorded query plan showed that this structure scanned all candidate villages and repeatedly checked their alternative names.

Adding indexes alone did not remove that query structure.

## Implemented Improvement

The suggestion query was rewritten to select matching names first and then select the best match for each village.

The V8 migration also added `pg_trgm` GIN indexes for Arabic, English, and alternative village names.

The change preserved the intended response structure and ranking behavior.

## Documented Results

The back-to-back comparison under the same recorded conditions reported:

| Metric | Old Query | Revised Query |
|---|---:|---:|
| Suggestion average latency | 16.59 ms | 4.55 ms |
| Suggestion p95 latency | 32.25 ms | 8.42 ms |
| Read throughput | 99.2 requests/s | 100.3 requests/s |
| Read request error rate | 0% | 0% |

The report also records write throughput of approximately 9.74 requests/s with no request failures in that comparison.

### Interpretation

The measured improvement came from reducing repeated query work.

At the tested dataset size, PostgreSQL still selected sequential scans rather than the new GIN indexes. Therefore, the observed gain should not be attributed solely to index usage.

Throughput was constrained by the workload and its think time. It does not represent the maximum capacity of the server.

## Evidence and Measurement Limits

The performance report records the environment, commands, commit references, query plans, and summarized results.

It also notes that the raw CSV and summary exports were unavailable during documentation review. The reported measurements were not independently reproduced during that review.

The local study does not establish performance for every current endpoint or for the deployed hosting environment.

No complete-suite pass claim is inferred from the Dockerfile: its Maven packaging command uses `-DskipTests`.

## Deployment Verification

Deployment checks are separate from automated regression tests.

Read-only checks confirmed that the village collection endpoint returned HTTP 200:

- Directly through the Render backend.
- Through the Vercel `/api` forwarding configuration.

The public Apidog documentation was also checked for the new exploration sections and the deployed backend URL.

These checks do not establish that every authenticated operation, review action, or external integration has been tested in the deployed environment.

## Related Pages

- [API Documentation](API-Documentation)
- [Architecture](Architecture)
- [Security and Authorization](Security-and-Authorization)
- [Installation and Running](Installation-and-Running)