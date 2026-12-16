# Toronto-Collisions-4GA3

Traffic collisions, neighbourhood characteristics and spatial pattern in Toronto (ENVSOCTY 4GA3 final project).

## Files

- `collisions_analysis_simple.Rmd`: all the analysis code (point patterns, rates, Moran's I, regression and spatial error models). Section 7 at the end is a plain-language summary for the team.
- `final_report.Rmd`: the final report. It runs `collisions_analysis_simple.Rmd` and uses its results, so changes to the analysis show up in the report when it is knitted.
- `toronto_collisions_analysis.Rmd`: the older, longer version of the analysis. It is no longer used by the report.
- `data/`: the input data (see below).

## Getting the data

The census profiles and neighbourhood boundaries are small and are included in `data/`:

- `nbhd_2021_census_profile_full_158model.xlsx`: City of Toronto, 2021 Census neighbourhood profiles (https://open.toronto.ca/dataset/neighbourhood-profiles/)
- `toronto_neighbourhoods.geojson`: City of Toronto, 158 neighbourhoods (https://open.toronto.ca/dataset/neighbourhoods/)

The collision file is about 160 MB, which is too large for GitHub, a .zip submission or email, so it is not included. To get it:

1. Go to the Toronto Police Service "Traffic Collisions (Open Data)" page: https://data.tps.ca/datasets/bc4c72a793014a55a674984ef175a6f3
2. Choose **Download** and download the full dataset as a **CSV** file.
3. Save it in the `data/` folder. Do not rename it: the code uses any file whose name starts with `Traffic_Collisions` and ends in `.csv` (for example `Traffic_Collisions_Open_Data_8128730402587031536.csv`).

If the file is missing, the analysis stops with a message pointing back to this README.

The portal is updated over time, so a newer download may include more recent collisions and give slightly different numbers. The report used the version downloaded in December 2026 (collisions from 2014 to 2026).

## Running the analysis

1. Open `4GA3 - Report.Rproj` in RStudio.
2. Install the packages if needed:

   ```r
   install.packages(c("tidyverse", "sf", "spatstat", "spdep", "spatialreg", "readxl",
                      "car", "lmtest", "stargazer", "patchwork", "rmarkdown"))
   ```

3. Knit `final_report.Rmd` (or `collisions_analysis_simple.Rmd` to see all the code and output). A LaTeX installation such as TinyTeX is needed for PDF output.
