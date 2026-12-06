# Testing and Performance

## Testing Strategy

Qaryati uses unit, repository, integration, HTTP API, and performance tests.

The tests cover business rules, data integrity, security, review workflows,
external integration behavior, and read-only analytics.

| Test Level | Purpose |
|---|---|
| Unit tests | Verify calculators, similarity strategies, normalization, and other isolated logic. |
| Repository tests | Check persistence, constraints, filtering, and native queries. |
| Integration tests | Verify interactions between services and a real PostgreSQL database. |
| HTTP API tests | Check request validation, responses, authentication, permissions, and visibility. |
| Frontend utility tests | Verify data preparation and presentation rules. |
| Load tests | Measure HTTP behavior under read-heavy and write-oriented workloads. |

## Isolated Database Testing

Backend integration tests use Testcontainers to create disposable
PostgreSQL databases.

They do not rely on the normal development database or its local accounts.
Java 21 and a running Docker engine are required for these tests.

The test profile disables real external geocoding by default.
Provider tests use controlled responses rather than depending on live services.

## Main Test Coverage

### Village and Source Management

- Village creation, replacement, and protected deletion.
- Alternative names and directed neighbor relationships.
- Search, pagination, and ranked name suggestions.
- Source associations and provenance.
- Foreign-key and uniqueness conflicts.
- Exclusion of the synthetic demonstration village from public discovery.

### Authentication and Security

- Registration and login.
- BCrypt password hashing.
- Prevention of role assignment through registration.
- CSRF validation.
- Endpoint and method-level authorization.
- Ownership and self-review restrictions.
- Rate limiting and consistent error responses.
- Request correlation and safe logging.

### Evidence Workflows

- Pending submissions and public visibility.
- Independent approval and rejection.
- Required rejection reasons.
- Expected-version conflicts.
- Population correction lineage.
- Preservation of competing population claims.
- Audit consistency and transactional rollback.

### Analytics

- Six-dimension evidence coverage.
- Recommendation scoring and missing-data handling.
- Comparison validation and fixed query counts.
- Competing population values and comparison contexts.
- Guarded density and growth calculations.
- Timeline date precision.
- Coordinate-based neighbor suggestions.

### Import Workflows

- Dataset validation and resource matching.
- Repeat-run behavior.
- Preservation of existing information.
- Pending status for newly imported reviewable evidence.
- Controlled handling of failures and request limits.

The Java starter importer and the PowerShell importer have different
transaction boundaries. The PowerShell importer performs multiple API calls
and is not transactional across the entire import.

## Running Backend Tests

From the repository root on Windows:

```powershell
.\mvnw.cmd test
```

Run a specific test class:

```powershell
.\mvnw.cmd "-Dtest=PopulationWorkflowTest" test
```

Compile application code:

```powershell
.\mvnw.cmd compile
```

Integration tests require Docker to be running.

## Frontend Checks

From the `frontend` directory:

```powershell
npm run lint
npm run build
node --test src/villageCard.test.mjs
node --test src/analyticsLabels.test.mjs
node --test src/map/mapData.test.mjs
```

Lint checks and production compilation complement tests but do not replace
manual verification of complete user workflows.

Village-card documentation also records visual checks of Arabic PDF output,
long content, and incomplete data.

## Available Verification Evidence

The supplied project archive contains 45 Surefire XML report files,
recording:

| Metric | Recorded Result |
|---|---|
| Tests | 386 |
| Failures | 0 |
| Errors | 0 |
| Skipped | 0 |

These are saved results from a previous execution, not a newly executed
verification of the entire final source tree.

The source includes additional analytics tests whose presence alone does
not prove that they were included in those saved reports.

A final full-suite run is required before describing a test count as
verification of the submitted revision.

Historical counts in repository documents refer to earlier milestones
and should not be combined into one total.

## Load-Testing Scenarios

k6 scripts are stored in `perf/`.

