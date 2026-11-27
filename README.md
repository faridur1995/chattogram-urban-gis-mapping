# Seeing a City Before It Breaks: GIS Maps of Chattogram

> ArcGIS is not just about making maps. It is about seeing a city before it breaks.

A set of four thematic maps of Chattogram, Bangladesh, made to show how GIS turns satellite imagery and terrain data into planning decisions. The maps were shared as a carousel post on LinkedIn. This repository is the written summary of that work. It does not contain the map files or the underlying raster data.

## The four maps

| # | Map | What it shows |
| --- | --- | --- |
| 1 | **Land Use / Land Cover Change, 2000-2025** | Five classes (urban built-up, vegetation, agriculture, water bodies, bare land) for Chattogram District, with a change summary for 2000 to 2025 |
| 2 | **Flood Susceptibility Map** | Areas of the city ranked by flood susceptibility |
| 3 | **Urban Expansion and Population Density** | How the built-up area and population density radiate from the port and urban core |
| 4 | **Hill Settlements, Slope and Terrain** | Settlements on the eastern hills, shown against slope and terrain |

## Map 1: Land use / land cover change

The land cover map, as labelled on the graphic:

- **Data sources:** Landsat 7 (2000) and Landsat 8/9 (2025), downloaded from USGS Earth Explorer
- **Classification:** Random Forest land use / land cover (LULC) classification at 30 m resolution
- **Projection:** WGS 1984 UTM Zone 46N (EPSG:32646)
- **Scale:** 1:250,000
- **Layout:** ArcGIS Pro style

The change summary on the graphic describes the overall direction of change from 2000 to 2025: built-up land expanding around the port and urban core, and vegetation, agriculture and water bodies losing area. The exact figures are on the published graphic and are not repeated here, because the classification outputs are not included in this repository.

## Techniques

- Satellite image classification (Random Forest)
- Digital elevation model (DEM) and slope analysis
- Overlay analysis for susceptibility mapping
- Cartographic layout: legend, scale bar, north arrow, location map and data-source note

## Why it matters

Maps turn data into decisions, and good decisions protect people.

- A **flood-risk map** can help a family avoid building in the wrong place
- A **land-use map** can help protect farmland and green space
- A **housing-density map** can show where low-income workers actually live, and where affordable housing is needed most
- A **slope map** can make hill settlements safer

## Status and limits

The maps are for planning and research illustration. They are a communication product, not a peer-reviewed study, and no accuracy assessment is included in this repository. Any use of the numbers should be checked against the original classification output first.

## Author

Faridur Rahman, Urban and Regional Planner (CUET). Research and writing portfolio: [sites.google.com/view/faridur-rahman-research](https://sites.google.com/view/faridur-rahman-research)

Prepared by Faridur Rahman
