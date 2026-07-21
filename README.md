# Netflix Global Library Analysis & Strategy Insights
**An End-to-End Advanced Data Cleaning, Exploration, and Protfolio Presentation**
**Program:** AnalystLab Africa Data Analytics Track

---

## Project Overview
This repository contains a comprehensive data analytics casestudy targetting Netflix's global content distribution patterns, runtime optimization matrices, and multi-year production shifts.
This primary business objectives wa to engineer a robust data cleaning pipeline using  **Python and Pandas**, process raw text anomalies into clean, structured data inputs, and extract high-value visual trends to assists stakeholders in capital deployment and subscriber retention planning.

---

## The Technical Problem & Data Cleaning Pipeline
 The  raw dataset contained servre formatting anomalies that regularly break analytics queries. The bult-in pipeline data transformation across four core stages:
   1. **Geographic List Tokenization:** The 'country' column packed multiple data locations into dense, comma-separated lists (e,g., "United States, India, South Korea"). The script isolates each location using string tokenization ('.str.split(",")') and reshapes the dataset ('.explode()') into individualized observations.
   2. **Director Name Structural Inversion:** Text enries formatted as "Lastname, Firstname" (e.g., "Johnson, Kirsten") were structurally cleaned using text order reversal functions.   This preserves full names in reading order rather than incorrectly splitting them into separate entries.
   3. **Mixed-Metrice Isolation:** The 'duration' column bundled movie lenghts ("90 min") and television lengths ("3 seasons") together as un-mathable strings. A regular expression engine ('.str.extrcat(r"(\d+)")') strips the trailing metric qualifiers and maps them into independent columns based on core content taxonomy.
   4. **Data Type Coercion:** Messy entries in temporal columns were parsed using 'pd.to_numeric(..., errors='coerce')' to gracefully drop invalid values and enforce integer types for high-accuracy timeline charting.

---

## Visual Analytics & Executive Presentations

### 1. Distribution of Movie Runtimes ('movie_duration_histogram.png')
  * **Evaluation**: The catalog exhibits a strict, beautifully normal Gaussian bell curve centering perfectly on the **90-110 minutes** sweet spot. Runtimes aggressively below 70 minutes or beyond 140 minutes.
  * **Business Value**: This structural configuration optimizies audience attention span and completion metrics. It creates standard, reliable templates for production planning budgets and establishes uniform, non-intrusive break points for ad-supported membership tiers.
 
 ### 2. Regional Concentration Hubs ('top_countries_bar_chart.png')
   * **Evaluation**: Global catalog volume is anchored by an extreme concentration hub in the United States and India, followed closely by roust secondary clusters in South Korea, the United Kingdom, Spain, and Japan.
   * **Business Value**: Fianaced local orgainals in secondary hubs (such as South Korea dramas) yield lower overall cost-per-hour benchmarks compared to Hollyhood features, ye unlock massive global crossover viewship while effortlessly satisfying local regulatory content streaming quotas.

### 3. Temporal Shifts: Movies vs. Episodic TV Series ('reease_trends_time_series.png')
   * **Evaluation**: The timeline uncovers an inflection point around 2015. Film library volume began to level off, while multi-episode TV Series entered an aggressive, multi-year upward trajectory.
   *  **Business Value**: Episodic titles systematically drive superor Subscriber Lifetime Value (LTV) and combat churn. Multi-episode arcs conert media ingestion into a multiweek habit rather than a single-evening session, making series extention a far more capital-efficient method to anchor the active user base.

---
## Repository Contents
   * 'Netflix_Analysis.ipynb' - The fully interactive, cell-by-cell Jupyter Notebook complete with documentation.
   * 'top_countries_bar_chart.png' - Visual breakdown of the top 10 marker footprints.
   * 'movie_duration_histogram.png' - Bell curve plot of standalone media runtimes.
   * 'release_trends_time_series.png' - Historical line chart capturing the portfolio shift to episodic content.
 
     ## Technical Requiremnts
     To reproduce these charts locally, install the following core packages:
     '''bash
     pip install pandas numpy matplotlib seaborn openpyxl
     '''
