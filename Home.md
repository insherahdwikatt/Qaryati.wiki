# Qaryati | قريتي

Qaryati is a web platform for exploring and documenting Palestinian villages. It brings together geographic information, population records, history, heritage, economic activities, and facilities, with references that help users trace the information to its sources.

The platform supports public browsing and a controlled contribution and review workflow.

## Project Links

| Resource | Link |
|---|---|
| Live Website | https://qaryati-five.vercel.app/ |
| Backend | https://qaryati-xkls.onrender.com |
| Public API Documentation | https://ydz42ovs0s.apidog.io/ |
| GitHub Repository | https://github.com/insherahdwikatt/Qaryati |
| Project Wiki | https://github.com/insherahdwikatt/Qaryati/wiki |

## Main Capabilities

- Search and browse village profiles.
- Explore villages on an interactive map.
- View population records and their sources.
- Explore village history, heritage, economic activities, and facilities.
- View alternative names and documented neighboring villages.
- Submit and review contributions according to user roles.
- Trace changes through audit records.

## Additional Exploration Features

- Village cards that can be printed or saved as PDF.
- Explainable recommendations for similar villages.
- Comparison of selected villages.
- Chronological village timelines.
- Geographic suggestions for nearby villages.
- Indicators of data completeness and an administrator data-quality dashboard.

Recommendations and completeness indicators help users explore the available evidence; they do not certify the factual accuracy of the information.

## Deployment Overview

The React frontend is hosted on Vercel, and the Spring Boot backend is hosted on Render.

The frontend supports a configurable API base URL through `VITE_API_URL`. The Vercel configuration forwards requests under `/api` to the Render backend.

PostgreSQL stores application data, and Flyway manages database schema migrations. Public API documentation is published through Apidog.

## Users and Access

Public visitors can browse public information without signing in.

Authenticated users have one or more of the following roles:

- **CONTRIBUTOR:** submits contributions and manages permitted pending content.
- **VERIFIER:** reviews population contributions according to the authorization rules.
- **ADMINISTRATOR:** manages village information and performs administrative and review operations.

Workflow-managed contributions use pending, approved, and rejected states. Public views expose approved contributions according to each endpoint's visibility rules.

## Documentation Navigation

- [Technology Stack](Technology-Stack)
- [Architecture](Architecture)
- [Database Design](Database-Design)
- [API Documentation](API-Documentation)
- [Security and Authorization](Security-and-Authorization)
- [External Integrations](External-Integrations)
- [Testing and Performance](Testing-and-Performance)
- [Installation and Running](Installation-and-Running)
- [Additional Features](Additional-Features)
- [Repository and Development Workflow](Repository-and-Development-Workflow)