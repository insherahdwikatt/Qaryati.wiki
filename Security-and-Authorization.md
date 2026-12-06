# Security and Authorization

## Security Model

Qaryati combines authentication, role-based authorization, ownership checks,
review-state rules, and database constraints.

Access is checked at both the HTTP security layer and applicable service methods.
Routes without an explicit access policy are denied by default.

## Authentication

The application authenticates persisted user accounts using Spring Security.

- Passwords are hashed with BCrypt using cost 12.
- Successful login establishes a server-side session.
- The browser or API client retains the `JSESSIONID` cookie.
- Authentication does not use JWT bearer tokens.
- Public registration assigns the `CONTRIBUTOR` role.
- Administrative roles cannot be requested through public registration.

Session authorities represent the roles loaded at authentication time.
Role changes do not automatically refresh existing sessions.

## Roles

| Actor | Main Permissions |
|---|---|
| Anonymous visitor | Read public village information and approved evidence. |
| `CONTRIBUTOR` | Submit population claims, manage their own pending claims, and submit other reviewed content. |
| `VERIFIER` | Review another author's population claims and inspect population evidence according to reviewer visibility rules. |
| `ADMINISTRATOR` | Manage protected resources, review evidence, access audit records, and use administrative tools. |

For history, heritage, economy, and facilities, any authenticated persisted
user may submit evidence. Ownership and record state control editing.

An administrator does not bypass ownership or self-review restrictions.

## Permission Summary

| Operation | Access Rule |
|---|---|
| Browse villages and public analytics | Public. |
| Create governorates | Administrator. |
| Create, replace, or delete villages | Administrator. |
| Manage alternative names and documented neighbors | Administrator. |
| Manage full sources and village-source links | Administrator. |
| Submit population claims | Contributor or Administrator. |
| Edit a pending population claim | Eligible author only. |
| Review a population claim | Verifier or Administrator, excluding its author. |
| Submit history, heritage, economy, or facility evidence | Authenticated persisted user. |
| Edit pending reviewed content | Its author only. |
| Review history, heritage, economy, or facility evidence | Administrator, excluding its author. |
| Apply geocoding suggestions | Administrator. |
| Read audit logs and the administrative coverage report | Administrator. |

## Evidence Visibility

Public readers see only approved, workflow-managed evidence.

For history, heritage, economy, and facilities:

- Authors can also inspect their own pending and rejected submissions.
- Administrators can inspect all records, including legacy records.
- Private author and review metadata is omitted from public responses.

Population has a separate visibility policy:

- Contributors can inspect their own claims in addition to public evidence.
- Verifiers and administrators have reviewer visibility.
- Public responses expose the public evidence view rather than internal metadata.

Existing unmanaged records are not automatically approved or published.

## Independent Review

New reviewable evidence starts as `PENDING`.

The review workflow enforces:

- The reviewer must differ from the author.
- Rejection requires a nonblank reason.
- Only pending evidence can receive its initial review.
- Reviewed content cannot be silently overwritten.
- Population corrections preserve the previous claim through a successor record.

Approval indicates completion of the application's review workflow.
It is not an automatic guarantee that a claim is factually correct.

## CSRF Protection

CSRF protection applies to unsafe requests, including login, registration,
logout, and data mutations.

Clients obtain a token from:

```http
GET /api/v1/auth/csrf
```

The response includes the token and its header name.
Clients retain the associated session cookie and send the current token
using `X-CSRF-TOKEN`.

After successful login, clients obtain a fresh token before further writes.
Missing or invalid CSRF tokens result in a forbidden response.

## Browser Access and Cookies

Cross-origin access is configured using an explicit origin allowlist.
Credentialed browser requests must use an allowed origin.

Session cookies must be configured appropriately for the deployment environment.
For HTTPS deployment, `QARYATI_SESSION_COOKIE_SECURE` must be explicitly enabled.

The Docker Compose configuration defaults this setting to false for local HTTP,
so production profile selection alone does not override that Compose default.

## Request Validation and Concurrency

Request DTO validation checks required fields, accepted values, numeric ranges,
and relevant cross-field relationships.

Services additionally enforce:

- Resource existence.
- Ownership.
- Allowed review transitions.
- Source requirements.
- Correction rules.
- Expected record versions.

Stale versions return a conflict response rather than overwriting newer work.
Database constraints provide additional integrity protection.

## Rate Limiting

Default limits are:

| Request Category | Default Limit |
|---|---|
| Login attempts | 10 per minute per client IP. |
| Unsafe API requests | 60 per minute per username, or per IP for anonymous requests. |

Exceeded limits return `429 Too Many Requests` with a `Retry-After` header.

Limits are configurable and stored in application memory.
They are not shared automatically between multiple application instances.

## Auditability

Supported mutations and review decisions create actor-attributed audit records.

Audit records identify:

- The acting user.
- The target entity type and identifier.
- The action.
- Selected changes.
- The event timestamp.

Required audit records are saved in the same transaction as the business change.
An audit persistence failure rolls back that change.

No-op updates avoid generating unnecessary update events.

## Error Handling and Logging

Security and application failures use sanitized ProblemDetail responses.

Request correlation uses `X-Request-Id`, allowing a response to be associated
with its server-side logs.

Request logging excludes passwords, session cookies, CSRF tokens,
request bodies, and query strings.

Internal implementation details and stack traces are not returned as ordinary
client-facing error messages.

## Secrets and Configuration

Database passwords and provisioning credentials are supplied through
environment configuration rather than hardcoded application values.

Credentials are not part of the public village dataset.
Account provisioning is opt-in and must not remain enabled unnecessarily.

Public documentation and shared API collections must not include real passwords,
session cookies, or CSRF tokens.

## Current Limitations

- Session authorities do not refresh immediately after role changes.
- Rate-limit buckets and caches are local to each application instance.
- The current setup does not provide shared session management across instances.
- HTTPS, proxy behavior, and cookie settings require verification during deployment.

These limits describe the implemented system and should be considered
when preparing a public deployment.