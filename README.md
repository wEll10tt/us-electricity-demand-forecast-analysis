# U.S. Electricity Demand & Forecast Analysis – Graduate Capstone

How do U.S. electricity demand patterns change over time, and how closely does forecasted demand match actual demand? This project analyzes hourly EIA-930 grid data for 2022–2026 across U.S. balancing authorities and regions, using Excel for data preparation and Power BI for visualization.

**Course:** MIS581 Capstone – Business Intelligence and Data Analytics, Colorado State University Global (May 2026)

![Average forecast demand vs. actual demand by year, 2022–2026](images/avg%20forecast%20vs%20demand.png)

---

## Contents

- [Business problem](#business-problem)
- [Research questions](#research-questions)
- [Data](#data)
- [Approach](#approach)
- [Key findings](#key-findings)
- [Hypotheses](#hypotheses)
- [Limitations](#limitations)
- [Repository contents](#repository-contents)
- [Course work vs. portfolio additions](#course-work-vs-portfolio-additions)

## Business problem

Electricity can't be stored at scale, so grid operators must match supply to demand in real time. They rely on demand forecasts to schedule generation and plan power exchanges between regions. When actual demand drifts from the forecast, especially during peak periods, planning and resource allocation suffer. Public grid data is plentiful, but it has to be analyzed systematically to reveal recurring peaks and forecast gaps.

## Research questions

1. How do electricity demand patterns change over time, and how accurately does forecasted demand align with actual demand across selected balancing authorities or regions?
2. Does electricity demand vary significantly across selected time periods such as hour of day, month, or season?

## Data

- **Source:** [U.S. Energy Information Administration (EIA) Hourly Electric Grid Monitor](https://www.eia.gov/electricity/gridmonitor/about), EIA-930 Balance files. U.S. government public data.
- **Coverage:** hourly observations for balancing authorities in the contiguous United States, 2022 through 2026. **2026 is a partial year.**
- **Variables kept:** the original files have 65 variables; the analysis uses 8: Balancing Authority, Region, Data Date, Hour Number, Demand Forecast (MW), Demand (MW), Net Generation (MW) and Total Interchange (MW).

## Approach

1. **Prepare in Excel.** Combined the six-month Balance files into one working file per year, reduced each to the 8 core variables, and derived a month field from the date. Each year was kept in its own workbook to stay within Excel's row limits.
2. **Profile the data.** Counted missing values for each numeric variable and calculated descriptive statistics (count, mean, median, standard deviation, minimum, maximum) per variable and year. Missing values were excluded variable by variable rather than deleting whole rows.
3. **Compare.** Built a cross-year comparison table and PivotTables of average forecast vs. actual demand by year, month, hour and region.
4. **Visualize in Power BI.** Created the yearly, monthly, hourly and regional comparison charts.

## Key findings

**Forecast vs. actual demand by year.** Forecast and actual demand were very close in every year, but actual demand was slightly higher than the forecast each time.

| Year | Mean forecast demand (MW) | Mean actual demand (MW) | Difference (MW)* |
|---|---|---|---|
| 2022 | 8,914 | 8,920 | +6 |
| 2023 | 8,751 | 8,794 | +43 |
| 2024 | 8,913 | 9,027 | +114 |
| 2025 | 9,195 | 9,262 | +67 |
| 2026 (partial) | 9,022 | 9,155 | +133 |

*Actual minus forecast, computed from the project's descriptive comparison table (`data/yearly_descriptive_comparison.xlsx`). Averages are per balancing-authority hour.

**Seasonal pattern.** Demand was lower in spring and highest in summer, with July and August consistently among the peak months; some years also rose toward winter.

![Monthly forecast vs. actual demand, 2025](images/avg%20forecast%20vs%20demand%20by%20month%202025.png)

**Daily cycle.** Demand was lowest overnight and in the early morning, rose through the day and peaked in the late afternoon and evening. Forecasts tracked this cycle closely, with small gaps at certain hours.

![Hourly forecast vs. actual demand, 2025](images/avg%20forecast%20vs%20demand%20by%20hour%202025.png)

**Regional differences.** The ranking of regions was consistent across years: MIDA had by far the highest average demand, followed by TEX, then MIDW and SE. SW, NW and FLA were among the lowest.

![Regional forecast vs. actual demand, 2025](images/avg%20forecast%20vs%20demand%20by%20region%202025.png)

Charts for every year (2022–2026) are in [`images/`](images/).

## Hypotheses

| Hypothesis | Result |
|---|---|
| H0₁: No significant difference between forecasted and actual demand | Not supported: forecasts were close but consistently below actual demand |
| H0₂: Demand does not vary significantly across hour, month or season | Not supported: clear, repeated seasonal and daily patterns |

These conclusions rest on descriptive statistics and visual analysis rather than formal inferential tests. The paper presents them as strong evidence against the null hypotheses, not as statistical proof.

## Limitations

- **Missing values.** Demand and demand-forecast fields have more missing values than net generation and interchange in every year.
- **Unusual values.** Some records contain implausible extremes (for example, negative demand), which affect averages and standard deviations.
- **Partial 2026 data.** 2026 results are interpreted more cautiously than the full years.
- **Aggregation.** Balancing-authority and regional totals can hide local variation.
- **Observational data.** The analysis identifies patterns but can't establish causes.

Future work suggested in the paper: add temperature and extreme-weather data, analyze generation by fuel type, and apply formal statistical tests.

## Repository contents

| Path | What it is |
|---|---|
| `paper/WhitneyElliott_CapstonePaper.pdf` | Final research paper (portfolio copy) |
| `slides/WhitneyElliott_CapstoneSlides.pdf` | Final presentation slides (portfolio copy) |
| `data/2022.xlsx` … `data/2026.xlsx` | Yearly working files: core variables, missing-value counts, descriptive statistics, and hour, month and region summaries (about 45–49 MB each; 2026 about 13 MB) |
| `data/yearly_descriptive_comparison.xlsx` | Cross-year descriptive statistics, forecast vs. actual by year, and region comparison |
| `images/` | Power BI charts for each year and the descriptive comparison table |

## Course work vs. portfolio additions

- **Original course work (May–June 2026):** the research design, data preparation, analysis, Excel workbooks, Power BI charts, paper and slides.
- **Added for this portfolio (December 2026):** this README (including the difference column in the findings table, computed from the original comparison table) and PDF copies of the paper and slides with instructor details removed. The analysis and results are unchanged.

## Author

Whitney Elliott
