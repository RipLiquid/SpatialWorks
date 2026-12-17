# Brantford Floodplain Exposure

[Back to SpatialWorks](../../README.md)

I used ArcGIS Pro to estimate how much municipal infrastructure overlaps the Grand River regulatory floodplain in Brantford, Ontario. This GDS 287 case study combines a citywide overlay with smaller-area digitizing and data quality checks.

[![Brantford floodplain exposure map showing the regulatory boundary, selected infrastructure, and an exposure table](images/brantford-floodplain.jpg)](images/brantford-floodplain.jpg)

## Method and results

- Used the regulatory floodplain as an overlay for streets, paths and trails, buildings, parcels, sports fields, and residential zoning.
- Measured only the portions of lines and residential-zoned polygons within the floodplain. Counted buildings, parcels, and sports fields that intersect it.
- The mapped overlay includes **3,722 building footprints**, **56.36 km of streets**, and **47.09 km of paths and trails**. These figures describe potential exposure under the regulatory boundary. Estimating damage would require flood depths and information about the vulnerability of individual structures.

## Digitizing and quality checks

In one local study area, I digitized features and standardized building type and storey count with geodatabase domains. I also used a closest spatial join with a 30 m radius to match 33 street trees to address points. I visually checked a sample of those matches because the nearest point can fall across the street or on an adjacent property.

Data sources are [City of Brantford Open Data](https://www.brantford.ca/your-government/open-data/) and [GRCA geospatial downloads](https://data.grandriver.ca/downloads-geospatial.html). Basemap credits appear on the map.
