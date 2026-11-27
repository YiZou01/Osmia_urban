# Osmia analysis

## Summary

Data and analysis code for “Pollen acquisition and reproductive performance of the solitary bee (Osmia excavata) in urban green spaces along an urbanisation gradient” by Zou et al.

## Details

1. **`nesting_observations.csv`** contains nesting observations and collected pollen richness for each site and sampling round in Suzhou, China, during 2023–2025.

   - `sample_id`: Unique identifier for each site × sampling-round combination.
   - `Code`: Study site identifier.
   - `round_id`: Sampling round, combining year and sampling month.
   - `habitat_type`: Urban green space type: urban park, naturalised wetland or urban agriculture.
   - `Total_tubes`: Total number of nesting tubes assessed.
   - `Soil_occupied`: Number of nesting tubes containing soil material, used to calculate nest initiation.
   - `Pollen_occupied`: Number of nesting tubes containing pollen provisions.
   - `Pollen_balls`: Number of pollen provisions.
   - `Brood_cells`: Brood cell count used in the reproductive analyses; this does not represent the number of offspring surviving to emergence.
   - `detected_species`: Number of pollen taxa detected at species level following taxonomic verification, used as collected pollen species richness.

   Nest initiation was calculated as `Soil_occupied / Total_tubes`, and cells per nest as `Brood_cells / Soil_occupied`.

2. **`pollen_taxa.csv`** contains taxonomic assignments and relative sequencing read abundances from pollen DNA metabarcoding. Each row represents a taxon within a sample.

   - `sample_id`: Sample identifier matching `nesting_observations.csv`.
   - `Code`: Study site identifier.
   - `round_id`: Sampling round, combining year and sampling month.
   - `Species`: Species-level taxonomic assignment.
   - `Genus`: Genus label retained from the original taxonomic data.
   - `growth_form`: Growth-form classification, including woody plants (`Wood`) and herbaceous plants (`Herb`); other labels identify non-plant or unidentified records.
   - `relative_abundance`: Proportion of sequencing reads assigned to the taxon within the sample.
   - `presence`: Geographic screening flag used during taxonomic verification; `N` identifies taxa flagged as not recorded in China.

3. **`site_environment.csv`** contains urban green space classifications and environmental variables for the 28 study sites.

   - `Code`: Study site identifier matching the other datasets.
   - `longitude`: Site longitude in decimal degrees east.
   - `latitude`: Site latitude in decimal degrees north.
   - `habitat_type`: Urban green space type.
   - `built_up_model_600m`, `built_up_model_1000m`: Built-up cover values used in the analyses.
   - `greenspace_model_600m`, `greenspace_model_1000m`: Green-space cover values used in the analyses.
   - `cropland_model_600m`, `cropland_model_1000m`: Cropland cover values used in the analyses.
   - `trees_600m`, `trees_1000m`: Tree cover.
   - `shrubland_600m`, `shrubland_1000m`: Shrubland cover.
   - `grassland_600m`, `grassland_1000m`: Grassland cover.
   - `barren_sparse_600m`, `barren_sparse_1000m`: Barren or sparsely vegetated cover.
   - `open_water_600m`, `open_water_1000m`: Open-water cover.
   - `herbaceous_wetland_600m`, `herbaceous_wetland_1000m`: Herbaceous wetland cover.
   - `population_density_600m`, `population_density_1000m`: Mean WorldPop population raster values within each buffer.
   - `nightlight_600m`, `nightlight_1000m`: Mean nighttime light radiance within each buffer, in nW/cm²/sr.
   - `built_up_plot_1000m`: Built-up cover used in the landscape composition plot.
   - `cropland_plot_1000m`: Cropland cover used in the landscape composition plot.

   Suffixes `_600m` and `_1000m` indicate buffer radii around each study site. Land-cover values are proportions (0–1), rather than percentages. Columns containing `_model_` and `_plot_` retain the respective values used for analysis and visualisation.

`NA` indicates missing or unavailable data.
