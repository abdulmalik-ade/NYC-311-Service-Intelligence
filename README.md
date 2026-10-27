NYC 311 Operational Intelligence Analysis
An end-to-end data engineering and analytics project investigating New York City's municipal service delivery pipeline. Using Python, Pandas, and direct Socrata Open Data API (SODA) ingestion, this portfolio-grade analysis evaluates agency response times, service request workloads, spatial hotspots, and hourly demand dynamics to recommend actionable, data-driven operational strategies.

ℹ  Project Overview
New York City's 311 service serves as the primary channel for citizens to report non-emergency municipal issues. This investigation moves beyond simple charts to uncover underlying service bottlenecks and workload-to-performance correlations across departments.

☑  Core Business Questions
Workload & Demand: Which agencies and complaint types dominate the city's operational load?
Temporal Dynamics: When do service requests spike, and how should staffing shifts adapt?
Resolution Efficiency: Which agencies resolve tickets fastest, and does higher volume cause operational drag (congestion)?
Geographic Hotspots: Which boroughs display disproportionate service needs?
ሄ  Key Analytical Insights
Workload Dominance: The NYPD handles the vast majority (82.4%) of all service tickets, primarily driven by Illegal Parking (26.8%) and Residential Noise (21.6%).
Midnight Surge: Ticket intake peaks dramatically at Midnight (Hour 0), highlighting a high nighttime operational load that overlaps heavily with noise complaint categories.
High-Volume Prioritization Efficiency: A negative correlation of -0.305 was identified between complaint category volume and median resolution time. This proves that high-frequency complaints are addressed faster (median ~34 mins) via specialized workflows, while rare categories suffer from administrative lag.
Geographic Density: Queens (32.8%) and Brooklyn (27.0%) make up nearly 60% of all public service demands.
⚙  Technology Stack & Libraries
Language: Python 3
Data Ingestion: Socrata Open Data API (SODA) via the requests library
Data Wrangling: Pandas & NumPy (coercing datetimes, handling missing data, calculating delta hours)
Visualizations: Seaborn & Matplotlib (distribution boxplots, line-trends, categorical comparisons)
ኀ  Implementation & Notebook Structure
Direct API Connection & Sampling: Connecting directly to the live NYC Socrata endpoint and establishing a secure sampling stream.
Data Understanding & Attribute Selection: Curating key spatial-temporal columns for analysis.
Data Quality Analysis: Programmatic datetime conversion, tracking null counts (~74.2% open ticket rate), and validating spatial completeness.
Metric Calculation: Building custom resolution metrics (time-to-close in hours).
Exploratory & Deeper Analysis: Grouping, aggregation, statistical correlation calculations, and time-of-day profiling.
Visual Deliverables: Horizontal bar charts, temporal trend lines, and boxplots of agency speed distributions.
Executive Strategy & Actionable Recommendations: Outlining public-sector proposals based on empirical evidence.
