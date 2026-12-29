# Urban heat in València

What drives summer surface temperature in València, and how does it relate to green space in the city's barrios (neighbourhoods)?

Landsat 8/9 surface temperature from Google Earth Engine, a random forest in Python, and a comparison with garden space and night noise per barrio.

**Run it in Colab:** https://colab.research.google.com/github/FrenklinV/valencia-urban-heat/blob/main/valencia_heat_island.ipynb

![Garden per person and surface temperature by barrio](figures/fig5_green_vs_lst.png)

## What I found

- **Built-up land is the hottest cover.** The median surface temperature is about 2.5 °C higher than under trees (44.1 against 41.6 °C) and about 1.5 °C higher than cropland.
- **A random forest predicts surface temperature well.** R² = 0.85 and a mean error of 1.1 °C, tested on blocks of about 2 km that the model had not seen. The main predictor is NDBI, a built-up and dry-surface index.
- **Barrios with more city garden per person are cooler** (Spearman rho −0.50, 72 barrios with 3,000 residents or more). The result barely changes after taking population density out (−0.47).
- **Night noise does not follow surface temperature** (rho −0.07, p = 0.54).

## How it works

1. Median summer composite (June to August, 2022-2025, 103 Landsat 8 and 9 images) of surface temperature (LST), NDVI, NDBI and MNDWI.
2. About 3,100 random land points (water masked out) with LST and the predictors: the indices, the share of built-up and tree cover in each 100 m cell (ESA WorldCover) and elevation.
3. A random forest and a linear regression, with random and spatial-block validation. Neighbouring pixels look alike, so a random split can overestimate accuracy. With blocks, whole areas are held out together.
4. The mean LST per barrio, compared with garden area per person and the share of area with night noise of 55 dB(A) or more.

## Data

| What | Source |
|---|---|
| Surface temperature and indices | Landsat 8 and 9 Collection 2 Level 2 (USGS/NASA), through Google Earth Engine |
| Land cover | ESA WorldCover v200 (2021) |
| Elevation | SRTM (USGS) |
| Barrios, population, city gardens, night noise | Ajuntament de València open data (geoportal and Padró municipal), processed in the [València night noise project](https://github.com/FrenklinV/valencia-night-noise). Contains modified data. |

Fuente de datos: Ajuntament de València - Dades Obertes (CC BY 4.0). Data obtained in December 2026. Boundaries, population, garden area and noise values were processed and combined by me.

## How to run it

1. Open the notebook in Colab (the link above). You need a Google Earth Engine account and a Google Cloud project with Earth Engine enabled. Put the project ID in the first cell.
2. Run the cells in order. The part about barrios reads `data/barrios_valencia.geojson` from this repo, so there is nothing to upload. If you want to rebuild that file, it was exported from the night noise project with this R code:
   ```r
   library(sf)
   res <- readRDS("valencia_data.rds")$res
   st_write(st_transform(res[, c("key", "nombre", "total", "green_m2_per_person", "night55")], 4326),
            "barrios_valencia.geojson", delete_dsn = TRUE)
   ```

## Limits

- **Surface temperature is not air temperature.** LST is the temperature of the ground and roofs seen from the satellite on a clear late morning (about 10:30 local solar time). It's a median over four summers. Afternoon and night patterns can differ.
- **NDBI is not only buildings.** It also responds to dry bare soil, and València is surrounded by both irrigated and dry land. The model says that dry, sealed surfaces are hot. It doesn't say that buildings alone cause the heat.
- **The barrio results are associations.** Distance to the sea or to the Turia garden could be behind both garden space and temperature. Garden space is only the area managed by the city.
- **Small barrios are left out.** Barrios with fewer than 3,000 residents are excluded, because one park gives them extreme values per person.
- **Validation blocks are about 2 km.** Patterns at longer distances aren't tested.

## Author

Frenklin Vata
