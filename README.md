# SpatialWorks

SpatialWorks is my GIS portfolio. It brings together satellite remote sensing, municipal spatial analysis, and cartography using QGIS, ArcGIS Pro, ArcGIS Online, Survey123, and CATALYST Focus.

## Selected GIS Projects

| Map preview | Project |
| --- | --- |
| <a href="projects/remote-sensing/images/kelowna-nir.jpg"><img src="images/selected/remote-sensing.jpg" width="240" alt="Two-date Landsat composite near Kelowna"></a> | **[Satellite Image Classification and Change Detection](projects/remote-sensing/)** · Sentinel-2 land-cover classification near Guelph and Landsat change detection near Kelowna. |
| <a href="projects/brantford-flood-exposure/images/brantford-floodplain.jpg"><img src="images/selected/brantford-flood-exposure.jpg" width="240" alt="Regulatory floodplain and exposed infrastructure in Brantford"></a> | **[Brantford Floodplain Exposure](projects/brantford-flood-exposure/)** · ArcGIS Pro overlays quantify the infrastructure within Brantford’s regulatory floodplain. |
| <a href="projects/edmonton-311/images/edmonton-311.jpg"><img src="images/selected/edmonton-311.jpg" width="240" alt="Neighbourhood counts of Edmonton 311 pothole requests"></a> | **[Edmonton 311 Pothole Requests](projects/edmonton-311/)** · A validated neighbourhood join turns 311 reports into an interactive ArcGIS Online map. |
| <a href="projects/terrainforge/images/terrain-map.png"><img src="images/selected/terrainforge.jpg" width="240" alt="Shaded terrain map of Hamilton and Burlington"></a> | **[TerrainForge](projects/terrainforge/)** · QGIS cartography using elevation, hillshade, and contours to show relief in Hamilton–Burlington. |
| <a href="projects/electionatlas/images/michigan-2020-2024-shift.png"><img src="images/selected/electionatlas.jpg" width="240" alt="Michigan county map of presidential vote-margin shifts from 2020 to 2024"></a> | **[ElectionAtlas](projects/electionatlas/)** · County FIPS joins and diverging symbology show how presidential vote margins shifted across Michigan. |
| <a href="projects/cyclesafeto/images/cycling-network-overlay.png"><img src="images/selected/cyclesafeto.jpg" width="240" alt="Toronto cyclist collision density overlaid with cycling facilities"></a> | **[CycleSafeTO](projects/cyclesafeto/)** · ArcGIS Online overlays serious cyclist collision hotspots with Toronto's cycling network. |

## GIS Exercises and Fieldwork

### 1. Map Projections

Compare four world projections to see how CRS choice changes area, shape, and distance.

<p align="center">
  <img src="projections/sinusoidal.png" width="48%" />
  <img src="projections/pseudo-mercator.png" width="48%" />
</p>

[View all projection maps](projections/)

### 2. Proportional-Symbol Mapping

Use proportional symbols to map population totals at national, provincial, and metropolitan scales.

<p align="center">
  <img src="proportional-symbols/canada-age-65-plus.png" width="48%" />
  <img src="proportional-symbols/ontario-age-0-14.png" width="48%" />
</p>

[View proportional-symbol maps](proportional-symbols/)

### 3. Choropleth Mapping

Map older adults in Toronto, population change across Canada, and household income in Kitchener–Waterloo–Cambridge.

<p align="center">
  <img src="choropleths/canada-population-change.png" width="48%" />
  <img src="choropleths/kwc-median-household-income.png" width="48%" />
</p>

[View choropleth maps](choropleths/)

### 4. Vector Mapping and Data Integration

Compare street-tree diameters in Victoria Park. A second QGIS map combines Toronto homicide locations with historical census tracts and Great Lakes bathymetry.

![Victoria Park tree inventory](vector-mapping/victoria-park-tree-inventory.png)

![Toronto homicide data integration](vector-mapping/toronto-homicides-census-bathymetry.png)

[View vector mapping work](vector-mapping/)

### 5. Field GIS and ArcGIS Online

Collect a campus coffee-shop census in ArcGIS Survey123, then map a derived best-value measure in ArcGIS Online.

<p align="center">
  <img src="field-gis/survey123-mobile-collection.png" width="30%" />
  <img src="field-gis/best-value-coffee-shops.png" width="66%" />
</p>

[View field GIS work](field-gis/)

### 6. Interactive Web Mapping

Explore a global life-expectancy map and a municipal map with popups, layer controls, and scale-dependent visibility.

<p align="center">
  <img src="web-mapping/global-life-expectancy.png" width="48%" />
  <img src="web-mapping/neighbourhood-scale-layers.png" width="48%" />
</p>

[View web mapping examples](web-mapping/)

### 7. Raster Analysis

Compare census-derived measures and estimated emissions with raster preparation and reclassification in ArcGIS Pro.

[View the Ontario raster maps](raster-analysis/)

## Tools and Coursework

These projects grew out of university geospatial coursework. QGIS and ArcGIS Pro supported cartography and spatial analysis. Survey123 and ArcGIS Online supported field collection, hosted layers, and interactive maps. CATALYST Focus and Python supported the satellite imagery work.

## Academic Integrity

This repository contains university coursework shared for portfolio review and educational reference only. Copying, redistributing, or submitting this work as coursework is not permitted.

See [ACADEMIC_INTEGRITY.md](ACADEMIC_INTEGRITY.md) for details.
