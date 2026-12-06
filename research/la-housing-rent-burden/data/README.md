# Data

Raw data is not committed here. To reproduce the analysis:

- **LAHD affordable housing projects:** download the project list from the Los Angeles Housing Department and save it as `lahd_projects.csv`. The notebook expects the columns `SITE UNITS`, `SITE LATITUDE`, and `SITE LONGITUDE`.
- **Census tract IDs for the City of Los Angeles:** a one-column CSV named with `city_tract_geoids` in the filename, with a column called `GEOID` holding 11-digit tract IDs.
- **ACS 5-year estimates (2020 to 2024):** pulled directly from the Census Bureau API inside the notebook. You need your own free API key from the Census Bureau, saved as a Colab secret named `census_api_key`.
- **TIGER/Line 2024 tract boundaries for California:** downloaded automatically from the Census Bureau by the notebook.
- **Final notebook cache:** the final notebook saves Census API responses in an `acs_cache` folder the first time it runs, so it can be rerun without an API key if that folder is present.
