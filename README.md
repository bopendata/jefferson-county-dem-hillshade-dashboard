# Digital Elevation Model and Hillshade Dashboard with Network Dataset Overlay

**Location:** Birmingham and Jefferson County, Alabama; broader regional mosaic documented locally  
**Temporal coverage:** USGS source product vintages 2022 and 2024; downloaded February 14, 2026  
**Version:** 1.0  
**Live dashboard:** [Open interactive dashboard](https://bopendata.github.io/jefferson-county-dem-hillshade-dashboard/)  
**B-OPEN:** [Birmingham Open-access Data Repository](https://github.com/bopendata)

## Overview

This interactive dashboard was developed using **QGIS2Web** to visualize terrain and transportation-related datasets across Birmingham and Jefferson County, Alabama. It combines elevation and hillshade products, roadway networks and administrative boundaries to support terrain visualization, mapping and suitable spatial analysis.

The processed products have nominal source resolutions of 10 m and 30 m. Not all rendered elevation products retain quantitative elevation measurements. Use the numerical elevation sources rather than rendered image intensities for elevation calculations.

## Project Attribution

This dashboard and its associated datasets were developed as part of the **B-OPEN** project, a research initiative at the School of Engineering, University of Alabama at Birmingham (UAB), by the research teams of Dr. Avinash Unnikrishnan and Dr. Moiz Usmani.

## Repository Contents

```text
index.html       Main interactive dashboard
data/            Spatial data used by the dashboard
dataset/         Processed and downloadable data products
css/             Stylesheets
js/              JavaScript files
legend/          Map legend resources
webfonts/         Font resources
documentation/   Technical documentation
README.md        This file
```

## Opening the Dashboard

Use the [live dashboard](https://bopendata.github.io/jefferson-county-dem-hillshade-dashboard/), or download the repository and open `index.html` in a modern web browser (for example, Chrome, Edge or Firefox). If local browser restrictions prevent the map from displaying, serve the downloaded project using a local web server (for example, VS Code Live Server).

## Dashboard Layers

- Elevation and hillshade products at nominal 10 m and 30 m resolutions (availability varies by geographic extent and product)
- Road network and functional road classification
- Birmingham municipal boundary and Jefferson County boundary

## Data Sources

- [U.S. Geological Survey (USGS) EarthExplorer](https://earthexplorer.usgs.gov/) — 3DEP seamless elevation tiles downloaded independently at 1/3 arc-second (nominal 10 m) and 1 arc-second (nominal 30 m). The documented source tile identifiers are USGS_13_n34w087_20220728, USGS_13_n34w088_20240502, USGS_1_n34w087_20220728 and USGS_1_n34w088_20240502.
- [City of Birmingham GIS mapping files](https://data.birminghamal.gov/dataset/gis-mapping-files) — municipal boundaries and supporting roads.
- [FHWA functional classification guidance](https://www.fhwa.dot.gov/policyinformation/hpms/hfcccp.cfm) and ALDOT — classified roads.
- [OpenStreetMap](https://www.openstreetmap.org/) via [Overpass Turbo](https://overpass-turbo.eu/) — local roadway network.
- [U.S. Census Bureau TIGER/Line](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.html) — county geography.

The download date is distinct from the source product vintage and underlying terrain survey dates.

## Processed Datasets

| Product | Representation / appropriate use |
| --- | --- |
| Nominal 10 m rendered elevation | Four-band Byte (RGBA) visualization imagery; RGB intensities are not elevations |
| Nominal 30 m numerical elevation | Single-band Float32; quantitative elevation subject to valid coverage and NoData checks |
| Hillshade | Single-band Byte simulated illumination intensity; visualization only |
| Vector context | Road and boundary layers; inspect file-specific CRS |

Raster data are GeoTIFFs. The main processed terrain rasters use NAD83 / Alabama East (EPSG:26929); nominal 10 m and 30 m products have approximately 8.72 × 10.17 m and 26.16 × 30.52 m cells, respectively, after reprojection. The source USGS rasters are numerical elevation data; refer to the USGS product metadata for vertical units and datum.

The [downloadable raster inventory](dataset/raster/) provides terrain products for Birmingham and Jefferson County. The [vector inventory](dataset/vector/) includes GeoJSON, Shapefile or GeoPackage products where available.

The technical documentation also describes numerical 10 m source and intermediate rasters, broader regional coverage and associated hillshade products.

## Methodology Summary

USGS elevation tiles were mosaicked, clipped and reprojected in QGIS, where applicable. Birmingham and Jefferson County extents were prepared, with broader regional coverage retained in the local processing archive. Hillshade was generated in QGIS to represent simulated terrain illumination. Vector roadway and boundary layers provide geographic context.

Quality assessment included raster readability, data type, spatial alignment, value ranges, NoData and sampled comparisons with numerical USGS source data. See the technical documentation for details.

## Documentation

See the [documentation/](documentation/) folder for detailed source information, processing methodology and settings, dataset specifications, data dictionaries, quality assessment and guidance on interpretation. Refer to the documentation corresponding to the version of the data used.

## Data Interpretation and Usage

- Do not use the 10 m RGBA imagery or hillshade intensity as quantitative elevation; use numerical Float32 DEMs for terrain calculations.
- Zero-valued pixels occur in some numerical processed rasters without declared NoData. They should not automatically be interpreted as valid elevation or replaced with NoData.

- For quantitative terrain analysis, refer to the numerical source products, vertical metadata and corresponding quality assessment.

For current source information or updated datasets, consult the original data providers.

## Licensing and Reuse

The repository provides public access to B-OPEN datasets and dashboard resources. Follow applicable source-specific reuse and attribution conditions and consult the project team regarding redistribution of derived products.

Acknowledge USGS 3DEP and the relevant terrain product identifiers; consult their associated source metadata and use conditions. Retain [OpenStreetMap attribution](https://www.openstreetmap.org/copyright) for applicable vector products and check the municipal GIS, FHWA/ALDOT and Census source terms.

## Citation and Versioning

When using B-OPEN, cite the associated research manuscript and the specific dataset or software revision used, along with relevant original data providers.

<<<<<<< HEAD

## Citation

If you use this dashboard, dataset, or any derived analytical products, please cite the associated research publication:

> Jha, S., Devkota, A., Seth, Y., Jabin, A., Unnikrishnan, A., & Usmani, M. (2026). *B-OPEN: Birmingham Open-access Data Repository*. Under Review: AGU GeoHealth.

Please cite the associated publication when using the datasets or analytical outputs from this project.

## Contact

For questions regarding the dashboard, datasets, methodology, or research project, please contact:
=======
> Jha, S., Devkota, A., Seth, Y., Jabin, A., Unnikrishnan, A., & Usmani, M. (2026). *B-OPEN: Birmingham Open-access Data Repository*. Manuscript under review at AGU GeoHealth (publication status as listed in the repository citation; update when a final citation is available).

**Versioning:** For reproducible use, record the Git commit or release associated with the data and software used, and cite the archived release identifier or DOI when applicable.

## Contact

For questions regarding the dashboard, datasets, methodology or research project, please contact:
>>>>>>> c6f70bc (Update DEM hillshade documentation and README)

**Dr. Avinash Unnikrishnan**  
Fouad H. Fouad Endowed Professor and Chair  
Department of Civil, Construction, and Environmental Engineering  
<<<<<<< HEAD
The University of Alabama at Birmingham  

- **Website:** [http://avinashu.com/](http://avinashu.com/)
- **Email:** [aunnikri@uab.edu](mailto:aunnikri@uab.edu)
- **Phone:** 205-934-1930
=======
The University of Alabama at Birmingham (UAB)

- Website: [avinashu.com](https://avinashu.com/)
- Email: [aunnikri@uab.edu](mailto:aunnikri@uab.edu)
- Phone: 205-934-1930

