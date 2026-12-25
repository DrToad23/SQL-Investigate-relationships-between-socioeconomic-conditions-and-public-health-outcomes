# SQL-Investigate-relationships-between-socioeconomic-conditions-and-public-health-outcomes
This project integrates county-level public health estimates from the CDC PLACES 2024 release with socioeconomic estimates from the 2023 American Community Survey (ACS) 5-year dataset. PostgreSQL is used to store and analyze the integrated data; Python automates extraction, transformation, loading, validation, and chart generation.
Research questions

1. How does county-level diabetes prevalence vary across the United States?
2. How do diabetes rates differ across county median-income quartiles?
3. Which counties have comparatively high obesity, smoking, and uninsured estimates?
4. What descriptive association exists between median household income and diabetes prevalence?
5. How do Michigan counties compare with one another?

> Important: These are observational, model-based and survey-derived estimates. Correlation does not establish causation. CDC PLACES estimates and ACS estimates have different source years and methodologies; interpret comparisons accordingly.

## Data sources

- **CDC PLACES 2024, county GIS-friendly data:** https://data.cdc.gov/500-Cities-Places/PLACES-County-Data-GIS-Friendly-Format-2024-releas/d3i6-k6z5
- **U.S. Census 2023 ACS 5-year API:** https://api.census.gov/data/2023/acs/acs5
- **ACS documentation:** https://www.census.gov/data/developers/data-sets/acs-5year.2023.html

CDC PLACES 2024 estimates are model-based county estimates using BRFSS and Census/ACS inputs. The ACS 5-year data provide county-level socioeconomic estimates. The CDC and ACS data are joined by the five-digit county FIPS code.

## Database design

- `counties`: county identifiers, geography, and population.
- `health_indicators`: CDC PLACES crude prevalence estimates.
- `socioeconomic_data`: ACS income, poverty, unemployment, and educational attainment estimates.
- `stg_cdc_places` and `stg_acs_county`: staging tables created by the Python pipeline.

## Setup

### 1. Create a PostgreSQL database

In pgAdmin 4, create a NEW database named `public_health_portfolio`. The pipeline creates the analytical tables. Use a new, empty database rather than the earlier practice database, because its table structure is different.

### 2. Install Python packages

From this repository folder:

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.venv\\Scripts\\Activate.ps1
Copy-Item .env.example .env
```

Install packages:

```bash
python -m pip install -r requirements.txt
```

### 3. Configure the database connection

Edit `.env` and enter the PostgreSQL host, port, database, username, and password. Never commit `.env` or database credentials to GitHub.

### 4. Run the data pipeline

```bash
python src/run_pipeline.py
```

The pipeline downloads CDC and Census data, cleans numeric fields, constructs five-digit county FIPS identifiers, loads staging tables, builds the analytical tables, and prints basic validation counts.

The pipeline refreshes the analytical tables each time it runs. It truncates the three analytical tables before reloading them. Do not point it at a database containing unrelated data.

### 5. Run SQL analyses in pgAdmin 4

Open the Query Tool for `public_health_portfolio`, then run:

- `sql/01_exploratory_analysis.sql`
- `sql/02_data_quality.sql`

### 6. Generate charts

```bash
python src/make_charts.py
```

Charts are saved in `results/`. Review them before committing selected outputs to GitHub.

## SQL techniques demonstrated

- Relational schema design, primary keys, and foreign keys
- Multi-table joins
- Aggregations and grouping
- Common table expressions (CTEs)
- Window functions (`RANK`, `NTILE`)
- Conditional counts and missing-value audits
- Correlation using PostgreSQL `CORR()`
- Data-quality and referential-integrity checks

## Limitations

- CDC PLACES values are model-based estimates, not direct counts of diagnosed individuals.
- ACS measures are estimates and may have margins of error; this starter project does not incorporate margins of error into inferential tests.
- CDC PLACES 2024 and ACS 2023 are not identical reference periods.
- County-level relationships cannot be assumed to hold for individuals (ecological fallacy).
- The analysis is descriptive and should not be used for clinical decisions or causal claims.

## Suggested next improvements

- Add ACS margins of error and confidence intervals.
- Compare multiple PLACES releases after checking measure definitions and comparability.
- Add automated tests for FIPS uniqueness, valid ranges, and null rates.
- Build an interactive dashboard in Power BI or Tableau.
- Add a written findings report with charts and clearly qualified conclusions.

## Attribution

Data are provided by the U.S. Centers for Disease Control and Prevention and the U.S. Census Bureau. Consult the source pages above for definitions, methods, and release details.
