# API Documentation

## Overview

Qaryati exposes versioned REST endpoints under `/api/v1`.

The API supports village discovery, source-backed evidence, contribution
and review workflows, geographic services, and read-only analytics.

Most request and response bodies use JSON. Login uses URL-encoded form data.
Errors use the ProblemDetail format.

Paths below are relative to `/api/v1`, unless stated otherwise.
Resource IDs in examples are illustrative and must be replaced with existing IDs.

## Authentication

| Method | Path | Purpose | Access |
|---|---|---|---|
| GET | `/auth/csrf` | Obtain a CSRF token and establish or reuse a session. | Public |
| POST | `/auth/register` | Register a contributor account. | Public, with CSRF |
| POST | `/auth/login` | Authenticate using username and password. | Public, with CSRF |
| GET | `/auth/me` | Read the current username and roles. | Authenticated |
| POST | `/auth/logout` | End the current session. | With valid CSRF |

Authentication uses a server-side session and a `JSESSIONID` cookie.
The API does not use JWT bearer tokens.

### Session and CSRF Flow

1. Call `GET /auth/csrf`.
2. Retain the session cookie and the returned token.
3. Submit login as `application/x-www-form-urlencoded` with `username`
   and `password`, including the CSRF token.
4. Retain the updated session cookie after login.
5. Request a fresh CSRF token after successful authentication.
6. Include the session cookie and current CSRF header in subsequent writes.

The CSRF response supplies `headerName`, `parameterName`, and `token`.
The configured header name is `X-CSRF-TOKEN`.

Registration accepts:

```json
{
  "username": "example_contributor",
  "password": "replace-with-a-valid-private-password"
}
```

Public registration grants the `CONTRIBUTOR` role.
Clients cannot assign themselves administrative privileges.

## Governorates and Villages

| Method | Path | Purpose | Access |
|---|---|---|---|
| GET | `/governorates` | List governorates. | Public |
| POST | `/governorates` | Create a governorate. | Administrator |
| GET | `/villages` | List villages with pagination and sorting. | Public |
| GET | `/villages/search` | Search names and filter by governorate. | Public |
| GET | `/villages/suggest` | Retrieve ranked name suggestions. | Public |
| GET | `/villages/{id}` | Read a village profile. | Public |
| POST | `/villages` | Create a village. | Administrator |
| PUT | `/villages/{id}` | Replace editable village details. | Administrator |
| DELETE | `/villages/{id}` | Delete a village when dependencies permit. | Administrator |

Search includes primary and alternative names.

### Search Parameters

| Parameter | Purpose |
|---|---|
| `q` | Literal name search text. |
| `governorateId` | Filter by governorate. |
| `page` | Zero-based page number. |
| `size` | Page size, from 1 to 100. |
| `sort` | `id`, `nameAr`, or `nameEn`. |
| `direction` | `asc` or `desc`. |

Search defaults are page `0`, size `20`, sort `id`, and direction `asc`.

Example:

```http
GET /api/v1/villages/search?q=بتير&page=0&size=10&sort=nameAr&direction=asc
```

Paginated village responses contain `content` and pagination metadata.
Other resource collections may have their own documented response structures.

## Alternative Names

Base path: `/villages/{villageId}/names`

| Method | Relative Path | Purpose | Access |
|---|---|---|---|
| GET | Base path | List alternative names. | Public |
| POST | Base path | Add an alternative name. | Administrator |
| PUT | `/{id}` | Replace an alternative name. | Administrator |
| DELETE | `/{id}` | Delete an alternative name. | Administrator |

## Documented Neighbor Relationships

Base path: `/villages/{villageId}/neighbors`

| Method | Relative Path | Purpose | Access |
|---|---|---|---|
| GET | Base path | List documented neighbors. | Public |
| PUT | `/{neighborVillageId}` | Create or update a directed relationship. | Administrator |
| DELETE | `/{neighborVillageId}` | Remove a directed relationship. | Administrator |

Self-links are rejected. Relationships are directed and are not automatically
mirrored in the opposite direction.

## Sources and Provenance

| Method | Path | Purpose | Access |
|---|---|---|---|
| GET | `/sources` | Search full source records. | Administrator |
| GET | `/sources/{id}` | Read a full source record. | Administrator |
| POST | `/sources` | Create a source. | Administrator |
| PUT | `/sources/{id}` | Replace a source. | Administrator |
| DELETE | `/sources/{id}` | Delete an unreferenced source. | Administrator |
| GET | `/source-references` | Search limited source references for contributions. | Contributor, Verifier, or Administrator |
| GET | `/villages/{villageId}/sources` | List village-level source associations. | Administrator |
| PUT | `/villages/{villageId}/sources/{sourceId}` | Create or update a citation link. | Administrator |
| DELETE | `/villages/{villageId}/sources/{sourceId}` | Remove a citation link. | Administrator |

Public evidence responses include limited supporting source metadata.
Public readers do not need access to the source-management endpoints.

## Population Records

Base path: `/villages/{villageId}/population-records`

