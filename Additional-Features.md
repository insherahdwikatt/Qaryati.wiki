# Additional Features

Qaryati includes features that help users explore, compare, and share the available village information.

This page describes their implemented behavior. Whether a feature exceeds the original proposal should be established by comparing it with the proposal requirements.

## Printable Village Card

The village details page provides a button to print or save a village card.

The button opens an Arabic RTL preview. Users can then print the card or select **Save as PDF** in the browser's print dialog.

### Card Content

The card uses available village information and includes:

- Village identity and available geographic details.
- Population information from the latest available approved reference year.
- Supporting source information.
- Selected approved heritage, economic activity, and facility content.

Unknown fields are omitted. Population information identifies its reference year and is not presented as a current census.

The card does not load external maps or require an external service to generate the printable view.

### Benefit

Users can prepare a portable village summary for educational use, reference, or sharing.

## Explainable Village Recommendations

The system recommends similar villages using approved workflow-managed evidence and available geographic attributes.

The calculation considers dimensions such as:

- Geographic proximity.
- Economic activities.
- Heritage.
- History.
- Facilities.
- Population.
- Land area.

Available evidence determines which dimensions can be compared. Candidates with insufficient comparable evidence are excluded.

Results include similarity scores, evidence coverage, shared characteristics, and explanations.

### Interpretation

Scores describe weighted feature similarity. They are not probabilities or guarantees of factual accuracy.

The feature uses implemented calculations rather than an external generative AI service.

### Benefit

Users can discover villages with related characteristics and understand why each recommendation was returned.

## Village Comparison

Users can compare between two and four villages.

The comparison combines available geographic attributes with approved contribution data.

Population comparisons preserve reference periods, comparison contexts, and competing claims where relevant. Missing evidence is not replaced with invented values.

Derived indicators, such as population density, should be interpreted with their documented qualifications. Population growth comparisons require compatible observation contexts.

### Benefit

The feature presents relevant information together and helps users recognize similarities, differences, and gaps in the available evidence.

## Village Timeline

The timeline organizes approved historical entries chronologically.

It distinguishes between events with:

- A precise date.
- A year only.
- No usable date.

A year-only entry is not assigned an invented month or day. Undated entries are accounted for separately.

### Benefit

Users can follow the documented history of a village while retaining the precision and limitations of its sources.

## Geographic Neighbor Suggestions

The system can suggest geographically nearby villages using available coordinates and distance calculations.

These suggestions are separate from documented neighbor relationships.

Returning a suggestion does not create or modify a relationship in the database.

### Benefit

Users can explore nearby villages even when a documented neighbor link has not been entered.

Geographic proximity alone does not establish an administrative, historical, or social relationship.

## Village Data Completeness Indicators

The village data-quality feature summarizes the availability of information across the categories assessed by the implementation.

It helps users identify categories with available evidence and categories requiring further contribution.

### Interpretation

The indicator measures completeness of available information. It does not certify correctness, recency, or source reliability.

A village with more documented categories is not necessarily more accurately described than another village.

## Administrative Data-Quality Dashboard

Administrators can access a broader report of data completeness and missing information.

The report supports identifying where additional research, contributions, or review may be useful.

Access is restricted to the ADMINISTRATOR role.

### Benefit

The dashboard helps organize data improvement work without automatically generating or approving factual content.

## Interactive Village Atlas

The map provides geographic exploration using Leaflet and OpenStreetMap tiles.

Marker clustering groups nearby village markers. Users can inspect villages with available coordinates and access their profiles.

Photographs use project-maintained attribution and licensing information, with fallback presentation when an image is unavailable.

### Benefit

The atlas complements text search with a visual way to discover villages.

Map tiles remain dependent on external service availability.

## Shared Evidence Rules

The exploration features follow the application's evidence and visibility rules.

- Pending or rejected contributions are not treated as approved public evidence.
- Missing information remains distinguishable from a measured zero.
- Conflicting population claims are not silently collapsed into one certain value.
- Derived results do not automatically update village facts.
- Geographic suggestions do not automatically create documented relationships.

## API Access

The backend exposes read endpoints for recommendations, comparisons, timelines, geographic suggestions, and completeness indicators.

The administrator report remains protected.

Endpoint contracts and parameters are available in the public API documentation:

https://ydz42ovs0s.apidog.io/

## Related Pages

- [API Documentation](API-Documentation)
- [External Integrations](External-Integrations)
- [Database Design](Database-Design)
- [Testing and Performance](Testing-and-Performance)