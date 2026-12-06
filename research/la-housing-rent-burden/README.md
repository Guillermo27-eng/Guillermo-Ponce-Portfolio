# Is Affordable Housing Where the Rent Burden Is?

*USC Price School of Public Policy, PPD 430 Urban Informatics · Research project*

## The question
Where are affordable housing developments built in the City of Los Angeles, and do the neighborhoods that have them look different on rent burden? The project started from a simple gap: low-income, rent-burdened households are everywhere, but the City's affordable housing sites are not.

## What the analysis does
The analysis joins three datasets at the census tract level and tests the pattern with Python, with the Census Bureau API supplying every tract-level measure of rent burden and neighborhood conditions.

| Stage | Tool | Output |
|---|---|---|
| Clean | pandas | The Los Angeles Housing Department (LAHD) project list with duplicates removed: 615 sites and 34,059 affordable units |
| Map and join | geopandas | Every site placed inside a census tract, checked so nothing fell outside, with units and site counts summed per tract |
| Pull Census data | Census Bureau API, requests, pandas | Live pulls from the 2020 to 2024 American Community Survey 5-year API for every tract in Los Angeles County: rent burden, median household income, renter share, median gross rent, and median home value |
| Model | statsmodels | A multiple regression of rent burden on income, renter share, and LAHD units across 1,091 tracts |

Rent burden is the share of renter households paying 30% or more of their income toward rent. The full workflow is in the [final notebook](notebooks/lahd_site_presence_final.ipynb), and [data/README.md](data/README.md) explains where each dataset comes from.

## The Census API pipeline
All neighborhood measures come straight from the Census Bureau's ACS 5-year API, not from downloaded spreadsheets, so the analysis can be rerun or extended to new tracts and years.

- **Requests by tract.** Each call asks the API for every census tract in Los Angeles County (state 06, county 037) and keeps the 1,121 tracts inside the City.
- **Variables.** Rent burden is built from the gross rent as a share of income table (B25070), income from B19013, renter share from the tenure table (B25003), median gross rent from B25064, and median home value from B25077.
- **Cleaning.** Tract IDs are rebuilt from the state, county, and tract codes so they join cleanly to the site data, and the Census's negative placeholder codes are converted to missing values instead of being treated as real numbers.
- **Rent burden.** Calculated as the share of renter households paying 30% or more of income toward rent, counting only households where rent as a share of income could be computed.
- **Reproducibility.** The API key is kept as a Colab secret, and every response is saved to a local cache so the notebook reruns without a key or repeated calls.

## Key findings
- Income and renter share both mattered. Each additional $1,000 of median household income was associated with a 0.15 percentage point lower rent-burdened share, and each additional point of renter share with a 0.17 point lower share (both p < .001).
- The number of LAHD affordable units in a tract was not significantly associated with rent burden (p = .53).
- The model as a whole was significant, F(3, 1087) = 53.33, p < .001, but it explained a modest share of the variation (R² = .128). Most of what drives rent burden is not in this model.
- These are tract-level associations. They do not show that the housing units caused rent burden to rise or fall.

## The final project model: where are the sites built?
The final paper asks the reverse question. Instead of predicting rent burden, a logistic regression predicts whether a tract has at least one LAHD site, across 1,091 City tracts (320 with a site). It controls for median household income, renter share, rent burden, and the number of renter households, checks multicollinearity with variance inflation factors, and re-runs the model with median home value in place of income as a robustness check.

- Higher-income tracts were less likely to have a site (odds ratio 0.73 per $10,000, p < .001).
- With income, renter share, and tract size held constant, higher rent burden was associated with lower odds of a site (odds ratio 0.79 per 10 points, p = .001). That result did not hold when home value replaced income (p = .58), so I treat it as suggestive.
- The model explained a modest share of the pattern (pseudo R² = .157).

The full workflow, with outputs and maps, is in the [final notebook](notebooks/lahd_site_presence_final.ipynb).

## Tools
Python · Census Bureau API · pandas · geopandas · statsmodels · Google Colab

## Focus areas
Urban informatics · affordable housing · rent burden · spatial analysis · Los Angeles

## Files in this folder
- [Final project notebook](notebooks/lahd_site_presence_final.ipynb) (site presence model, robustness checks, maps, and charts, with outputs)
- Data sources and setup notes

[Back to the portfolio](../../README.md)
