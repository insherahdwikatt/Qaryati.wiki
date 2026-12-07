# Security and Authorization

## Security Model

Qaryati uses Spring Security for session authentication, CSRF protection, and explicit endpoint authorization.

Security rules are enforced by the backend. Hiding a button in the frontend is not an authorization control.

The system combines:

- HTTP method and path rules.
- Method-level authorization on secured services.
- Ownership and contribution-state checks.
- Database constraints.
- Audit recording for supported changes.

## Authentication

Accounts and roles are stored in PostgreSQL. Passwords are hashed using BCrypt with a strength of 12.

After successful login, Spring Security maintains authentication through a server-side HTTP session and a `JSESSIONID` cookie.

The application does not use JWT authentication. The current schema does not provide database-backed HTTP session storage.

### Login Flow

1. Request `GET /api/v1/auth/csrf`.
2. Preserve the session cookie and returned CSRF token.
3. Submit `POST /api/v1/auth/login` as `application/x-www-form-urlencoded`.
4. Include the username, password, session cookie, and CSRF header.
5. Preserve the updated session cookie after login.
6. Request a new CSRF token before performing authenticated writes.

Login rotates the session identifier and CSRF token.

### Current User and Logout

- `GET /api/v1/auth/me` returns the authenticated user's profile.
- `POST /api/v1/auth/logout` requires a valid CSRF token and invalidates the session.

Invalid credentials produce a structured `401 Unauthorized` response.

## Public Registration

Public registration is available through:

```text
POST /api/v1/auth/register
```

Registration requires a valid CSRF token.

New accounts receive the CONTRIBUTOR role only. Clients cannot choose administrative or verifier privileges through registration.

Passwords are validated and hashed, duplicate usernames are rejected, and registration does not automatically log the user in.

## Roles and Permissions

| Operation | Access Rule |
|---|---|
| Browse public village information | Public, subject to content visibility rules. |
| Create governorates and create, update, or delete village profiles | ADMINISTRATOR. |
| Manage alternative names and documented neighbor relationships | ADMINISTRATOR writes; public reads. |
| Create population claims and submit corrections | CONTRIBUTOR or ADMINISTRATOR, with ownership and state checks. |
| Update population claims | CONTRIBUTOR or ADMINISTRATOR, limited to their own pending records. |
| Review population claims | VERIFIER or ADMINISTRATOR, excluding self-review. |
| Create and update history, heritage, economic activity, and facility contributions | Authenticated persisted users, limited by ownership and pending-state rules. |
| Review those four content types | ADMINISTRATOR, excluding self-review. |
| Manage sources and village-source associations | ADMINISTRATOR. |
| Read audit records | ADMINISTRATOR. |
| Look up and apply geocoding results | ADMINISTRATOR. |
| Read minimal source references for contributions | CONTRIBUTOR, VERIFIER, or ADMINISTRATOR. |
| Read recommendations, comparisons, timelines, nearby suggestions, and village completeness indicators | Public. |
| Read the administrative data-quality report | ADMINISTRATOR. |

VERIFIER is a reviewer for population records; that role alone does not grant review authority over the other content modules.

ADMINISTRATOR does not bypass ownership, state, or self-review restrictions.

## Deny-by-Default Authorization

The HTTP security configuration explicitly lists permitted methods and paths, then denies unmatched requests.

A new endpoint requires an explicit access policy. An administrator does not automatically gain access to an unlisted route.

Method-level security provides additional protection for annotated application services. Business rules enforce ownership and valid workflow transitions.

## Contribution Visibility and Review

Workflow-managed contributions use:

- `PENDING`
- `APPROVED`
- `REJECTED`

Public views expose approved workflow-managed contributions according to each endpoint's visibility rules.

For population records:

- Public users see approved records.
- Contributors can also see their own records.
- Verifiers and administrators have reviewer visibility.

For history, heritage, economic activities, and facilities:

- Public users see approved records.
- Authenticated users can also see their own contributions.
- Administrators have review visibility.

A creator cannot approve or reject their own contribution, including when the creator is an administrator.

Rejections require a reason. Version checks help prevent one user's update from silently overwriting another change.

## CSRF Protection

CSRF protection remains enabled for state-changing requests, including registration, login, and logout.

The token must belong to the same session as the request cookie.

A request with a missing or invalid token can return `403 Forbidden` before authorization is evaluated. Therefore, a failed write without a valid CSRF token does not by itself demonstrate a role-permission failure.

## Session Cookies and HTTPS

Session cookies are configured as HttpOnly.

The shared configuration defaults to:

- A 30-minute session timeout.
- `SameSite=Lax`.
- A configurable Secure flag.

The production profile enables secure cookies by default and supports forwarded headers from a TLS-terminating proxy.

Actual deployment behavior depends on the selected profile and environment settings.

Role authorities are captured at login. Database role changes are not automatically refreshed on every request; users must log out and log in again to obtain updated authorities.

## CORS and Deployed Requests

Credentialed CORS uses an explicit list of allowed origins. Wildcard origins are not accepted by the CORS configuration.

The Vercel configuration forwards `/api` requests to the Render backend. When the frontend uses a relative API base, those requests use the frontend origin from the browser's perspective.

Direct browser requests from another origin, including API documentation tools, remain subject to CORS and browser cookie policies.

Publishing API documentation does not make protected endpoints public.

## Rate Limiting

The backend applies configurable, in-memory request limits.

Default limits include:

- Login and registration: a shared limit of 10 requests per minute per IP address.
- Authenticated state-changing requests: 60 requests per minute per user.

Rate-limited requests receive `429 Too Many Requests`.

The limiter is process-local. It is not a shared distributed limit across multiple backend instances.

## Validation and Error Responses

Request validation, service rules, and database constraints work together to reject invalid operations.

Errors use structured Problem Detail responses. Authentication and authorization failures return API responses rather than redirecting clients to an HTML login page.

Client-facing errors avoid exposing internal stack traces. Request identifiers support correlation with backend logs.

## Audit and Data Protection

Supported business changes record the authenticated actor and affected entity.

The audit writer participates in the relevant transaction. Audit creation, editing, and deletion are not exposed as public API operations.

Foreign keys protect referenced records. Deleting a village or source does not automatically cascade through its evidence records.

## Credentials and Provisioning

Database credentials and account-provisioning values are supplied through environment configuration.

Account provisioning is an explicit, opt-in startup operation and is disabled by default. It is not a public HTTP endpoint and does not modify existing accounts.

A local account is not automatically available in a deployed database. Deployment and data migration must account for the required users and roles separately.

Real passwords, session cookies, and CSRF tokens must not be published in GitHub, the Wiki, or Apidog examples.

## Operational Boundaries

The current implementation does not provide:

- Public administrative user or role management endpoints.
- Immediate refresh of session authorities after database role changes.
- Shared session persistence across backend instances.
- A distributed rate-limit store.

These boundaries should be considered when changing the deployment topology.

## Related Pages

- [API Documentation](API-Documentation)
- [Database Design](Database-Design)
- [Architecture](Architecture)
- [Installation and Running](Installation-and-Running)