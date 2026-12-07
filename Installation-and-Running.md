# Installation and Running

## Use the Deployed Application

The published application is available at:

https://qaryati-five.vercel.app/

No local installation is required for public browsing.

Public API documentation:

https://ydz42ovs0s.apidog.io/

Backend origin:

https://qaryati-api-mh.azurewebsites.net

Protected operations require an account with the appropriate permissions. Accounts created in a local database are not automatically available in the deployed database.

## Local Development Requirements

- Git.
- Docker Desktop with Docker Compose.
- A Node.js version compatible with the project's Vite version.
- npm.
- Java 21 when running Maven directly or executing backend tests.

The backend Docker build supplies its own Java build and runtime environments. A separate local Maven installation is unnecessary because the repository includes Maven Wrapper.

## Clone the Repository

```powershell
git clone https://github.com/insherahdwikatt/Qaryati.git
cd Qaryati
```

## Start PostgreSQL and the Backend

Start Docker Desktop.

From the repository root, set the local database password in PowerShell:

```powershell
$env:QARYATI_DB_PASSWORD = Read-Host "Local development database password"
docker compose up -d --build
```

For an existing database volume, use the password originally configured for that database. Changing the environment variable does not change an existing PostgreSQL user's password.

The environment variable applies to the current PowerShell session. Set it again in a new terminal before running Compose commands that require it.

### Local Services

| Service | Address |
|---|---|
| Spring Boot backend | http://localhost:8080 |
| API base | http://localhost:8080/api/v1 |
| PostgreSQL from the host | localhost:5433 |
| PostgreSQL from the app container | postgres:5432 |

Docker Compose runs PostgreSQL and the backend. It does not start the React development server.

## Check Backend Startup

```powershell
docker compose ps
docker compose logs --tail=100 app
```

Check that Spring Boot completed startup and connected to PostgreSQL.

Flyway validates and applies the required migrations during application startup.

To open the public village endpoint from PowerShell:

```powershell
Start-Process "http://localhost:8080/api/v1/villages"
```

A URL entered alone in PowerShell is not a command.

## Start the Frontend

Open another terminal from the repository root:

```powershell
cd frontend
npm ci
$env:VITE_API_URL = "http://localhost:8080/api/v1"
npm run dev
```

Open the address printed by Vite.

The development profile allows the configured local frontend origins. If a different origin is used, update `QARYATI_CORS_ALLOWED_ORIGINS` for the backend accordingly.

The frontend reads its API base from `VITE_API_URL`. If the variable is absent, the code falls back to `http://localhost:8080/api/v1`.

Vite environment values are incorporated into the frontend build. Changing the value for a published frontend requires rebuilding and redeploying it.

## Local API Documentation

When enabled, Swagger UI and the OpenAPI specification are available at:

```text
http://localhost:8080/swagger-ui.html
http://localhost:8080/v3/api-docs
```

The public Apidog site provides the published API reference independently of whether Swagger UI is enabled on a particular deployment.

## Accounts and Authentication

Public browsing does not require an account.

Users can register through the application to obtain a CONTRIBUTOR account. Registration does not grant verifier or administrator permissions.

Privileged account provisioning is an explicit startup operation documented in the repository. It is disabled by default and does not modify existing accounts.

The PostgreSQL username and password are database credentials. They are separate from application login credentials.

Authentication uses session cookies and CSRF tokens. Follow the sequence in [API Documentation](API-Documentation) when testing authenticated API requests.

## Database Persistence

Docker Compose stores local PostgreSQL data in the named `postgres_data` volume.

To stop the local services:

```powershell
docker compose down
```

This stops and removes the Compose containers and network while retaining the named database volume.

Do not add `-v` unless intentionally deleting the local database volume and its contents.

## Data Import

Starting the application creates or migrates the schema; it does not automatically import every curated dataset.

The repository contains dataset files and import instructions, including:

```text
docs/meera-public-village-data.json
docs/nablus-village-data.json
docs/village-enrichment.md
docs/nablus-village-data.md
```

For example, an authorized administrator can import the Nablus dataset into the local application:

```powershell
.\scripts\village-data.ps1 `
  -Mode Import `
  -DataFile .\docs\nablus-village-data.json `
  -BaseUrl http://localhost:8080/api/v1
```

The script prompts for application administrator credentials.

New workflow-managed contributions enter the review process. Importing them does not automatically approve them.

Use the intended target URL explicitly when importing into a deployed environment. Local data is not transferred by pushing code to GitHub.

## Deployed Frontend and Backend

The frontend is hosted on Vercel. The Spring Boot backend and PostgreSQL database are hosted on Microsoft Azure.

Backend origin:

https://qaryati-api-mh.azurewebsites.net

The repository includes a Vercel rewrite in `frontend/vercel.json`:

```text
/api/:path* → https://qaryati-api-mh.azurewebsites.net/api/:path*
```

For this forwarding arrangement, configure the frontend environment variable in Vercel as:

```text
VITE_API_URL=/api/v1
```

The backend Dockerfile builds the Java application and packages it in a separate runtime image. Database data must be persisted independently of the application container.

## Production Configuration

The production profile supports the following environment settings:

| Variable | Purpose |
|---|---|
| `SPRING_PROFILES_ACTIVE=prod` | Selects the production profile. |
| `QARYATI_DB_URL` | PostgreSQL JDBC connection URL. |
| `QARYATI_DB_USERNAME` | Database account name. |
| `QARYATI_DB_PASSWORD` | Database password. |
| `QARYATI_PORT` | Application listening port, when a host-specific value is needed. |
| `QARYATI_SESSION_COOKIE_SECURE` | Controls secure session cookies; defaults to true in the production profile. |
| `QARYATI_CORS_ALLOWED_ORIGINS` | Exact origins permitted for cross-origin browser requests. |
| `QARYATI_API_DOCS_ENABLED` | Enables or disables OpenAPI and Swagger UI. |
| `QARYATI_GEOCODING_USER_AGENT` | Identifying User-Agent for the geocoding provider. |
| `QARYATI_GEOCODING_CONTACT_EMAIL` | Optional operator contact for geocoding requests. |

Configure database TLS and connection options according to the database host's requirements.

The production profile disables interactive API documentation by default. Enable it explicitly if it is needed.

These are supported configuration options, not a claim that every listed setting was inspected in the hosting dashboard.

The bundled Compose configuration defaults to local development. Switching its profile alone is not a complete production deployment procedure.

## Common Problems

| Problem | What to Check |
|---|---|
| Compose reports a missing database password | Set `QARYATI_DB_PASSWORD` in the current terminal. |
| PostgreSQL rejects authentication | Use the password associated with the existing database volume. |
| Frontend loads but requests fail | Check the API base, backend availability, and CORS settings. |
| Login returns 401 | Check credentials against the database used by that deployment. |
| A write returns 403 | Check the session, current CSRF token, role, and ownership rules. |
| Swagger is unavailable | Check whether API documentation is enabled for the active profile. |
| Maps fail to load | Check connectivity and the external map provider's response. |

## Related Pages

- [Technology Stack](Technology-Stack)
- [Architecture](Architecture)
- [API Documentation](API-Documentation)
- [Security and Authorization](Security-and-Authorization)