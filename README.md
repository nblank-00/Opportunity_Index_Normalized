# Central Valley Opportunity Index

**Author:** Noah Blank
**Advisor:** Samuel Markolf
**Affiliation:** University of California, Merced | Environmental Systems, Environmental Engineering

## Overview

The Opportunity Index (OI) identifies census tracts where urban greening interventions may address overlapping environmental hazards, heat exposure, health vulnerability and social vulnerability. The study covers 1,663 census tracts across California’s Central Valley, with Stockton and San Joaquin County as areas of focused analysis.

Higher OI scores indicate greater relative priority for intervention. The index measures relative need rather than the predicted cooling benefit or physical feasibility of a specific intervention.

## Index structure

The baseline index assigns equal weights (25%) to four themes. Indicators within each theme receive equal weights.

| Theme | Indicators (working grouping) |
|---|---|
| Land Use & Environmental Features | Impaired water bodies, solid waste sites and threats (SmATS), tree canopy deficit, impervious surface coverage |
| Health Vulnerability | Asthma, low birth weight, cardiovascular disease |
| Heat & Climate Exposure | Ozone, PM2.5, diesel particulate matter, traffic, maximum land surface temperature, mean land surface temperature |
| Demographic & Social Vulnerability | Linguistic isolation, poverty, housing burden, children, elderly, outdoor workers, households without vehicle access, population density, energy burden |

**Verification note:** Pesticide exposure also appears in the project’s indicator inventory but its final theme assignment is not confirmed here. Reconcile this table with the final analysis script and metadata before publication.

## Data sources

The project draws on CalEnviroScreen, American Community Survey five year estimates, tree canopy and National Land Cover Database products, the DOE Low Income Energy Affordability Data (LEAD) Tool, and remotely sensed land surface temperature data. Consult the project metadata for exact dataset versions, observation periods, units, spatial coverage and citations. These details should be verified against the final input files.

## Methodology

1. Harmonize census tract identifiers and geographic boundaries across input datasets. Preserve GEOIDs as character strings.
2. Join indicator data to the census tract geography and document missing values and exclusions.
3. Normalize indicators to a common scale from 0 to 1, orienting each so higher values represent greater priority. Tree canopy deficit is already oriented in this direction.
4. Calculate each theme score as the mean of its normalized indicators.
5. Calculate the OI as the mean of the four theme scores.
6. Rank census tracts in descending order of OI, with rank 1 representing the highest priority. Document the tie handling method used in the analysis.

For indicator j in tract i, min–max normalization is:

`z_ij = (x_ij - min(x_j)) / (max(x_j) - min(x_j))`

For theme k containing n_k indicators:

`T_ik = sum(z_ij) / n_k`

The baseline index is:

`OI_i = 0.25 × LU_i + 0.25 × HV_i + 0.25 × HE_i + 0.25 × SV_i`

Normalization bounds, missing data treatment and constant indicator handling must be documented in the final workflow.

## Sensitivity analysis

The analysis evaluates how changes in weighting and indicator composition affect OI scores and relative census tract rankings.

- Theme weighting: compare alternative theme weights against the equal weighting baseline, maintaining a total weight of 100%.
- Indicator removal: remove one indicator at a time, recalculate its theme score and retain the theme weight of 25%. This method is sensitive to the number of indicators within each theme.
- Proposed standardized weight perturbation: increase or decrease one indicator’s overall OI weight by a fixed number of percentage points and redistribute the adjustment among the remaining indicators in the same theme. Keep each theme at 25% and prevent negative weights. Test feasible magnitudes such as 1 and 2 percentage points to evaluate ranking robustness. This is a proposed extension, not a confirmed completed analysis.

Score change: `ΔOI_i = OI_i,scenario − OI_i,baseline`

Signed rank change: `ΔR_i = R_i,scenario − R_i,baseline`

Negative rank changes indicate movement toward higher priority; positive changes indicate movement toward lower priority. Absolute changes quantify magnitude without direction. With fixed normalized values and linear weight redistribution, score changes are proportional to the perturbation magnitude, whereas rank changes depend on the relative positions of all tracts.

High priority retention can be calculated as the percentage of baseline high priority tracts that remain high priority under an alternative scenario. Document the threshold or selection rule used.

## Software and reproducibility

The project uses R/RStudio for data processing, index calculation, sensitivity analysis and visualization; ArcGIS Pro for spatial analysis and mapping; and Google Earth Engine for remote sensing workflows where applicable.

R packages used in project workflows include `readxl`, `dplyr`, `tidyr`, `writexl`, `ggplot2` and `patchwork`.

Suggested repository organization (adapt to actual filenames):

```text
README.md
data/          # Input and processed indicator data
metadata/      # Indicator definitions, sources and units
scripts/       # Normalization, index and sensitivity analysis
outputs/       # Index scores, rankings and sensitivity tables
figures/       # Maps, plots and legends
```

To reproduce the analysis, obtain the input datasets, verify the metadata and paths, run preprocessing and normalization, calculate baseline scores and ranks, then run sensitivity scenarios and export results. Exact script names, software versions and execution commands should be added once the repository is finalized.

## Interpretation and limitations

The OI supports relative spatial prioritization and does not establish causal relationships or quantify the expected benefits of urban greening. Results depend on indicator selection, normalization, weighting, geographic scale and data quality. Correlated indicators may represent overlapping dimensions of vulnerability. Census tract averages can conceal variation within neighborhoods. Implementation decisions should also consider local site conditions, water availability, maintenance, community priorities and intervention feasibility.

## Citation and acknowledgments

The index builds on an opportunity assessment framework associated with Lawrence Livermore National Laboratory (Pett-Ridge, 2023). Add the verified full reference, manuscript citation, funding acknowledgments and dataset citations before public release.

## License and contact

License: Not yet specified. Review source dataset terms before redistributing inputs.

Contact: Noah Blank, University of California, Merced. Add preferred contact information before publication.
