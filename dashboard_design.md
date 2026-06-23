# Tableau Dashboard Design — Global CO2 & ESG Corporate Tracker

This document specifies the worksheets, dashboards, calculated fields, and
interactions needed to build the Tableau workbook from the three cleaned
CSVs in `data/cleaned/`. Tableau Desktop is not available in the
environment that produced this repository, so no `.twb`/`.twbx` file is
included — this spec is detailed enough to build the workbook directly,
and a static layout wireframe (`dashboard_wireframe.svg`) is included for
reference.

## Data sources to connect

1. `global_co2_emissions_cleaned.csv` — country-year emissions (5,232 rows)
2. `corporate_esg_cleaned.csv` — company-year ESG records (1,080 rows)
3. `company_country_esg_co2_merged.csv` — ESG records joined to their
   headquarters country's emissions metrics (1,080 rows)

Treat these as three separate data sources in Tableau rather than
blending live, since the merge already happened in the cleaning script.
Each dashboard pulls from whichever source matches its purpose.

## Color encoding (shared across every sheet)

Reuse the palette from the notebook so a viewer moving between the
notebook and the dashboard sees the same visual language.

**Primary brand colors**
- Dark teal `#14555A` — headline numbers, primary line/bar color where a
  single series is shown
- Gold `#C98A3E` — accent color for callouts, reference lines, highlights

**Region palette** (used on every region-colored mark)
| Region | Hex |
|---|---|
| Africa | `#C98A3E` |
| Asia | `#B6553C` |
| Europe | `#3F6B8A` |
| North America | `#2E7D52` |
| Oceania | `#8E6C9E` |
| South America | `#4F8FA6` |

**Sector palette** (used on every sector-colored mark)
| Sector | Hex |
|---|---|
| Energy | `#8C3B2E` |
| Materials | `#B5793B` |
| Industrials | `#6B7280` |
| Utilities | `#3F6B8A` |
| Consumer Discretionary | `#C98A3E` |
| Consumer Staples | `#7FA37A` |
| Health Care | `#4F8FA6` |
| Financials | `#3A5A78` |
| Information Technology | `#2E7D52` |
| Communication Services | `#8E6C9E` |
| Real Estate | `#A6745C` |

Build both as custom color palettes in Tableau's `Preferences.tps` file
(or assign manually per field) so they apply consistently across sheets
without re-picking colors each time.

**Workbook theme**: white sheet backgrounds, light gray gridlines
(`#E3E3E3`), dark gray text (`#222222`), no dark backgrounds anywhere.
Font: Tableau's default (Tableau Book/Bold) at 9-10pt for body text,
13-14pt bold for titles, consistent with the notebook's matplotlib
styling.

## Calculated fields

Create these once per data source, reused across worksheets.

**On the CO2 source**
- `CO2 YoY Change %` — `(SUM([co2]) - LOOKUP(SUM([co2]), -1)) / ABS(LOOKUP(SUM([co2]), -1))`
- `Top 10 Emitter Flag` — `RANK(SUM([co2])) <= 10` (computed per year, used
  as a filter for the top-emitter views)

**On the ESG source**
- `ESG Score` is already a precomputed column (`esg_score`), no calc needed
- `Sector Median ESG` — `WINDOW_MEDIAN(SUM([esg_score]))` for sector
  boxplot reference lines
- `Carbon Intensity Outlier` — pass through the existing
  `carbon_intensity_outlier_flag` boolean column as a filter/shape
  encoding rather than recalculating

**On the merged source**
- `Country-Sector Gap` — `[environmental_score] - WINDOW_AVG([environmental_score])`
  computed per `[headquarters_country]` partition, used to flag companies
  that outperform or underperform their host country's emissions profile

## Worksheets

