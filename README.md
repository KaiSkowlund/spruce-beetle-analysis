# Satellite Detection of Spruce Beetle Mortality in the San Juan Mountains, Colorado

**Author:** Kai Skowlund | GEOG 4463 Earth Analytics, Fall 2026

**Portfolio post:** [kaiskowlund.github.io](https://kaiskowlund.github.io)

## Research Question
Can MODIS NDVI detect the spruce beetle mortality mapped by USFS aerial surveys, and does the NDVI decline appear before or after aerial detection?

## Data
- **USFS Insect and Disease Detection Survey (ADS)**, Region 2, all years: spruce beetle mortality polygons (1999–2023)
- **MODIS NDVI** (MOD13Q1, 250 m), July 2000–2025, via NASA AppEEARS
- **USFS ranger district boundaries**: Divide Ranger District, Rio Grande National Forest

## Repository Contents
- `notebooks/01-download-ndvi.ipynb`: downloads July MODIS NDVI from AppEEARS
- `notebooks/02-spruce-beetle-analysis.ipynb`: loads the ADS data, finds first-detection areas, compares NDVI to a control area, and makes the figures
- `figures/`: static figures (PNG) and interactive maps (HTML)

## How to Run
1. Set up the Earth Analytics Python environment (earthpy, geopandas >= 1.0, rioxarray, xarray, hvplot, panel, matplotlib).
2. Create a free [NASA Earthdata login](https://urs.earthdata.nasa.gov/) for AppEEARS.
3. Run `01-download-ndvi.ipynb` (AppEEARS processing can take 20–60 minutes).
4. Run `02-spruce-beetle-analysis.ipynb` (downloads ~290 MB of ADS data the first time).

All data download automatically and are cached, so re-running is fast.
