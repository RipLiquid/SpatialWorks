# Edmonton 311 Pothole Requests

[Back to SpatialWorks](../../README.md)

This GDS 287 project uses ArcGIS Pro and ArcGIS Online to show where residents submitted road pothole requests in 2025. The neighbourhood-level map gives maintenance teams a starting point for comparing reported demand with inspections and work orders.

[![Edmonton neighbourhoods shaded by counts of 2025 road pothole requests](images/edmonton-311.jpg)](https://arcg.is/1TaK4i4)

[Open the interactive map](https://arcg.is/1TaK4i4)

## How the map was built

1. Filtered a fixed 2025 extract to the exact service description `POTHOLE:Road Pothole` within the Roadway Maintenance pothole category.
2. Grouped requests by neighbourhood ID and summed the count field. Cross-checked the ArcGIS summary against a separate grouping of the CSV.
3. Matched the grouped IDs to a municipal boundary export, keeping all 407 polygons. Published the joined layer with neighbourhood names, counts, and a distinct symbol for polygons without matched totals.

| Join outcome | Requests |
| --- | ---: |
| Matched a neighbourhood boundary | 11,045 |
| Missing neighbourhood ID | 197 |
| ID present with no matching boundary | 70 |
| Total after filtering | 11,312 |

The **11,045 matched requests** cover **384 neighbourhoods**. The map measures reports for the selected category. Repeated reports, uneven traffic, road length, and differing use of 311 can all affect the counts. The request coordinates represent area centroids, so the boundary join is the appropriate scale for this comparison.

Data sources are the [City of Edmonton 311 catalogue](https://data.edmonton.ca/City-Administration/311-Requests/q7ua-agfg) and [neighbourhood boundaries](https://data.edmonton.ca/City-Administration/City-of-Edmonton-Neighbourhoods/65fr-66s6). The live catalogue may differ from the fixed course extract.