### Sheet 1 — World Emissions Trend
Line chart, x = `year`, y = `SUM(co2)`. Single dark teal line, light teal
area fill underneath (matches the notebook's world trend chart). Tooltip
shows year, total Mt CO2, and YoY change %. No filters; this is the
anchor visual for the overview dashboard.

### Sheet 2 — Top 10 Emitters (Current Year)
Horizontal bar chart, y = `country` (sorted descending by `co2`), x =
`SUM(co2)`. Filter: `Top 10 Emitter Flag` = True, `year` = parameter-driven
(see Year parameter below). Color: single dark teal. Label: country's
share of global emissions (`share_global_co2`) at the end of each bar.

### Sheet 3 — Per-Capita Emissions Leaders
Horizontal bar chart, y = `country`, x = `co2_per_capita`. Filter:
`population` > 1,000,000, top 10 by `co2_per_capita`, year parameter.
Color: dark teal.

### Sheet 4 — GDP vs Emissions Scatter
Scatter plot, x = `gdp_per_capita` (log scale), y = `co2_per_capita`.
Color: `region`, using the region palette. Size: `population`. Filter:
exclude null `gdp_per_capita` (handles the GDP reporting lag — most
recent year with GDP coverage rather than the most recent emissions
year, same logic as the notebook). Tooltip: country, year, GDP/capita,
CO2/capita, region.

### Sheet 5 — Fuel Source Mix
Stacked horizontal bar, y = `country` (top 10 emitters), x = sum of
`coal_co2`, `oil_co2`, `gas_co2`, `cement_co2` as separate color
segments. Use four shades from the sector palette family (coal:
`#8C3B2E`, oil: `#B5793B`, gas: `#3F6B8A`, cement: `#6B7280`) to keep it
distinct from the region/sector palettes used elsewhere.

### Sheet 6 — Regional Emissions Comparison
Bar chart, x = `region`, y = `AVG(co2_per_capita)`. Color: region
palette. Sorted descending.

### Sheet 7 — ESG Score Distribution
Histogram, x = `esg_score` (binned, bin size 5), y = count of records.
Single dark teal bars, gold dashed reference line at the overall mean.

### Sheet 8 — ESG Score by Sector (Box Plot)
Box-and-whisker, y = `sector` (sorted by median `esg_score` descending),
x = `esg_score`. Color: sector palette.

### Sheet 9 — Pillar Scores by Sector
Grouped bar chart, y = `sector`, x = average of `environmental_score`,
`social_score`, `governance_score` (three separate bars per sector, or
use a measure-names/measure-values pivot). Use three distinct shades:
environmental (teal `#14555A`), social (gold `#C98A3E`), governance
(slate `#6B7280`) — kept separate from the sector palette since this
chart compares pillars, not sectors.

### Sheet 10 — ESG Trend Over Time
Line chart, x = `year`, y = `AVG(esg_score)`. Single dark teal line.
Tracks the gradual improvement built into the synthetic data (2018
average around 55, 2023 around 58).

### Sheet 11 — Carbon Intensity by Sector
Horizontal bar, y = `sector` (sorted descending), x = `MEDIAN(carbon_intensity_tco2e_per_musd_revenue)`.
Color: sector palette.

### Sheet 12 — Carbon Intensity vs Environmental Score
Scatter, x = `carbon_intensity_tco2e_per_musd_revenue` (log scale), y =
`environmental_score`. Color: sector palette. This is the sheet that
carries the headline finding that environmental score and carbon
intensity move in opposite directions within a sector but the
relationship is mostly explained by sector membership, not company
behavior.

### Sheet 13 — Country-Company Linkage Scatter
Scatter (on the merged source), x = `hq_country_co2_per_capita`, y =
`environmental_score`. Color: region. This sheet shows the near-zero
correlation (-0.01 in the notebook) between a company's host-country
emissions intensity and that company's own environmental score —
sector, not geography, drives company-level performance.

### Sheet 14 — Top/Bottom 10 Companies by ESG Score
Two side-by-side text tables (or a single diverging bar chart), showing
`company_name`, `sector`, `headquarters_country`, `esg_score` for the 10
highest and 10 lowest scoring companies in the latest year.

### Sheet 15 — KPI Summary Cards
Four single-value text tiles for the executive summary dashboard:
total global CO2 (latest year), YoY change %, average ESG score (latest
year), number of companies tracked. Large gold numerals, dark teal
labels, white card background, thin light-gray border.

## Dashboards

### Dashboard 1 — Executive Summary
Layout: KPI cards (Sheet 15) across the top in a four-tile row, World
Emissions Trend (Sheet 1) on the left half below, ESG Trend Over Time
(Sheet 10) on the right half below. Size: 1200x800, fixed. Purpose: a
one-screen orientation view — what's the global emissions trajectory,
what's the ESG trajectory, in one glance.

### Dashboard 2 — Global Emissions Overview
Layout: Top 10 Emitters (Sheet 2) and Per-Capita Leaders (Sheet 3) side
by side at the top, GDP vs Emissions Scatter (Sheet 4) centered below
at larger size, Fuel Source Mix (Sheet 5) and Regional Comparison
(Sheet 6) side by side at the bottom. Filters: Year parameter
(top-right, applies to all four sheets), Region multi-select filter.

### Dashboard 3 — Corporate ESG Performance
Layout: ESG Score Distribution (Sheet 7) top-left, Pillar Scores by
Sector (Sheet 9) top-right, ESG Score by Sector box plot (Sheet 8)
spanning the middle, Carbon Intensity by Sector (Sheet 11) and Carbon
Intensity vs Environmental Score (Sheet 12) side by side at the bottom.
Filters: Sector multi-select, Year parameter.

### Dashboard 4 — Country-Corporate Insights
Layout: Country-Company Linkage Scatter (Sheet 13) large, centered at
top. Top/Bottom 10 Companies table (Sheet 14) below, full width.
Filters: Region multi-select, Year parameter.

## Parameters

- **Year** — integer parameter, range 2000-2023 for emissions sheets,
  2018-2023 where ESG sheets are involved (Tableau will just show no
  data outside a source's actual range — acceptable, since the two
  datasets have different time spans by design). Drive this from a
  parameter control in the top-right corner of each dashboard, not a
  quick filter, so it can be wired to multiple sheets across data
  sources at once.
- **Sector Selector** — string parameter or a standard filter (a
  filter is simpler here since there's no cross-source action needed
  beyond what dashboard filters already provide).

## Dashboard actions

- **Filter action**: clicking a country bar on Sheet 2 (Top 10
  Emitters) filters Sheet 4 (GDP scatter) and Sheet 5 (Fuel Mix) to
  that country, on Dashboard 2.
- **Filter action**: clicking a sector bar on Sheet 11 (Carbon
  Intensity by Sector) filters Sheet 8 (ESG box plot) and Sheet 9
  (Pillar Scores) to that sector, on Dashboard 3.
- **Navigation action**: a small icon/button on Dashboard 1 (Executive
  Summary) linking to Dashboard 2 and Dashboard 3, since the summary is
  meant as a landing page.
- **Highlight action**: hovering a region in the legend on Dashboard 2
  highlights matching marks across all four sheets on that dashboard.

## Sizing and export

Build all dashboards at a fixed 1200x800 size for consistent screenshots
and PDF export. Use "Fit Width" only if the workbook will be embedded in
a responsive web page; for a portfolio screenshot or PDF, fixed sizing
keeps layout predictable.

## Notes on the underlying data

The ESG figures are synthetic and generated for this project — see
`scripts/generate_synthetic_esg_data.py` and the README for the full
disclaimer. Company names are fictional. The CO2 figures are real,
sourced from Our World in Data. Anyone rebuilding this dashboard with a
licensed ESG data feed (MSCI, Sustainalytics, LSEG) can swap the source
file without changing any of the worksheet logic above, since the
column names were chosen to be feed-agnostic (`environmental_score`,
`social_score`, `governance_score`, `esg_score`).
