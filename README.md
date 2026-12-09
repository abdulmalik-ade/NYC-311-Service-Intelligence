# NYC 311 Operational Intelligence Analysis

An end-to-end data engineering and analytics project investigating New York City's municipal service delivery pipeline. Using Python, Pandas, and direct Socrata Open Data API (SODA) ingestion, this analysis evaluates agency response times, service request workloads, spatial hotspots, and hourly demand dynamics to recommend actionable, data-driven operational strategies.

## Project Overview

New York City's 311 service serves as the primary channel for citizens to report non-emergency municipal issues. This investigation moves beyond descriptive charts to uncover underlying service bottlenecks and workload-to-performance correlations across municipal departments.

## Core Business Questions

- **Workload & Demand:** Which agencies and complaint types dominate the city's operational load?
- **Temporal Dynamics:** When do service requests spike, and how should staffing shifts adapt?
- **Resolution Efficiency:** Which agencies resolve tickets fastest, and does higher volume cause operational drag (congestion)?
- **Geographic Hotspots:** Which boroughs display disproportionate service needs?

## Key Analytical Insights
![Customer Experience Dashboard](Volume%20of%20311%20Service%20Requests%20by%20Borough.png)


- **Workload Dominance:** The NYPD handles **82.4%** of all service tickets, driven primarily by Illegal Parking (**26.8%**) and Residential Noise (**21.6%**).
- **Midnight Surge:** Ticket intake peaks sharply at **Midnight (Hour 0)**, highlighting a heavy nighttime operational load that overlaps closely with noise complaints.
- **High-Volume Prioritization Efficiency:** A negative correlation (**-0.305**) exists between complaint category volume and median resolution time. High-frequency complaints are resolved faster (median **~34 minutes**) through specialized workflows, while rarer categories experience administrative lag.
- **Geographic Density:** **Queens (32.8%)** and **Brooklyn (27.0%)** account for nearly **60%** of all citywide public service demand.

  
![Top 10 NYC 311 Complaint Types](<Top 10 NYC 311 Complaint Types.png>)
## Technology Stack & Libraries

- **Language:** Python 3
- **Data Ingestion:** Socrata Open Data API (SODA) via `requests`
- **Data Wrangling:** `pandas` and `numpy` (datetime coercion, null handling, resolution-time delta calculations)
- **Visualizations:** `seaborn` and `matplotlib` (distribution boxplots, temporal trend lines, categorical comparisons)

## Implementation & Notebook Structure

1. **Direct API Connection & Sampling:** Connecting to the live NYC Socrata endpoint and establishing a reliable sampling stream.
2. **Data Understanding & Attribute Selection:** Curating key spatial-temporal columns for analysis.
3. **Data Quality Analysis:** Programmatic datetime conversion, tracking null counts (~74.2% open ticket rate), and validating spatial completeness.
4. **Metric Calculation:** Engineering custom resolution metrics (time-to-close in hours).
5. **Exploratory & Deeper Analysis:** Grouping, aggregation, statistical correlation calculations, and time-of-day profiling.
6. **Visual Deliverables:** Horizontal bar charts, temporal trend lines, and boxplots of agency speed distributions.
7. **Executive Strategy & Actionable Recommendations:** Outlining public-sector operational proposals backed by empirical evidence.
