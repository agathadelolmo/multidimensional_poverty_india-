# Multidimensional poverty and labour migration across Indian states

Spatial analysis of whether multidimensional poverty and interstate labour migration cluster geographically across Indian states, and how the two are related.

**Report (English):** [https://agathadelolmo.github.io/portfolio/projects/paper_en.pdf](https://agathadelolmo.github.io/portfolio/proyectos/paper_es.pdf)

**Report (Spanish):** [https://agathadelolmo.github.io/portfolio/proyectos/paper_es.pdf](https://agathadelolmo.github.io/portfolio/proyectos/paper_es.pdf)

## Research questions

1. Are there spatial clusters of multidimensional poverty across Indian states?
2. Are there spatial clusters of labour migration?
3. How are poverty and labour migration related across space?

## Key findings

- **Poverty is strongly clustered** (global Moran's I = 0.43, p < 0.001). LISA identifies a high-poverty cluster in the east (Bihar, Jharkhand, Uttar Pradesh, West Bengal) and a low-poverty cluster in the south (Kerala, Tamil Nadu, Karnataka).
- **Labour migration is not significantly clustered** at the global level (Moran's I = 0.08, p = 0.19), although there are local exceptions such as Mizoram (High-Low) and Haryana (Low-High).
- **Poorer states receive fewer labour migrants** (Pearson r = -0.51), consistent with migration flowing towards more developed states.

## Data

| Variable | Source | Year |
|---|---|---|
| Multidimensional poverty headcount ratio | NITI Aayog, *National Multidimensional Poverty Index: A Progress Review 2023* | 2022–23 |
| Persons who moved in for work (migrant workers) | Census of India, via data.gov.in | 2011 |
| Population by state | Census of India | 2011 |
| State boundaries | GADM level 1, via the `geodata` R package | 4.1 |

Notes:

- Ladakh is treated as part of Jammu and Kashmir, to match the data.
- Daman and Diu is excluded as an extreme outlier in the migration rate.

## Methods

- Data cleaning and joining of tabular data to state geometries (`sf`). Repeated GADM polygons are merged by state with `st_union()`.
- Queen contiguity weights, row-standardised (`spdep`, `rgeoda`).
- Global Moran's I, with analytical and permutation tests (999 simulations).
- Local Indicators of Spatial Association (LISA) to classify states as High-High, Low-Low, High-Low or Low-High clusters.
- Interactive maps with `leaflet`.

## Limitations

- Migration (2011) and poverty (2022–23) are measured in different years.
- Results show spatial association, not causation.
- With about 35 states and union territories, spatial tests have limited statistical power.

## Repository structure

```
tarea4.qmd               Quarto report: code and analysis
datafile.xls             Multidimensional poverty by state
immigration_india.csv    Labour migrants by state (Census 2011)
population_india.xlsx    Population by state (Census 2011)
```

## How to run

Requires R (4.2 or later) and Quarto.

```r
install.packages(c("tidyverse", "readxl", "sf", "geodata", "spdep", "rgeoda", "leaflet"))
```

Then render the report:

```
quarto render tarea4.qmd
```

Boundaries are downloaded from GADM the first time the report runs, so an internet connection is needed.

## Author

Ágatha del Olmo Tirado · [Portfolio](https://agathadelolmo.github.io/portfolio/) · [LinkedIn](https://www.linkedin.com/in/agathadelolmo/)