| Scenario | Script | Workload |
|---|---|---|
| Read-heavy | `read-heavy.js` | Village search, suggestions, collection pages, and details. |
| Write-oriented | `write-oriented.js` | Authenticated population and history submissions. |
| Analytics reads | `analytics-read.js` | Additional read-only analytics requests. |

The recorded baseline and optimization comparison below concern the
read-heavy and write-oriented runs documented on 26 November 2026.

The existence of the analytics script does not imply that it has the
same before-and-after evidence.

## Recorded Performance Environment

The performance report documents:

- An Intel Core i7-11370H Windows laptop.
- Java 21, Spring Boot, and PostgreSQL 17.
- Application and database containers managed by Docker Compose.
- A synthetic dataset of 2,000 villages.
- k6 running on the same machine as the application.
- Relaxed request limits for load testing.

Synthetic fixtures are separate from curated village facts.

## Recorded Read and Write Results

| Metric | Baseline | After Optimization |
|---|---|---|
| Read throughput | 100.3 requests/second | 100.3 requests/second |
| Read error rate | 0% | 0% |
| Suggestion average latency | 11.26 ms | 4.55 ms |
| Suggestion p95 latency | 19.26 ms | 8.42 ms |
| Write throughput | 9.89 requests/second | 9.74 requests/second |
| Write error rate | 0% | 0% |

The read workload used 20 virtual users with ramp-up, a two-minute steady
period, and ramp-down.

The write workload used five virtual users for two minutes.
Both workloads included think time.

These throughput figures are observed workload results, not estimates
of maximum server capacity.

## Bottleneck Analysis

The village-name suggestion query was the slowest read endpoint in
the recorded baseline.

The original query scanned all 2,000 villages and executed repeated
per-village work through a lateral subquery.

The recorded query plan showed:

- 2,000 lateral loops.
- Approximately 4,727 shared-buffer hits.
- Approximately 7.37 ms query execution time.

Leading-wildcard name matching also limited the usefulness of ordinary
B-tree indexes.

## Implemented Optimization

The suggestion query was rewritten to:

1. Find matching primary and alternative names first.
2. Combine those matches.
3. Select the best match per village using PostgreSQL `DISTINCT ON`.
4. Preserve ranking and the bounded response size.

Migration V8 also added `pg_trgm` GIN indexes.

On the measured 2,000-village fixture, PostgreSQL still selected sequential
scans. Therefore, the observed gain primarily came from the query rewrite,
not demonstrated use of the new GIN indexes.

The recorded rewritten query reduced:

- Execution time from approximately 7.37 ms to 4.67 ms.
- Shared-buffer hits from approximately 4,727 to 168.
- Repeated per-village processing to one pass per name column.

## Same-Conditions Comparison

The original morning baseline and later runs showed host-performance drift.
The report therefore includes a back-to-back check using the old and new
queries against the same database.

| Suggestion Metric | Old Query | New Query |
|---|---|---|
| Average latency | 16.59 ms | 4.55 ms |
| p95 latency | 32.25 ms | 8.42 ms |

This comparison better isolates the query change from changes in
the shared laptop's operating conditions.

## Evidence Limitations

The repository contains the k6 scripts and written performance analysis.
Raw CSV samples and summary JSON exports were not included in the supplied archive.

Consequently, the recorded measurements can be described as historical
reported results, but they were not independently reproduced during
the documentation review.

Other limitations include:

- k6 and both containers shared one laptop.
- Think time constrained the observed throughput.
- Results do not establish production capacity.
- The measured fixture did not demonstrate GIN index selection.
- Historical load results do not automatically cover newly added endpoints.

Final verification should record the tested commit, environment, commands,
and results, while retaining raw performance evidence.

## Related Repository Documentation

- [Performance Report](https://github.com/insherahdwikatt/Qaryati/blob/main/docs/performance.md)
- [k6 Run Guide](https://github.com/insherahdwikatt/Qaryati/blob/main/perf/README.md)