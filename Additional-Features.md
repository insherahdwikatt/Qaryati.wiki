# Additional Features

## Overview

Beyond the core village-information and evidence-management functions,
Qaryati provides interactive exploration, comparison, and presentation features.

These features reuse stored information and approved evidence while making
missing data and comparison limitations explicit.

## 1. Arabic Interactive Village Atlas

The React frontend provides an Arabic RTL interface for exploring villages.

Users can:

- Browse village cards.
- Search names and filter by governorate.
- Explore available village coordinates on an interactive map.
- Select markers and open village information.
- View locally packaged village photographs with attribution.

Leaflet and MarkerCluster support map interaction and marker grouping.
Villages without coordinates remain accessible through the browsing interface.

The map overlay represents the State of Palestine administrative geometry.
The wider map viewport is separate from that boundary overlay.

### Value

The atlas connects structured village information with geographic exploration,
making the platform easier to use than an API-only system.

## 2. Printable Village Card

A village-details action opens an Arabic RTL print preview.

The card includes available profile information, the latest approved
population year with supporting sources, and selected approved heritage,
economy, and facility records.

Important behavior:

- Unknown fields and empty sections are omitted.
- Historical population is not presented as a current census.
- Competing population claims are retained.
- Superseded population claims are excluded when replaced by approved corrections.
- Long content is shortened for readable presentation.
- The preview does not load external maps, images, or fonts.

The user selects printing or Save as PDF through the browser's print dialog.
This is not a direct server-generated PDF download.

### Value

Users can prepare a compact, shareable village reference without manually
copying information from multiple sections.

## 3. Evidence Coverage Dashboard

The data-quality feature measures evidence availability across six dimensions:

1. Geographic coordinates.
2. Population.
3. History.
4. Heritage.
5. Economy.
6. Facilities.

Each covered dimension contributes equally to the coverage percentage.

A public village view shows available and missing dimensions.
An administrator report supports prioritizing documentation work.

### Interpretation

Coverage measures whether qualifying information exists.
It does not measure factual accuracy, freshness, or completeness within a category.

### Value

The feature makes documentation gaps visible instead of hiding them behind
an apparently complete village profile.

## 4. Explainable Village Recommendations

The recommendation engine suggests villages with similar documented characteristics.

It uses seven strategies:

| Dimension | Base Weight |
|---|---|
| Geographic proximity | 25% |
| Economic activities | 20% |
| Heritage | 15% |
| Historical characteristics | 15% |
| Facilities | 10% |
| Comparable population scale | 10% |
| Land area | 5% |

The implementation uses geographic distance, normalized category overlap,
and guarded numeric ratios.

Missing dimensions are excluded from comparison, and remaining weights
are normalized. Recommendations require at least two comparable dimensions
and sufficient evidence coverage.

Responses include scores, shared characteristics, and explanations.

### Interpretation

This is a deterministic content-based algorithm implemented with the
Strategy Pattern. It does not use an external AI service, an LLM,
or a trained machine-learning model.

A similarity score is not a probability or a guarantee that two villages
are equivalent.

### Value

Users can discover related villages and understand the evidence behind
each recommendation.

## 5. Side-by-Side Village Comparison

Users can compare two to four distinct villages.

The comparison includes:

- Core profile and geographic information.
- Approved population evidence and its context.
- Evidence coverage.
- Shared history, heritage, economy, and facility categories.
- Pairwise geographic distances when coordinates exist.
- Guarded population growth calculations.
- Indicative population density where inputs are available.

Bulk queries avoid repeated per-village database retrieval.

### Interpretation

Competing population claims remain visible rather than being silently averaged.

Population growth is calculated only when the available observations meet
the comparison rules.

Density is explicitly flagged as indicative because the current schema
cannot verify population and land-area boundary and period alignment.

### Value

The feature supports structured exploration while preserving uncertainty
and differences between sources.

## 6. Historical Village Timeline

The timeline combines explicitly dated approved history entries and
effective approved population claims.

It preserves whether a record has:

- An exact date.
- A year only.

Undated history is not assigned invented dates and is reported separately
through an excluded-undated count.

### Value

Users can follow documented changes over time without confusing approximate
temporal information with exact dates.

## 7. Geographic Neighbor Suggestions

The platform can suggest nearby villages using stored coordinates
and Haversine distance.

Suggestions:

- Are read-only.
- Include distance information.
- Require usable coordinates.
- Remain separate from documented neighbor relationships.
- Do not automatically create or modify geographic relationships.

### Value

Users can explore nearby places without presenting calculated proximity
as an officially documented neighbor relationship.

## 8. Reusable Curated-Data Import

The project includes explicit village-data import tools and documented datasets.

The PowerShell workflow supports resource matching, repeat-run duplicate
avoidance, UTF-8 Arabic content, and controlled handling of request limits.

Imported reviewable records start as `PENDING`.
The importer does not automatically approve its own submissions.

The PowerShell import spans multiple API calls and is not transactional
across the whole operation.

### Value

The team can share curated information through versioned files without
distributing local accounts or relying on identical database identifiers.

## Responsible Presentation

Across these features, Qaryati follows consistent rules:

- Preserve source attribution.
- Distinguish approved evidence from pending submissions.
- Retain competing claims.
- Show missing information explicitly.
- Label derived and indicative values.
- Avoid inventing dates, coordinates, or factual content.
- Keep synthetic demonstration data out of public discovery.

## Related Documentation

- [Interactive Map](https://github.com/insherahdwikatt/Qaryati/blob/main/docs/interactive-palestine-map.md)
- [Evidence Coverage](https://github.com/insherahdwikatt/Qaryati/blob/main/docs/data-quality.md)
- [Recommendations](https://github.com/insherahdwikatt/Qaryati/blob/main/docs/recommendations.md)
- [Village Comparison](https://github.com/insherahdwikatt/Qaryati/blob/main/docs/village-comparison.md)
- [Timeline and Neighbor Suggestions](https://github.com/insherahdwikatt/Qaryati/blob/main/docs/timeline-and-neighbor-suggestions.md)