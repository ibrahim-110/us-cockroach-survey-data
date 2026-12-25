# Cockroaches in US homes, 2023

How many occupied US homes had signs of cockroaches in the past 12 months: the national figure, 20 metro areas, and breakdowns by tenure, home type, year built, inside water leaks and census division. Calculated from the public microdata of the 2023 American Housing Survey (US Census Bureau and HUD).

Tables with notes: [Cockroach statistics by metro, PestSorted](https://pestsorted.com/guides/cockroach-statistics-by-metro)

## Main figures

- 11.8% of occupied US homes, about 15.7 million, had signs of cockroaches.
- Of the 20 metros measured, Houston (33.3%) and New Orleans (29.7%) were highest. Seattle (2.0%) and Detroit (2.2%) were lowest.
- Renters reported signs about twice as often as owners: 17.9% against 8.5%.
- Homes with a water leak from inside reported them about twice as often as homes without one: 22.8% against 10.8%. This is an association and does not show that leaks cause cockroaches.

Metros with close percentages may not truly differ. Check the margins of error before ranking them.

## Files

| File | Rows |
|---|---|
| `data/cockroaches-in-us-homes-by-metro-2023.csv` | United States and 20 metro areas |
| `data/cockroaches-in-us-homes-by-group-2023.csv` | 21 groups of homes, national |

## Columns

| Column | Meaning |
|---|---|
| `area`, `state` | Metro area and its main state (metro file) |
| `category`, `group` | Type of breakdown and the group (group file) |
| `occupied_homes` | Weighted number of occupied homes |
| `sample` | Occupied homes interviewed |
| `any_signs_pct` | Percent with any signs in the last 12 months |
| `any_signs_homes` | Estimated homes with any signs, rounded to the nearest 1,000 |
| `weekly_or_daily_pct` | Percent that saw signs weekly or daily |
| `daily_pct` | Percent that saw signs daily |
| `*_moe` | Margin of error in percentage points, 90% confidence |

## Method

The survey asks how often a household saw signs of cockroaches inside the home in the last 12 months: daily, weekly, monthly, a few times, or not at all. Any answer other than "no signs" counts as a home with signs. Figures use the survey's own weights, and margins of error come from its 160 replicate weights.

In the group file, "Apartment building" means a building with 2 or more units and "Mobile home" includes manufactured homes. Homes of any other type (25 interviews) are left out because the sample is too small.

A metro is listed only if at least 800 occupied homes were interviewed there. Fifteen metros come from the national file. New Orleans, Cincinnati, Cleveland, Denver and Milwaukee come from the separate metropolitan file.

## Limits

- These are residents' own reports, not inspections. The survey does not record the species.
- The metro file covers 20 metros, not every US city.
- The Census Bureau and HUD have not reviewed this analysis.

## Source

- [2023 American Housing Survey Public Use File](https://www.census.gov/programs-surveys/ahs/data/2023/ahs-2023-public-use-file--puf-.html), version 1.1, US Census Bureau and HUD. Analysed December 22, 2026.

## Reuse and citation

The tables are shared under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit PestSorted with a link to the page:

> PestSorted. Cockroach statistics by metro: 2023 American Housing Survey analysis. 2026. https://pestsorted.com/guides/cockroach-statistics-by-metro

The files are also archived on Zenodo: [doi.org/10.5281/zenodo.25629933](https://doi.org/10.5281/zenodo.25629933)

## Who made this

[PestSorted](https://pestsorted.com) is a US referral service that connects callers with independent pest control companies and may be paid for calls. It is not a pest control company.
