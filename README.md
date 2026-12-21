# Wyoming broadband gap: hot spot and cluster analysis

This project asks where Wyoming households go without a broadband subscription, and whether those places cluster.

## Data

- Census ACS 5-year estimates (2019 to 2023) for Wyoming's 160 census tracts.
- Margins of error for every estimate.
- Spatial statistics from PySAL.

## Open `broadband_gap.ipynb`

The notebook is split into 12 short sections. Each one explains what it does and why:

1. Setup and settings
2. Download ACS estimates and margins of error (Census API, key kept outside the repo)
3. Tract boundaries and join
4. The gap, its margin of error (Census formulas) and reliability (CV > 30% flagged)
5. Spatial weights (queen contiguity, row standardized)
6. Global Moran's I
7. Local clusters: LISA and Getis-Ord Gi*
8. Spearman correlation with income, density and computer ownership
9. Summary tables
10. Save results
11. Figures
12. Interactive map

## Main results

- 10.9% of households (about 26,000) have no broadband subscription of any type.
- Clustering is weak but significant: Moran's I = 0.11, pseudo p = 0.016, 9,999 permutations.
- Six tracts are High-High clusters, and all six are also Gi* hot spots.
  - Five sit together in Platte, Converse, Niobrara and Goshen counties.
  - The sixth is a single tract in Laramie.
- The gap correlates with:
  - lower income (Spearman rho -0.46),
  - lack of a computer (rho 0.55),
  - population density, only weakly (rho -0.19).
- 107 of 159 tract estimates have a CV above 30%, and the maps flag them.

## Census API key

Set the environment variable `CENSUS_API_KEY`, or save the key in `../../../.secrets/census_key.txt`, which is outside the website folder.

Free keys: https://api.census.gov/data/key_signup.html

The raw API response is cached in `data/raw/`. That folder is ignored by git, and the key is never saved there.

## Run

```
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace broadband_gap.ipynb   # or run the cells in VS Code
```

## Outputs (`outputs/`)

- `tract_results.csv`
- `county_summary.csv`
- `lisa_summary.csv`
- `summary.json`
- Two figures
- `broadband-gap-map.html` (Folium)

## Limits

- The ACS measures *subscription*, not service availability. The FCC National Broadband Map covers availability.
- About 160 local tests means a few significant tracts are expected by chance.
