# External Integrations

Qaryati uses external services for map display and coordinate lookup. It also uses documented research sources and attributed photographs to enrich village profiles.

Runtime integrations are distinct from research references: consulting a report does not mean that the application calls that organization's API.

## Integration Overview

| Service or Source | Use | Integration Type |
|---|---|---|
| OpenStreetMap | Map tiles and links to geographic locations. | Browser requests and external links. |
| Nominatim | Looking up candidate coordinates for a village. | Backend HTTP integration. |
| Wikimedia Commons | Sources for village photographs. | Attributed image assets with project-maintained metadata. |
| ARIJ, PCBS, UNESCO, and other documented references | Supporting village information and citations. | Research and curated data import. |

## OpenStreetMap

The frontend uses Leaflet to display an interactive map with OpenStreetMap tiles.

Leaflet.markercluster groups nearby markers to make the map easier to navigate.

Village profiles with coordinates can also provide a link to view their location on OpenStreetMap.

### Responsibilities

- Leaflet renders the map interface.
- OpenStreetMap supplies the map tiles.
- Qaryati supplies village information and available coordinates.
- Marker clustering changes the presentation of markers, not the stored village data.

Map availability depends on the external tile service and network connectivity. Tile requests can be delayed, fail, or be rate-limited.

A map-loading issue does not by itself mean that village records are missing from the database.

## Nominatim Geocoding

The backend integrates with OpenStreetMap Nominatim to look up geographic coordinates.

The default provider URL is:

```text
https://nominatim.openstreetmap.org
```

Geocoding operations are restricted to ADMINISTRATOR users.

### Lookup and Apply

Coordinate lookup and applying a result are separate operations:

1. An administrator requests candidate coordinates.
2. The backend queries the configured geocoding provider.
3. The administrator evaluates the result.
4. Applying coordinates requires a separate authorized operation.

An external lookup does not automatically overwrite the village profile. Applied changes follow the application's validation and audit rules.

### Reliability Controls

The integration provides configurable:

- Connection and read timeouts.
- Request pacing.
- Retries for eligible failures.
- Retry backoff.
- Result caching.
- Identifying User-Agent and optional contact information.
- Provider enablement and base URL.

Default settings include a two-second connection timeout, a five-second read timeout, a minimum one-second request interval, and a 24-hour cache lifetime.

Client-error responses, including HTTP 429, are not treated as retryable failures by the integration.

These controls reduce repeated requests and limit the effect of provider failures. They do not guarantee that an external result is geographically correct.

## Village Photographs

The project includes village photographs sourced from Wikimedia Commons, with attribution and licensing information maintained alongside the image assets.

Photographs are presentation assets and are separate from workflow-managed factual contributions.

The interface can use a fallback presentation when an image is unavailable.

Wikimedia Commons is an image source in this implementation; the documentation does not claim a live Commons search API integration.

## Research Sources and Provenance

Village information is curated from documented references, including:

- ARIJ village profiles.
- Palestinian Central Bureau of Statistics publications.
- UNESCO descriptions.
- Other references identified in the dataset documentation.

Source records can include a title, author or organization, publication date, URL, and citation details.

Individual contributions reference supporting sources. Village-source associations can also record broader references for a village.

### Handling Uncertainty

The data preparation process preserves uncertainty rather than inventing missing values.

Examples include:

- Leaving unknown coordinates or areas empty.
- Identifying the year associated with population figures.
- Preserving competing claims where sources disagree.
- Treating older facility descriptions as dated evidence rather than proof of current operation.

A source link supports traceability; it does not automatically establish that every claim is current or correct.

## Data Import and Review

Curated datasets are stored in project JSON files and imported using the supported import tools.

Importing information is separate from approving it. New workflow-managed contributions enter the review process and are not automatically published as approved evidence.

Local database records and review decisions do not move to the deployed database merely because code is pushed to GitHub.

## Features Without External AI Services

Village recommendations are calculated from the project's own evidence and geographic attributes.

Comparison, timelines, completeness indicators, and geographic neighbor suggestions also use application data and implemented calculations.

These features do not require an external generative AI API.

## Print Card Independence

The village print card uses available application data and browser printing.

It does not load an external map or depend on a geocoding request to produce the printable card.

## Hosting and Documentation Services

Vercel, Render, GitHub, and Apidog support hosting, collaboration, and documentation.

They are infrastructure and development services rather than sources of village facts.

- Vercel hosts the frontend.
- Render hosts the backend.
- GitHub hosts the repository and Wiki.
- Apidog publishes the API reference.

## Related Pages

- [Technology Stack](Technology-Stack)
- [Architecture](Architecture)
- [Database Design](Database-Design)
- [Additional Features](Additional-Features)