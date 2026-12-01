# From Burn Scar to City

This project follows Spruce Wash from the 2019 Museum Fire footprint toward Flagstaff. It asks how the map of upstream land changes when the terrain grid changes, and where satellite observations show the strongest landscape change around the fire.

![Preview of the site](flagstaff-museum-fire-preview.gif)

## Try the map

Clone or download this repository and open [index.html](index.html) in a browser. All map layers are bundled with the page and work offline.

1. In **Catchments**, select **Route 66 gauge** and switch between **30 m** and **60 m**. At the coarser resolution the modeled outlet moves to another drainage branch. The two upstream areas overlap by about 10%.
2. Open **Steep burned area** or **Street crossings** to see where the modeled flow paths meet burned slopes and roads.
3. Open [**Storms and satellite change**](index.html#storms). Pick a storm observation, then compare **2017–2018** with **2018–2019** using the satellite interval menu. The maps share a color scale.

## Where the layers come from

The drainage analysis uses USGS elevation data and a QGIS workflow. The fire footprint comes from MTBS burn-severity polygons, road names from Census TIGER/Line, and storm records from the [USGS post-fire debris-flow inventory](https://doi.org/10.5066/P1R9VXC4).

The satellite layer compares AlphaEarth Foundations embeddings from different years in Google Earth Engine. The median change score inside the fire footprint rose from 0.062 in the pre-fire interval to 0.099 in the fire-year interval. Outside it, the median was 0.072 in both intervals to three decimal places. The terrain map estimates flow paths from elevation, and the satellite colors describe landscape change.

The AlphaEarth Foundations Satellite Embedding [dataset](https://developers.google.com/earth-engine/datasets/catalog/GOOGLE_SATELLITE_EMBEDDING_V1_ANNUAL) is produced by Google and Google DeepMind. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Open in QGIS

Clone the repo or extract the full download so the projects can find their layers.

- Open [Flagstaff_Drainage.qgz](results/terrain/30m/Flagstaff_Drainage.qgz) for the terrain, drainage lines, and outlet catchments. Turn on **30 m vs 60 m · catchment disagreement** to see which cells each grid includes. The [comparison table](results/terrain/grid_compare/grid_comparison.csv) gives the acreage and overlap by outlet.
- Open [Flagstaff_Observations.qgz](results/observations/Flagstaff_Observations.qgz) for burn severity and storm sites. Enable **Recorded storm responses** or **AlphaEarth satellite change · 2018–2020** in the Layers panel. For the two one-year intervals, drag the [annual comparison GeoTIFF](results/satellite/flagstaff_alphaearth_annual_checks.tif) into QGIS. Band 1 covers 2017–2018 and band 2 covers 2018–2019.
- The [outlet coordinates](inputs/sites.csv) list the published locations used in the terrain analysis.

Original inputs are available from [USGS 3DEP](https://rockyweb.usgs.gov/vdelivery/Datasets/Staged/Elevation/1/TIFF/current/n36w112/USGS_1_n36w112.tif), the [Museum Fire burn severity service](https://services3.arcgis.com/Y4YeIv0GAyScbV5B/ArcGIS/rest/services/Museum_Fire_Burn_Severity_Map/FeatureServer), and the [Census TIGER/Line roads archive](https://www2.census.gov/geo/tiger/TIGER2025/ROADS/tl_2025_04005_roads.zip).
