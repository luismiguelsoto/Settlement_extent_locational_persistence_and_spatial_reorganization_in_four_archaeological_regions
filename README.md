Settlement extent, locational persistence, and spatial reorganization in four archaeological regions (under review)
--------------------------------------------------------------

This repository contains the data and code for a comparative analysis of locational persistence and spatial reorganization in four regional archaeological survey records. It describes how recorded settlement extent, local aggregation, and regional dispersion changed across three successive horizons, how much of each earlier footprint recurred, and how far change moved from it. The analysis combines exact vector overlay, directional proximity, balanced optimal transport, a center-free index of regional dispersion, and recurrence across three horizons. The protocol is applied to the Río Frío basin (Sierra Nevada de Santa Marta, Colombia), the middle Nepeña Valley (Peru), the Szeghalom region (Hungary), and the Taojiahu-Xiaocheng region of the Jianghan Plain (China).

Repository Structure:
----------------------------------
1. RData:
   - Contains the 16 spatial layers as R data files, with three period layers and one survey boundary for each region in projected UTM coordinates:
     • Río Frío (EPSG 32618): NEGUANJE_POLYGONS_SITES.RData, BURITACA_POLYGONS_SITES.RData, TAIRONA_POLYGONS_SITES.RData, POLYGON_SURVEY_RIO_FRIO.RData
     • Nepeña (EPSG 32717): NEPENA_PERIOD_I_POLYGONS_SITES.RData, NEPENA_PERIOD_II_POLYGONS_SITES.RData, NEPENA_PERIOD_III_POLYGONS_SITES.RData, POLYGON_SURVEY_NEPENA.RData
     • Szeghalom (EPSG 32634): SZEGHALOM_BODROGKERESZTUR_POLYGONS_SITES.RData, SZEGHALOM_BOLERAZ_BADEN_POLYGONS_SITES.RData, SZEGHALOM_EARLY_BRONZE_AGE_POLYGONS_SITES.RData, POLYGON_SURVEY_SZEGHALOM.RData
     • Jianghan (EPSG 32649): JIANGHAN_YOUZILING_POLYGONS_SITES.RData, JIANGHAN_QUJIALING_POLYGONS_SITES.RData, JIANGHAN_SHIJIAHE_POLYGONS_SITES.RData, POLYGON_SURVEY_JIANGHAN.RData
     • Info.txt

2. R Code Files:
   - The R Markdown notebook (HSSC_COMPARATIVE_SETTLEMENT_SYSTEMS_V13.Rmd) contains the code to:
     a) Load required packages.
     b) Download the RData files directly from GitHub.
     c) Validate and harmonize the layers, and compute recorded extent, local aggregation, regional dispersion, exact overlay, directional proximity, optimal transport, and recurrence.
     d) Generate the figures and tables as presented in the manuscript.

Software and Key Package Versions:
----------------------------------
- R version: [R 4.6.1]
- Spatial libraries: GEOS 3.14.1, GDAL 3.12.1, PROJ 9.7.1
- Key R packages used in this project include (with version numbers):
    •  dplyr: version 1.2.1
    •  exactextractr: version 0.10.1
    •  future: version 1.75.0
    •  future.apply: version 1.20.2
    •  ggplot2: version 4.0.3
    •  ggrepel: version 0.9.8
    •  ggspatial: version 1.1.11
    •  kableExtra: version 1.4.1
    •  knitr: version 1.52
    •  patchwork: version 1.3.2
    •  ps: version 1.9.3
    •  rnaturalearthdata: version 1.0.0
    •  scales: version 1.4.0
    •  sf: version 1.1.3
    •  terra: version 1.9-50
    •  tidyr: version 1.3.2
    •  transport: version 0.15-4

Getting Started:
----------------------------------
1. Clone or download this repository.
2. Open the R Markdown notebook (HSSC_COMPARATIVE_SETTLEMENT_SYSTEMS_V13.Rmd) in RStudio.
3. Ensure that you have an active Internet connection; the code downloads the RData files directly from GitHub. To work offline, set the environment variable HSSC_DATA_DIR to a local copy of the RData folder before running the notebook.
4. Knit the notebook, or run it from top to bottom, to reproduce the analysis and generate all figures and tables as presented in the manuscript. The number of parallel workers and the memory reserve can be adjusted in the params section of the YAML header, and rendering to PDF requires a LaTeX distribution such as TinyTeX.
5. For any issues, consult the comments in the code or contact the corresponding author.

Manuscript Summary:
----------------------------------
Early complex societies followed diverse paths of regional integration, yet their survey records are often summarized by the area occupied in each period. Such totals cannot show whether settlement grew around established locations or appeared in new ones. This article compares four regional sequences, from Río Frío in Colombia, Nepeña in Peru, Szeghalom in Hungary, and Jianghan in China, each represented by three successive horizons. Recorded extent, local aggregation, and a center-free index of dispersion describe each horizon, while exact overlay, directional proximity, and optimal transport measure how much of each footprint recurred and how far change moved from it. All four sequences ended with larger recorded footprints, but reached that outcome in different ways. Nepeña changed mainly at the margins of recurrent surfaces, Río Frío expanded around earlier ones, Szeghalom replaced nearly all surfaces with new ones kilometers away, and Jianghan first incorporated earlier surfaces and then shifted to nearby and more distant locations. Extent, aggregation, and dispersion did not change in step, and the retention of earlier surfaces during expansion ranged from none to nearly complete. Net growth therefore concealed distinct combinations of locational persistence and spatial reorganization, offering an additional axis for comparing early complex societies.

For questions or further information, please contact: lms313@pitt.edu