| Method | Relative Path | Purpose | Access |
|---|---|---|---|
| GET | Base path | List visible population claims. | Public, with visibility rules |
| GET | `/{recordId}` | Read a visible claim. | Public, with visibility rules |
| GET | `/{recordId}/conflicts` | Find potential disagreements under explicit comparison rules. | Public, with visibility rules |
| POST | Base path | Submit a pending claim. | Contributor or Administrator |
| PUT | `/{recordId}` | Replace the author's pending claim. | Contributor or Administrator, subject to ownership |
| POST | `/{recordId}/review` | Approve or reject another author's pending claim. | Verifier or Administrator |
| POST | `/{recordId}/corrections` | Submit a correction to the author's reviewed claim. | Contributor or Administrator, subject to ownership |

Population claims preserve their source, year, comparison context,
review state, and correction lineage.

Different approved source claims are retained rather than silently averaged.

### Example Population Submission

The following is a synthetic payload illustrating the request format.
It is not a factual claim about an actual village.

```json
{
  "sourceId": 1,
  "populationValue": 1000,
  "referenceYear": 2017,
  "comparisonContext": "Usual resident population within the documented locality boundary",
  "citationDetails": "Table 1, page 10",
  "notes": "Illustrative request only."
}
```

The referenced source and village must exist.
The API sets ownership and initial review state.

## History, Heritage, Economy, and Facilities

| Module | Base Path | Update Data Property |
|---|---|---|
| History | `/villages/{villageId}/history-entries` | `entry` |
| Heritage | `/villages/{villageId}/heritage-items` | `item` |
| Economy | `/villages/{villageId}/economic-activities` | `activity` |
| Facilities | `/villages/{villageId}/facilities` | `facility` |

Each module provides:

| Method | Relative Path | Purpose | Access |
|---|---|---|---|
| GET | Base path | Search and paginate visible records. | Public, with visibility rules |
| GET | `/{id}` | Read a visible record. | Public, with visibility rules |
| POST | Base path | Submit pending evidence. | Authenticated persisted user |
| PUT | `/{id}` | Replace the author's pending submission. | Author only |
| POST | `/{id}/review` | Approve or reject pending evidence. | Administrator, excluding self-review |

These modules do not expose deletion endpoints.

Updates wrap the module-specific data and an `expectedVersion`.
Population updates instead use the data property `claim`.

### Review Request

```json
{
  "expectedVersion": 0,
  "decision": "APPROVE"
}
```

Rejection uses `decision: "REJECT"` and requires a nonblank `reason`.
The version must match the current record version.

## Public Analytics

| Method | Path | Purpose |
|---|---|---|
| GET | `/population-summaries/governorates` | Summarize approved population evidence while preserving competing ranges. |
| GET | `/villages/{id}/data-quality` | Report evidence coverage across six dimensions. |
| GET | `/villages/{id}/recommendations?limit=5` | Suggest similar villages with explainable scores. |
| GET | `/villages/compare?ids=1,2,3` | Compare two to four distinct villages. |
| GET | `/villages/{id}/timeline` | Combine explicitly dated approved history and effective population claims. |
| GET | `/villages/{id}/neighbors/suggestions?limit=5&maxDistanceKm=25` | Suggest nearby villages from available coordinates. |

Important interpretation rules:

- Coverage indicates evidence availability, not factual accuracy.
- Recommendation scores are deterministic similarity indices, not probabilities.
- Comparison preserves conflicting population evidence.
- Population density is indicative when boundary and date alignment cannot be verified.
- Geographic suggestions do not create documented neighbor relationships.
- Missing information is explicitly represented rather than invented.

## Administrator Analytics and Auditing

| Method | Path | Purpose |
|---|---|---|
| GET | `/admin/data-quality/report` | Identify coverage gaps across visible villages. |
| GET | `/audit-logs` | Search supported changes and review decisions. |

Both endpoints require the `ADMINISTRATOR` role.

## Geocoding

| Method | Path | Purpose | Access |
|---|---|---|---|
| GET | `/villages/{villageId}/geocode` | Request external coordinate suggestions. | Administrator |
| POST | `/villages/{villageId}/geocode/apply` | Apply a currently offered suggestion. | Administrator |

The apply request identifies a suggestion using `placeId`.

Suggestions do not automatically change stored data.
Applying coordinates records provider and place provenance in the audit history.

## Errors and Status Codes

Errors use `application/problem+json` and the RFC 9457 ProblemDetail structure.
Validation failures may include an `errors` array of field/message pairs.
Application error responses include a request correlation identifier.

| Status | Typical Meaning |
|---|---|
| 200 | Successful read or update. |
| 201 | Resource created. |
| 204 | Successful operation without a response body. |
| 400 | Invalid request or validation failure. |
| 401 | Authentication required or invalid login credentials. |
| 403 | Insufficient permission, invalid CSRF, or prohibited self-review. |
| 404 | Resource not found or not visible to the caller. |
| 409 | Version conflict, duplicate claim, invalid workflow transition, or blocked deletion. |
| 429 | Rate limit exceeded; inspect `Retry-After`. |
| 503 | External geocoding is disabled or unavailable. |

These are common application statuses, not an exhaustive list of HTTP responses.

## API Schemas and Interactive Documentation

When enabled, springdoc exposes:

- OpenAPI JSON: `/v3/api-docs`
- Swagger UI entry point: `/swagger-ui.html`

These paths are outside `/api/v1`.

Generated OpenAPI documentation provides request and response schemas.
Swagger availability depends on the active configuration and is disabled
by default in the production profile.

This wiki describes the implemented API. It does not imply that a public
deployment or a public Postman/Apidog documentation link has already been published.