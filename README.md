# Digital Elevation Model and Hillshade Model with Network Dataset Overlay

**Location:** Jefferson County, Alabama  
**Version:** 1.0

## Overview

This interactive dashboard was developed using **QGIS2Web** to visualize terrain and transportation-related datasets across Birmingham and Jefferson County, Alabama.

The dashboard combines digital elevation models (DEM), hillshade rasters, roadway networks, and administrative boundaries to support terrain visualization, spatial analysis, and mapping applications.

The package includes downloadable raster and vector datasets used in the dashboard, along with processed datasets prepared for visualization and further analysis.


## Project Attribution

This dashboard and associated datasets were developed as part of the **B-Open Project**, a research initiative at the School of Engineering, University of Alabama at Birmingham (UAB). The work was developed by the research teams of Dr. Avinash Unnikrishnan and Dr. Moiz Usmani.


## Contents

```
index.html              Main interactive dashboard
data/                   Spatial data files used by the dashboard
dataset/                Processed datasets and downloadable data products
css/                    Stylesheets
js/                     JavaScript files
legend/                 Map legend resources
webfonts/               Font resources used by the dashboard
documentation/          Detailed methodology, workflow, and dataset documentation
README.md               This file
```


## Opening the Dashboard

Open the file:

```
index.html
```

using a modern web browser such as:

- Google Chrome
- Microsoft Edge
- Mozilla Firefox

If the dashboard does not display correctly due to browser security restrictions, serve the project folder using a local web server (for example, VS Code Live Server).


## Dashboard Layers

The dashboard includes the following datasets and map layers:

- Digital Elevation Models (10 m and 30 m)
- Hillshade Models (10 m and 30 m)
- Road Network Dataset
- Functional Road Classification
- Birmingham City Boundary
- Jefferson County Boundary
- Administrative Boundary Layers


## Data Sources

The dashboard was prepared using publicly available datasets from the following sources:

- U.S. Geological Survey (USGS) EarthExplorer
- Birmingham Open Data Portal
- FHWA and ALDOT GIS Data
- OpenStreetMap (Overpass Turbo)
- TIGER/Line Census Geography

Complete source information, metadata, methodology, and supporting documentation are available in the accompanying `documentation/` folder.

## Processed Datasets

The processed datasets include:

- Birmingham Elevation (10 m and 30 m)
- Birmingham Hillshade (10 m and 30 m)
- Jefferson County Elevation (10 m and 30 m)
- Jefferson County Hillshade (10 m and 30 m)
- Extended Coverage Elevation (10 m and 30 m)
- Extended Coverage Hillshade (10 m and 30 m)
- Road Network Layers
- Administrative Boundary Layers

The raster datasets are provided in **GeoTIFF** format, while vector datasets are available in **GeoJSON**, **Shapefile**, and **GeoPackage** formats where applicable.


## Data Processing

Raster datasets were downloaded from the **U.S. Geological Survey (USGS) EarthExplorer** and processed to generate elevation and hillshade layers at multiple spatial resolutions.

Vector datasets representing road networks and administrative boundaries were standardized to a common coordinate reference system and integrated with the raster datasets.

Where necessary, datasets were clipped, merged, and organized into:

- Birmingham coverage
- Jefferson County coverage
- Extended regional coverage

The processed datasets were prepared for visualization within the interactive dashboard and exported in multiple GIS-compatible formats to support analysis and reproducibility.


## Documentation

For detailed information regarding:

- Data sources
- Data processing workflow
- Raster processing methodology
- Dataset specifications
- Data dictionary
- Analytical summaries

please refer to:

`documentation/` folder


## Notes

This dashboard is intended for visualization, terrain analysis, and mapping purposes.

The raster and vector datasets were processed from publicly available sources to ensure consistency and compatibility within the dashboard.

Users requiring the latest available datasets should consult the original data providers.



## Citation

If you use this dashboard, dataset, or any derived analytical products, please cite the associated research publication:

> Jha, S., Devkota, A., Seth, Y., Jabin, A., Unnikrishnan, A., & Usmani, M. (2026). *B-OPEN: Birmingham Open-access Data Repository*. Under Review: AGU GeoHealth.

Please cite the associated publication when using the datasets or analytical outputs from this project.

## Contact

For questions regarding the dashboard, datasets, methodology, or research project, please contact:

**Dr. Avinash Unnikrishnan**  
Fouad H. Fouad Endowed Professor and Chair  
Department of Civil, Construction, and Environmental Engineering  
The University of Alabama at Birmingham  

- **Website:** [http://avinashu.com/](http://avinashu.com/)
- **Email:** [aunnikri@uab.edu](mailto:aunnikri@uab.edu)
- **Phone:** 205-934-1930
