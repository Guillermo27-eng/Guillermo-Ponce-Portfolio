# Is Affordable Housing Where the Rent Burden Is?

*USC Price School of Public Policy, PPD 430 Urban Informatics · Group project*

## The question
Where are affordable housing developments built in the City of Los Angeles, and do the neighborhoods that have them look different on rent burden? Our group started from a simple gap: low-income, rent-burdened households are everywhere, but the City's affordable housing sites are not.

## What we did
We joined three datasets at the census tract level and tested the pattern with Python.

| Stage | Tool | Output |
|---|---|---|
| Clean | pandas | The Los Angeles Housing Department (LAHD) project list with duplicates removed: 615 sites and 34,059 affordable units |
| Map and join | geopandas | Every site placed inside a census tract, checked so nothing fell outside, with units and site counts summed per tract |
| Pull Census data | Census Bureau API, pandas | Rent burden, median household income, and renter share for each tract from the 2020 to 2024 American Community Survey |
| Model | statsmodels | A multiple regression of rent burden on income, renter share, and LAHD units across 1,091 tracts |

Rent burden is the share of renter households paying 30% or more of their income toward rent. The full workflow is in the [notebook](notebooks/rent_burden_and_lahd_units_regression.ipynb), and [data/README.md](data/README.md) explains where each dataset comes from.

## Key findings
- Income and renter share both mattered. Each additional $1,000 of median household income was associated with a 0.15 percentage point lower rent-burdened share, and each additional point of renter share with a 0.17 point lower share (both p < .001).
- The number of LAHD affordable units in a tract was not significantly associated with rent burden (p = .53).
- The model as a whole was significant, F(3, 1087) = 53.33, p < .001, but it explained a modest share of the variation (R² = .128). Most of what drives rent burden is not in this model.
- These are tract-level associations. They do not show that the housing units caused rent burden to rise or fall.

## My role
I loaded and cleaned the data, joined it to census tracts with geopandas, pulled the Census variables through the API, and wrote the regression code. My teammates wrote the model setup and discussion, and ran and interpreted the regression results. In the final paper I wrote the Introduction, Background, and Discussion sections and made the maps.

## Tools
Python · pandas · geopandas · statsmodels · Census Bureau API · Google Colab

## Focus areas
Urban informatics · affordable housing · rent burden · spatial analysis · Los Angeles

## Files in this folder
- Analysis notebook (outputs cleared; see the data README to rerun it)
- Data sources and setup notes

[Back to the portfolio](../../README.md)
