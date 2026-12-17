# Satellite Image Classification and Change Detection

[Back to SpatialWorks](../../README.md)

These GDS 271 case studies use Sentinel-2 and Landsat imagery to answer two different questions. The Guelph study compares ways to classify a single scene. The Kelowna study compares ways to detect change across dates.

## Kelowna, British Columbia — Landsat change detection

![Two-date near-infrared composite of the Kelowna study area](images/kelowna-nir.jpg)

*August 19, 2015 NIR is in red. October 3, 2020 NIR is in green and blue. Red marks a higher 2015 response, cyan a higher 2020 response, and neutral tones similar responses.*

| Method | What I compared |
| --- | --- |
| NIR composites | Stacked two dates, then added September 22, 2010 in a separate three-date view to see patterns across all three acquisitions. |
| Signed NDVI difference | Subtracted 2020 NDVI from 2015 NDVI. One sampled patch returned +0.155, indicating a higher vegetation index in 2015. |
| Post-classification comparison | Encoded each ordered pair as `2015 class × 100 + 2020 class`. Code 110 represents needleleaf forest (1) followed by grassland (10). |
| Unsupervised change classification | Clustered NIR and SWIR-1 from both dates into 20 groups with K-means, then interpreted them against the false-colour scenes. |

![Pseudocolour display of coded 2015–2020 land-cover transitions in eastern Kelowna](images/kelowna-transitions.jpg)

*Selected transitions in the original comparison were mapped as orange for needleleaf forest to grassland, magenta for needleleaf forest to shrubland, and cyan for shrubland to built-up land.*

The August and October acquisitions differ in season. Moisture, phenology, clouds, shadows, and alignment can affect image differences. Class-to-class estimates also inherit errors from both land-cover maps. The K-means groups can contain multiple transitions.

Sources and tools include [USGS Landsat](https://www.usgs.gov/landsat-missions/landsat-data-access), [Natural Resources Canada land cover](https://open.canada.ca/data/en/dataset/11990a35-912e-4002-b197-d57dd88836d7), CATALYST Focus, and scikit-learn for the Kelowna clustering.

## Guelph, Ontario — Sentinel-2 land cover

| False-colour reference | Supervised classification |
| --- | --- |
| [![False-colour Sentinel-2 scene near Guelph](images/guelph-false-colour.jpg)](images/guelph-false-colour.jpg) | [![Maximum Likelihood classification of six land-cover classes near Guelph](images/guelph-supervised.jpg)](images/guelph-supervised.jpg) |

I compared [unsupervised ISODATA](images/guelph-isodata.jpg) with a supervised Maximum Likelihood classification of an April 27, 2016 Sentinel-2 scene at 10 m resolution. The supervised model used six classes and 25 training areas. Spectral separability and training histograms helped explain where the two results differed.

Guelph Lake was recognizable in both outputs. Residential and industrial or commercial surfaces had the weakest separation among the six training classes. Exposed fields sometimes resembled built surfaces, and a single pixel could contain roofs, roads, trees, or lawn. Agreement measured on the training samples describes how the model fit those samples. An independent reference sample would be needed to estimate map accuracy.

Source and tool include [Copernicus Sentinel-2 imagery](https://dataspace.copernicus.eu/explore-data/data-collections/sentinel-data/sentinel-2) and CATALYST Focus.
