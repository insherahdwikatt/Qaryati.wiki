# External Integrations

## Overview

Qaryati uses external geographic services for coordinate suggestions
and interactive map display.

It also includes locally packaged geographic and photographic assets,
and curated information supported by published references.

These serve different purposes: a runtime API integration is not the
same as a research source or a bundled dataset.

## Integration Summary

| Service or Resource | Purpose | Access Method |
|---|---|---|
| OpenStreetMap Nominatim | Suggest village coordinates. | Backend HTTP API requests. |
| OpenStreetMap tiles | Display the interactive map background. | Browser tile requests. |
| geoBoundaries | Provide the administrative boundary overlay. | Locally packaged GeoJSON. |
| Wikimedia Commons photographs | Illustrate village profiles. | Locally packaged images with attribution metadata. |
| ARIJ, PCBS, UNESCO, and other references | Support curated village information. | Documented research and explicit data import. |

## Nominatim Geocoding API

Nominatim is Qaryati's backend geographic API integration.

The application searches for a village and returns coordinate candidates
for administrator inspection. It searches the Arabic name first and can
fall back to the English name when no candidates are returned.

### Architecture

The integration uses:

- `GeocodingProvider`: provider abstraction.
- `NominatimGeocodingProvider`: external HTTP adapter.
- `GeocodingService`: suggestion validation, caching, and application orchestration.
- `VillageService`: coordinate updates and transactional auditing.

The provider abstraction keeps the external API separate from village
business rules and allows controlled provider substitution in tests.

### Application Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/v1/villages/{villageId}/geocode` | Retrieve coordinate suggestions. |
| POST | `/api/v1/villages/{villageId}/geocode/apply` | Apply a selected suggestion using its `placeId`. |

Both endpoints require the `ADMINISTRATOR` role.
Applying a suggestion also requires a valid session and CSRF token.

### Validation and Explicit Application

Returned candidates are checked for valid coordinates and configured
regional bounds.

Suggestions do not automatically change the database.
An administrator must explicitly select a currently offered candidate.

When applied, the village coordinates and their audit record are saved
within the same business transaction. The audit records the provider
and selected place identifier.

An external suggestion is not treated as automatically verified evidence.

## Resilience Controls

Default geocoding settings are:

| Setting | Default |
|---|---|
| Connection timeout | 2 seconds. |
| Read timeout | 5 seconds. |
| Maximum attempts | 3 total attempts. |
| Initial retry backoff | 500 milliseconds. |
| Backoff multiplier | 2.0. |
| Maximum backoff | 4 seconds. |
| Minimum interval between provider requests | 1 second. |
| Successful lookup cache lifetime | 24 hours. |
| Maximum cache entries | 1,000. |
| Candidate limit | 5. |

Every attempt, including retries, passes through request pacing.

Eligible transient server and connection failures receive bounded retries.
Client errors, including provider `429` responses, are not automatically retried.
Malformed responses are not repeatedly retried.

Successful lookups, including empty results, can be cached.
Failures are not cached.

Provider failures become controlled `503 Service Unavailable` responses.
They do not prevent ordinary village browsing or other unrelated API operations.

The integration sends an identifying User-Agent.
Operator contact information can be supplied through configuration.

## Interactive Map Tiles

The React frontend uses Leaflet and MarkerCluster to display villages.

Map background tiles are requested directly by the browser from:

```text
https://tile.openstreetmap.org/{z}/{x}/{y}.png
```

These tile requests are separate from Nominatim geocoding requests.
The backend geocoding cache, pacing, and retry settings do not control
the browser's map-tile requests.

The interface includes OpenStreetMap attribution.
If tiles are unavailable, the locally supplied boundary and village
markers can remain available, although the background map may be missing.

The application does not claim offline availability of external map tiles.

## Packaged Boundary Data

The administrative overlay uses a locally packaged geoBoundaries
GeoJSON asset.

The overlay represents the State of Palestine administrative geometry,
covering the West Bank and Gaza. It should not be confused with the
larger regional extent used to frame the map.

The bundled asset avoids a runtime boundary-API dependency.
Its source and CC BY 4.0 attribution are documented in the map guide.

## Village Photographs

Village images are stored locally rather than fetched from Wikimedia
during ordinary page viewing.

The photograph manifest records source and attribution information,
including the applicable license.

Image licensing is asset-specific. The project does not treat all
photographs as having the same license.

## Curated Information Sources

Village datasets cite references such as:

- ARIJ village profiles.
- Palestinian Central Bureau of Statistics publications.
- UNESCO descriptions.
- Other documented institutional and published references.

These are evidence sources, not live API integrations.

The importer reads prepared data and submits it through the application's
authenticated APIs. New reviewable evidence starts as `PENDING` and requires
independent review before public publication.

Population years, source details, and documented limitations are retained.
Historical population and facility records do not automatically describe
present-day conditions.

## Testing Approach

Geocoding tests cover provider behavior and service rules without depending
on live internet responses.

Coverage includes:

- Candidate handling and validation.
- Caching behavior.
- Request pacing.
- Retry and failure behavior.
- Administrator access controls.
- Explicit coordinate application and provenance.

The test profile disables real external geocoding by default.

## Current Limitations

- External services may reject requests, rate-limit access, or become unavailable.
- Provider coordinates may require human verification.
- Caches and pacing controls operate within each application process.
- Packaged assets require deliberate updates when their source data changes.
- Local database updates are not automatically distributed through Git.
- External geocoding does not establish the factual accuracy of unrelated village information.

## Related Repository Documentation

- [Geocoding Decision — ADR-006](https://github.com/insherahdwikatt/Qaryati/blob/main/docs/adr/ADR-006-external-geocoding.md)
- [Interactive Map Guide](https://github.com/insherahdwikatt/Qaryati/blob/main/docs/interactive-palestine-map.md)
- [Village Enrichment Guide](https://github.com/insherahdwikatt/Qaryati/blob/main/docs/village-enrichment.md)
- [Nablus Dataset Guide](https://github.com/insherahdwikatt/Qaryati/blob/main/docs/nablus-village-data.md)