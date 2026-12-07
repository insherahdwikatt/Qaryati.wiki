# API Documentation

## Public Documentation

The API reference is publicly available through Apidog:

https://ydz42ovs0s.apidog.io/

It describes endpoints, request parameters, request bodies, response schemas, and documented status codes. Viewing the documentation does not require an invitation or sign-in.

Protected API operations still require authentication and the appropriate role.

## Deployed URLs

| Resource | URL |
|---|---|
| Website | https://qaryati-five.vercel.app/ |
| Backend Origin | https://qaryati-api-mh.azurewebsites.net |
| API Base URL | https://qaryati-api-mh.azurewebsites.net/api/v1 |
| Public API Documentation | https://ydz42ovs0s.apidog.io/ |

The Apidog environment uses the backend origin as its Base URL:

```text
https://qaryati-api-mh.azurewebsites.net
```

Endpoint paths already include `/api/v1`, so this prefix should not be added twice.

## API Style

Qaryati exposes an HTTP API with resource-oriented paths under `/api/v1`.

The API uses:

- GET for reading resources.
- POST for creation and selected workflow actions.
- PUT for supported updates and relationship operations.
- DELETE for supported deletion and unlinking operations.

Most application request and response bodies use JSON. Login accepts form-encoded credentials.

## Main Resource Areas

| Area | Purpose |
|---|---|
| Authentication | CSRF token retrieval, registration, login, logout, and current-user information. |
| Governorates | Browsing governorates and authorized creation. |
| Villages | Searching, viewing, suggesting, and managing village profiles. |
| Population | Source-backed records, review, corrections, conflicts, and summaries. |
| History | Historical contributions and review operations. |
| Heritage | Heritage contributions and review operations. |
| Economic activities | Economic contributions and review operations. |
| Facilities | Facility contributions and review operations. |
| Alternative names | Managing alternative village names. |
| Documented neighbors | Listing, linking, and unlinking village relationships. |
| Sources and references | Managing sources and their village associations. |
| Geocoding | Coordinate lookup and authorized application of results. |
| Audit | Authorized access to change records. |

Exact methods, paths, required fields, and access requirements are provided in Apidog.

## Exploration Endpoints

| Feature | Method and Path |
|---|---|
| Similar village recommendations | `GET /api/v1/villages/{villageId}/recommendations` |
| Village comparison | `GET /api/v1/villages/compare` |
| Village timeline | `GET /api/v1/villages/{villageId}/timeline` |
| Geographic neighbor suggestions | `GET /api/v1/villages/{villageId}/neighbors/suggestions` |
| Village data completeness | `GET /api/v1/villages/{villageId}/data-quality` |
| Administrative data-quality report | `GET /api/v1/admin/data-quality/report` |

The administrative data-quality report requires the ADMINISTRATOR role.

Recommendations are explainable similarity results, not probabilities. Completeness indicators describe the availability of information rather than proving its accuracy.

Geographic neighbor suggestions are read-only results and do not automatically create documented village relationships.

## Example Public Request

The following request retrieves a page of villages:

```bash
curl --request GET \
  'https://qaryati-api-mh.azurewebsites.net/api/v1/villages?page=0&size=10'
```

The returned records depend on the data currently available in the deployed database.

For paginated endpoints, consult the documented parameters and response schema. Supported filtering and sorting options vary by endpoint.

## Authentication: Session and CSRF

Authentication uses a server-side HTTP session and a session cookie.

State-changing requests require a CSRF token associated with the same session, including login, logout, and registration.

### Login Sequence

1. Call `GET /api/v1/auth/csrf`.
2. Preserve the session cookie returned by the server.
3. Read the CSRF token and header name from the response.
4. Send `POST /api/v1/auth/login` using `application/x-www-form-urlencoded`.
5. Include `username`, `password`, the session cookie, and the CSRF header.
6. Preserve the updated session cookie returned after successful login.
7. Call `GET /api/v1/auth/csrf` again because login rotates the token.
8. Use the current cookie and token for subsequent protected writes.

A successful login does not grant unrestricted access. Endpoint authorization and business rules still apply.

### Logout

Send:

```text
POST /api/v1/auth/logout
```

Include the session cookie and current CSRF token. A successful logout invalidates the session.

## Authorization and Public Visibility

Public read endpoints can be accessed without signing in where permitted by the security configuration.

Protected operations use the following roles:

- CONTRIBUTOR
- VERIFIER
- ADMINISTRATOR

Additional checks can apply to ownership, review state, expected version, and separation between creator and reviewer.

Public contribution responses expose approved workflow-managed content according to the endpoint's visibility rules. Importing content does not automatically approve it.

## Errors and Status Codes

Errors use structured Problem Detail responses.

Depending on the operation, responses can include:

| Status | Meaning |
|---|---|
| `200` | Successful read or operation returning a body. |
| `201` | Resource created. |
| `204` | Successful operation without a response body. |
| `400` | Invalid input or request parameters. |
| `401` | Authentication is missing or credentials are invalid. |
| `403` | Access denied or CSRF validation failed. |
| `404` | Requested resource was not found. |
| `409` | A conflict, such as an incompatible state or concurrent update. |
| `415` | Unsupported request content type. |
| `429` | Request rate limit exceeded. |
| `500` | Unexpected server error. |

Not every endpoint returns every status listed above. The endpoint reference defines its documented responses.

Problem responses can include a request ID that helps correlate a failure with backend logs. Internal stack traces and sensitive implementation details are not intended for client responses.

## OpenAPI and Swagger UI

The backend uses springdoc-openapi to generate its API specification.

When enabled, the standard documentation paths are:

```text
/v3/api-docs
/swagger-ui.html
```

The production configuration disables these endpoints by default unless `QARYATI_API_DOCS_ENABLED` explicitly enables them.

Apidog hosts a published copy of the imported specification. It should be updated when endpoint contracts change.

## Trying Requests in Apidog

1. Open the public documentation.
2. Select a public GET endpoint.
3. Check that the request URL uses `https://qaryati-api-mh.azurewebsites.net`.
4. Supply any required path or query parameters.
5. Use **Try it** to send the request.

Displayed response examples illustrate the schema and are not necessarily live database results.

Browser-based execution depends on network access and the backend's CORS and cookie policies. A successful public GET does not establish that authenticated write operations have also been tested.

For authenticated testing, preserve cookies and follow the complete CSRF flow. Do not publish real passwords, session cookies, or CSRF tokens in examples.

## Keeping Documentation Current

- Update the imported OpenAPI specification when methods, paths, parameters, or schemas change.
- Match existing endpoints by method and path to avoid duplicates.
- Keep the published environment pointed at the deployed backend.
- Recheck the public documentation after saving changes.

Adding village records does not require changing the API documentation unless the API contract also changes.

## Related Pages

- [Security and Authorization](Security-and-Authorization)
- [Architecture](Architecture)
- [Installation and Running](Installation-and-Running)