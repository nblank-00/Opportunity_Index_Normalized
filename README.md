# Central Valley Opportunity Index

**Author:** Noah Blank
**Advisor:** Samuel Markolf
**Affiliation:** University of California, Merced | Environmental Systems, Environmental Engineering

## Overview

The Opportunity Index (OI) was developed to identify census tracts across California’s San Joaquin Valley where urban greening interventions may provide greater opportunities to address environmental hazards and social vulnerabilities. Given that exposure to extreme heat and air pollution varies across the region, the index considers four dimensions of vulnerability to determine where these conditions overlap. Stockton and San Joaquin County serve as areas of focused analysis. The final number of census tracts should be confirmed using the San Joaquin Valley study boundary.

Higher OI scores indicate greater relative priority for urban greening interventions. Although the index identifies areas of greater need, it does not necessarily indicate how much cooling an intervention would provide or whether an intervention is feasible at a particular location.

## Index structure

The OI consists of four thematic dimensions, each contributing 25% to the overall index. Given that the number of indicators varies across the four themes, indicators are averaged within their respective themes before calculating the OI.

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

1. Select census tracts within the San Joaquin Valley study boundary and harmonize census tract identifiers across input datasets. Preserve GEOIDs as character strings.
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

Document whether normalization bounds were calculated using only San Joaquin Valley tracts or inherited from a broader input dataset. These approaches may produce different scores. Missing data treatment and constant indicator handling must also be documented in the final workflow.

## Sensitivity analysis

The sensitivity analysis was conducted to determine how changes in theme weights and indicator selection affect OI scores and the relative rankings of census tracts across the San Joaquin Valley.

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

Although the OI identifies relative priorities for urban greening across the San Joaquin Valley, the results are dependent on the indicators selected, the normalization method and the weights assigned to each theme. For example, indicators that are strongly correlated may capture similar aspects of vulnerability. Given that the analysis was conducted at the census tract level, it is also difficult to determine how these conditions vary within individual neighborhoods. Local conditions such as water availability, maintenance requirements, available planting space and community priorities should be considered before selecting an intervention.

## Citation and acknowledgments

The index builds on an opportunity assessment framework associated with Lawrence Livermore National Laboratory (Pett-Ridge, 2023). Add the verified full reference, manuscript citation, funding acknowledgments and dataset citations before public release.

## Contact

Contact: nblank@ucmerced.edu

