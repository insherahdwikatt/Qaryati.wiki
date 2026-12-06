# Installation and Running

## Overview

Qaryati consists of:

- A Spring Boot backend.
- A PostgreSQL database.
- A separate React frontend.

Docker Compose runs the backend and database.
The frontend can be started separately using Vite.

The addresses below are local development addresses, not public submission links.
A public deployment is planned separately and is not documented as completed.

## Prerequisites

| Tool | Purpose |
|---|---|
| Git | Clone and update the repository. |
| Docker Desktop with Docker Compose | Build the backend and run PostgreSQL. |
| Node.js and npm compatible with the frontend dependencies | Install and run the React frontend. |
| PowerShell | Execute the Windows commands below. |
| Java 21 | Required for running Maven directly outside the Docker build. |

Start Docker Desktop before running Compose or backend integration tests.

## 1. Clone the Repository

For a new checkout:

```powershell
git clone https://github.com/insherahdwikatt/Qaryati.git
cd Qaryati
```

For an existing checkout, inspect the working tree before updating:

```powershell
git status
git fetch origin
```

Integrate the intended remote branch according to the team's Git workflow.
Preserve uncommitted work before switching or merging branches.

## 2. Configure the Database Password

Compose requires `QARYATI_DB_PASSWORD`.

In PowerShell, enter it without displaying it:

```powershell
$dbSecret = Read-Host "Database password" -AsSecureString
$env:QARYATI_DB_PASSWORD = [System.Net.NetworkCredential]::new("", $dbSecret).Password
Remove-Variable dbSecret
```

The environment variable applies to the current PowerShell session.

For an existing database volume, use its existing password.
Changing this variable does not change the password stored inside PostgreSQL.

Do not commit real passwords to Git or include them in shared documentation.

## 3. Build and Start the Backend and Database

From the repository root:

```powershell
docker compose up -d --build
```

Compose starts:

| Service | Container | Local Port |
|---|---|---|
| Spring Boot backend | `qaryati-app` | `8080` |
| PostgreSQL | `qaryati-db` | Host `5433` mapped to container `5432` |

The backend connects to PostgreSQL through the Compose service network.
Host tools connect through port `5433`.

Flyway applies pending migrations during backend startup.
An existing database is updated through migrations rather than recreated.

## 4. Verify Startup

Check container status:

```powershell
docker compose ps
```

Inspect backend logs:

```powershell
docker compose logs --tail=100 app
```

Confirm successful application startup and migration completion.

The public village collection is available locally at:

```text
http://localhost:8080/api/v1/villages
```

An empty `content` array can be a valid response from a database without
imported village data.

## 5. Start the Frontend

Open another PowerShell terminal and navigate to the frontend directory:

```powershell
cd C:\path\to\Qaryati\frontend
npm ci
npm run dev
```

Replace the example filesystem path with the actual checkout location.

Open the address printed by Vite, normally:

```text
http://localhost:5173
```

The current frontend source uses the local backend API address.
Public deployment will require appropriate API-origin and security configuration.

## 6. Open API Documentation

When API documentation is enabled:

```text
http://localhost:8080/swagger-ui.html
```

OpenAPI JSON:

```text
http://localhost:8080/v3/api-docs
```

These are development addresses.
They do not replace the instructor's required public Postman or Apidog link.

## Accounts and Permissions

Public registration creates a `CONTRIBUTOR` account.

Administrative access requires an existing administrator account or explicit,
opt-in provisioning using the project's documented configuration.

There is no shared default administrator password in this guide.
Credentials and local accounts are not distributed with village datasets.

See the repository's authentication guide for provisioning details.

## Village Data

A fresh database does not automatically contain the curated local database.

The repository provides:

- An explicit Java starter-data import.
- PowerShell village-data export and import.
- Curated village datasets and source documentation.
- Separate opt-in synthetic fixtures for performance testing.

Use the documented importer appropriate to the dataset.
Do not enable synthetic performance fixtures merely to populate the public interface.

New imported reviewable evidence starts as `PENDING`.
A different eligible reviewer must approve it before public publication.

Local approvals, accounts, and database contents are not automatically
transferred through Git.

## Build and Test Commands

### Backend Tests

Run from the repository root with Java 21 and Docker available:

```powershell
.\mvnw.cmd test
```

Integration tests use disposable PostgreSQL containers.

### Frontend Checks

Run from `frontend`:

```powershell
npm run lint
npm run build
```

The production frontend build is written to `frontend/dist`.
Creating the build does not publish it to an external host.

## Stop and Restart

Stop the Compose environment while preserving its database volume:

```powershell
docker compose stop
```

Start the existing containers again:

```powershell
docker compose start
```

After backend source changes, rebuild:

```powershell
docker compose up -d --build
```

Database data is stored in a named Docker volume.
Removing a container is different from deleting that volume.

## Configuration Profiles

| Profile | Purpose |
|---|---|
| `dev` | Local development; the default profile. |
| `test` | Isolated automated testing. |
| `prod` | Deployment configuration requiring explicit environment settings. |

Important configuration includes:

- Database connection settings.
- Allowed CORS origins.
- Session-cookie security.
- Rate limits.
- Geocoding settings.
- API documentation availability.

Selecting `prod` does not itself publish the application or establish HTTPS.

## Troubleshooting

| Symptom | Checks |
|---|---|
| Containers do not start | Confirm Docker Desktop is running and inspect Compose logs. |
| Database authentication fails | Check the password against the existing database volume. |
| Port is already in use | Check local services using ports `8080`, `5433`, or the Vite port. |
| Frontend cannot reach the API | Confirm backend startup, API address, and allowed frontend origin. |
| New evidence is not public | Check its review status and independent approval. |
| Write request returns 403 | Check the session, current CSRF token, permissions, and ownership. |
| Requests return 429 | Observe `Retry-After` and reduce request frequency. |
| Map background is unavailable | External map tiles may be unavailable or rate-limited. |

## Related Repository Guides

- [Main README](https://github.com/insherahdwikatt/Qaryati/blob/main/README.md)
- [Authentication and Provisioning](https://github.com/insherahdwikatt/Qaryati/blob/main/docs/authentication.md)
- [Starter Data](https://github.com/insherahdwikatt/Qaryati/blob/main/docs/starter-data.md)
- [Village Enrichment](https://github.com/insherahdwikatt/Qaryati/blob/main/docs/village-enrichment.md)
- [Nablus Dataset](https://github.com/insherahdwikatt/Qaryati/blob/main/docs/nablus-village-data.md)