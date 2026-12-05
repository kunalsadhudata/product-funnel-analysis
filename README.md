
# Product Funnel & Conversion Drop-off Analysis

An end-to-end e-commerce product analytics project investigating customer conversion, behavioral segmentation, purchase-value concentration, and potential conversion improvement opportunities using PostgreSQL, Python, statistical analysis, and Tableau.

**42.4 million source events | 849,220 analyzed events | 60,939 customers | 3 interactive dashboards**

[View Interactive Tableau Dashboard](https://public.tableau.com/app/profile/kunalsadhu.data/viz/product_funnel_dashboard/FinancialImpactScenarioAnalysis) · [Download Tableau Workbook](dashboard/product_funnel_dashboard.twbx) · [Dataset Source](https://www.kaggle.com/datasets/mkechinov/ecommerce-behavior-data-from-multi-category-store)

---

## Executive Summary

This project investigates how customers progress from product discovery to cart activity and purchase completion within an e-commerce platform.

The complete October 2019 dataset, containing over 42 million event records, was profiled using memory-efficient Python chunk processing. A deterministic customer-level SHA-256 sampling strategy was applied to preserve the observed event histories of selected customers.

The analysis identified product-view-to-cart progression as the largest observed funnel bottleneck, with a 97.70% drop-off rate. Customer segmentation also revealed substantial differences in purchase participation and recorded purchase-event value.

The findings were translated into business recommendations, hypothetical financial improvement scenarios, and a proposed randomized A/B experiment.

### Key Results

| Metric | Observed Result |
|---|---:|
| Original dataset records | 42,448,764 |
| Analytical sample records | 849,220 |
| Unique customers | 60,939 |
| Purchasing customers | 7,099 |
| Customer purchase participation | 11.65% |
| View-to-cart conversion | 2.30% |
| Cart-to-purchase conversion | 49.51% |
| Overall journey conversion | 1.14% |
| Recorded purchase-event value | 4,979,242.62 |
| Customer-level event-count reconciliation mismatches | 0 |

> Financial values represent recorded purchase-event prices. Currency is unverified, and these values should not be interpreted as confirmed net revenue.

---

## Dashboard Preview

### 01 — Executive Overview

![Executive Overview](dashboard/screenshots/01_executive_overview.png)

Provides an executive-level view of customer KPIs, chronological funnel progression, conversion rates, and stage-level drop-offs.

### 02 — Customer Behavior & Segmentation

![Customer Behavior and Segmentation](dashboard/screenshots/02_customer_behavior.png)

Examines customer activity segments, purchase participation, purchase frequency, and recorded purchase-event value contribution.

### 03 — Financial Impact & Scenario Analysis

![Financial Impact and Scenario Analysis](dashboard/screenshots/03_financial_impact.png)

Presents historical purchase-event value, hypothetical participation improvement scenarios, and sensitivity analysis.

**Interactive resources:**

- [Published Tableau Workbook](https://public.tableau.com/app/profile/kunalsadhu.data/viz/product_funnel_dashboard/FinancialImpactScenarioAnalysis)
- [Tableau Public Portfolio](https://public.tableau.com/app/profile/kunalsadhu.data/vizzes)
- [Download Packaged Tableau Workbook](dashboard/product_funnel_dashboard.twbx)
- [Dashboard Documentation](dashboard/dashboard_exports/BUILD_GUIDE.md)

---

## Business Problem

E-commerce businesses need to understand where customers discontinue their purchasing journeys, which customer segments contribute the most value, and which product experience improvements should be prioritized.

Raw event counts alone cannot reliably measure conversion because customers may interact with multiple products, generate repeated events, and complete purchases across different sessions.

This project addresses five business questions:

1. Where does the largest observed conversion drop-off occur?
2. How does customer purchase participation vary across activity segments?
3. Which customers, categories, and brands contribute the most recorded purchase-event value?
4. What hypothetical financial opportunities could arise from improved purchase participation?
5. How can proposed conversion improvements be evaluated through controlled experimentation?

---

## Project Objectives

- Profile a large-scale e-commerce behavioral dataset.
- Construct a reproducible customer-level analytical sample.
- Preserve customer journey integrity during data cleaning.
- Implement chronological funnel analysis using PostgreSQL and Python.
- Analyze customer behavior, activity, and purchase frequency.
- Evaluate purchase-event value and concentration.
- Develop hypothetical financial scenarios and sensitivity analysis.
- Design a statistically informed A/B experiment.
- Communicate findings through interactive Tableau dashboards.

---

## Dataset Overview

**Dataset:** eCommerce Behavior Data from Multi-Category Store

**Source:** [Kaggle — eCommerce Behavior Data](https://www.kaggle.com/datasets/mkechinov/ecommerce-behavior-data-from-multi-category-store)

**Selected file:** `2019-Oct.csv`

**Observation period:** October 1–31, 2019 (UTC)

### Dataset Scale

| Event Type | Original Dataset | Analytical Sample |
|---|---:|---:|
| View | 40,779,399 | 814,847 |
| Cart | 926,516 | 18,938 |
| Purchase | 742,849 | 15,435 |
| **Total** | **42,448,764** | **849,220** |

### Analytical Sample Profile

| Metric | Value |
|---|---:|
| Unique customers | 60,939 |
| Unique sessions | 185,065 |
| Unique products | 66,289 |
| Unique categories | 605 |
| Unique brand values after cleaning | 2,545 |
| Dataset columns | 9 |
| Calendar dates represented | 31 |
| Sample share of source events | Approximately 2.00% |

### Dataset Schema

| Column | Description |
|---|---|
| `event_time` | Timestamp of the recorded event |
| `event_type` | View, cart, or purchase event |
| `product_id` | Product identifier |
| `category_id` | Product category identifier |
| `category_code` | Descriptive category classification |
| `brand` | Product brand |
| `price` | Recorded event-level product price |
| `user_id` | Customer identifier |
| `user_session` | Session identifier |

See the [Data Dictionary](docs/data_dictionary.md) and [Dataset Selection Methodology](docs/02_dataset_selection.md).

---

## Tools & Technologies

| Technology | Application |
|---|---|
| Python | Data profiling, sampling, cleaning, analysis, and modeling |
| pandas and NumPy | Data transformation and analytical calculations |
| PostgreSQL | Relational storage, SQL validation, and funnel analysis |
| pgAdmin | Database administration and data import |
| SQLAlchemy and psycopg | Python-to-PostgreSQL connectivity |
| SciPy and statsmodels | Statistical analysis and experiment planning |
| Matplotlib and seaborn | Exploratory data visualization |
| Jupyter Notebook | Reproducible analytical workflow |
| Tableau Public | Interactive business dashboards |
| VS Code | Development environment |
| Git and GitHub | Version control and portfolio documentation |

---

## Project Architecture

```text
Original October 2019 Dataset
        |
        v
Chunk-Based Data Profiling
        |
        v
Deterministic Customer-Level Sampling
        |
        v
Data Cleaning and Quality Validation
        |
        v
Cleaned Analytical Dataset
        |
        +-----------------------------+
        |                             |
        v                             v
PostgreSQL Database             Python Notebooks
        |                             |
        v                             v
SQL Funnel and Revenue          EDA, Statistics,
Analysis                        and Financial Modeling
        |                             |
        +-----------------------------+
                      |
                      v
            Prepared CSV Exports
                      |
                      v
           Tableau Public Dashboards
                      |
                      v
        Business Recommendations and
          Proposed Experiment Design
```

PostgreSQL supports SQL-based analytical processing. Tableau uses prepared CSV exports rather than a live database connection.

---

## Data Sampling Methodology

Processing the complete source dataset repeatedly would increase computational and memory requirements.

A deterministic customer-level SHA-256 sampling strategy was selected to reduce the analytical dataset size while preserving observed customer event histories.

### Sampling Approach

- Profile the complete dataset using pandas chunk processing.
- Apply a reproducible customer identifier hashing rule.
- Retain all observed October events belonging to selected customers.
- Scan the entire source dataset rather than selecting only its initial records.
- Independently reconcile source and sampled event counts for every selected customer.

### Sampling Validation

| Validation Check | Result |
|---|---|
| Selected customers | 60,939 |
| Independently matched source events | 849,220 |
| Saved sample events | 849,220 |
| Customer selection-rule failures | 0 |
| Customer-level event-count mismatches | 0 |
| Calendar coverage | All 31 October dates |

The sampling approach preserves observed event counts for selected customers. It does not independently establish row-level identity or guarantee population representativeness.

Implementation: [Data Exploration Notebook](notebooks/01_data_exploration.ipynb)

---

## Data Cleaning & Quality Assurance

Data cleaning was designed to preserve the original funnel population while improving analytical usability.

| Quality Issue | Identified Records | Treatment |
|---|---:|---|
| Missing category codes | 268,555 | Replace with `Unknown` |
| Missing brands | 121,933 | Replace with `Unknown` |
| Exact duplicate candidates | 600 | Retain and document |
| Zero-price events | 1,469 | Retain original values |
| Negative-price events | 0 | No correction required |
| Invalid timestamps | 0 | Convert to timezone-aware UTC |
| Missing primary funnel identifiers in sample | 0 | No exclusion required |

Duplicate candidates were retained because the dataset does not provide a unique event identifier. Identical records cannot automatically be classified as erroneous tracking events.

### Cleaning Reconciliation

| Funnel Stage | Before Cleaning | After Cleaning | Difference |
|---|---:|---:|---:|
| View | 552,900 | 552,900 | 0 |
| View to Cart | 12,725 | 12,725 | 0 |
| View to Cart to Purchase | 6,300 | 6,300 | 0 |

**Validation result:** All primary funnel stage counts remained unchanged after cleaning.

The cleaned dataset retained all 849,220 records and passed CSV read-back validation.

Detailed evidence: [Data Cleaning and Quality Audit Log](docs/cleaning_log.md)

---

## PostgreSQL Implementation

The cleaned analytical dataset was imported into PostgreSQL for structured validation and SQL-based analysis.

| Database Component | Implementation |
|---|---|
| Database | `product_funnel` |
| Table | `public.ecommerce_events` |
| Timestamp type | `TIMESTAMPTZ` |
| Analysis timezone | UTC |
| Indexed identifiers | `user_id`, `user_session` |
| Validated event records | 849,220 |

### SQL Scripts

| Script | Purpose |
|---|---|
| [01_create_tables.sql](sql/01_create_tables.sql) | Database table definition |
| [02_data_validation.sql](sql/02_data_validation.sql) | Data integrity and import validation |
| [03_funnel_analysis.sql](sql/03_funnel_analysis.sql) | Chronological funnel analysis |
| [04_segment_analysis.sql](sql/04_segment_analysis.sql) | Customer segmentation analysis |
| [05_revenue_analysis.sql](sql/05_revenue_analysis.sql) | Purchase-event value analysis |

---

## Funnel Analysis Methodology

The primary funnel uses a chronological customer-session-product journey as its unit of analysis.

Each journey is identified by:

```text
user_id + user_session + product_id
```

### Funnel Stages

1. **View:** At least one recorded product-view event.
2. **Cart:** A qualifying cart event strictly after a view.
3. **Purchase:** A qualifying purchase event strictly after the cart.

All three events must belong to the same customer, session, and product.

Each journey contributes at most once to each qualifying stage. Events with identical timestamps do not establish chronological progression.

### Observed Funnel Results

| Funnel Stage | Qualifying Journeys | Step Conversion | Overall Conversion |
|---|---:|---:|---:|
| Product View | 552,900 | 100.00% | 100.00% |
| View to Cart | 12,725 | 2.30% | 2.30% |
| View to Cart to Purchase | 6,300 | 49.51% | 1.14% |

```text
Product View                 552,900 journeys
       |
       | 2.30% conversion
       v
Add to Cart                   12,725 journeys
       |
       | 49.51% conversion
       v
Purchase                       6,300 journeys

Overall funnel conversion:         1.14%
```

### Drop-off Analysis

| Transition | Drop-off Journeys | Drop-off Rate |
|---|---:|---:|
| View to Cart | 540,175 | 97.70% |
| Cart to Purchase | 6,425 | 50.49% |

**Primary finding:** Product-view-to-cart progression represents the largest observed funnel drop-off.

This identifies an investigation priority rather than a confirmed cause of customer abandonment.

### Supporting Customer-Level Analysis

| Alternative Funnel Definition | Customers Completing All Stages |
|---|---:|
| Customer-level chronological | 4,004 |
| Same-customer, same-product | 3,772 |
| Same-customer, same-session, same-product | 3,640 |

These customer-level results provide supporting analytical perspectives and must not be substituted for journey-level counts.

See [Funnel Definitions and KPI Methodology](docs/03_funnel_definition.md).

---

## Customer Behavior & Segmentation

Customers were grouped into activity segments to investigate differences in engagement, purchase participation, and recorded purchase-event value.

### Customer Activity Segments

| Activity Segment | Customers | Purchasing Customers | Purchase Participation | Value Share |
|---|---:|---:|---:|---:|
| Low Activity | 30,626 | 657 | 2.15% | 3.96% |
| Moderate Activity | 15,371 | 1,932 | 12.57% | 15.58% |
| High Activity | 11,902 | 3,032 | 25.47% | 36.53% |
| Very High Activity | 3,040 | 1,478 | 48.62% | 43.92% |
| **Total** | **60,939** | **7,099** | **11.65%** | **Approximately 100%** |

### Key Behavioral Findings

- Low Activity customers represent 50.26% of the customer population but have only 2.15% purchase participation.
- Very High Activity customers represent approximately 5% of customers while contributing 43.92% of recorded purchase-event value.
- Purchase participation increases across observed activity segments.
- The relationship between activity and purchasing is descriptive and does not establish causation.

### Purchase Frequency

| Recorded Purchase Frequency | Customers |
|---|---:|
| 1 purchase event | 4,446 |
| 2–3 purchase events | 1,865 |
| 4–10 purchase events | 640 |
| 11+ purchase events | 148 |
| **Total purchasing customers** | **7,099** |

Purchase frequency is measured using recorded purchase events rather than verified unique orders.

---

## Purchase-Event Value Analysis

Purchase-event prices were aggregated to evaluate historical recorded value and customer concentration.

### Historical Financial Baseline

| Metric | Observed Value |
|---|---:|
| Purchase events | 15,435 |
| Purchasing customers | 7,099 |
| Total recorded purchase-event value | 4,979,242.62 |
| Average purchase-event value | 322.59 |
| Average value per purchasing customer | 701.40 |
| Median value per purchasing customer | 232.69 |
| Top 10% of purchasing customers' value share | 60.20% |

### Category and Brand Concentration

| Category or Brand | Share of Recorded Purchase-Event Value |
|---|---:|
| Smartphones | 70.03% |
| Apple | 47.67% |
| Samsung | 22.21% |

Category and brand shares represent separate analytical dimensions and should not be added together.

The findings indicate substantial value concentration within specific customer groups, categories, and brands.

**Financial interpretation:** Recorded purchase-event value is a revenue proxy. Currency, payment settlement, refunds, discounts, taxes, margins, and complete order quantities are not independently established.

---

## Financial Impact & Scenario Modeling

Hypothetical scenarios were developed to estimate incremental purchase-event value under relative improvements in customer purchase participation.

### Modeling Assumptions

- Historical purchasing customer baseline: 7,099.
- Historical purchase participation: 11.65%.
- Additional purchasers generate the historical average value per purchasing customer.
- Other relevant factors remain unchanged.

### Improvement Scenarios

| Relative Participation Improvement | Projected Participation | Additional Purchasers | Incremental Purchase-Event Value |
|---|---:|---:|---:|
| +5% | 12.23% | 355 | 248,962.13 |
| +10% | 12.81% | 710 | 497,924.26 |
| +15% | 13.40% | 1,065 | 746,886.39 |
| +20% | 13.98% | 1,420 | 995,848.52 |

Additional purchaser counts are rounded for presentation. Financial scenarios use the underlying unrounded modeled quantities.

### Sensitivity Analysis

The following scenarios hold the relative participation improvement at 10% while varying the assumed value generated per additional purchasing customer.

| Scenario | Value per Purchaser Change | Incremental Purchase-Event Value |
|---|---:|---:|
| Low | -20% | 398,339.41 |
| Base | 0% | 497,924.26 |
| High | +20% | 597,509.11 |

> All financial scenarios are hypothetical. They are not observed improvements, forecasts, causal estimates, profit, or ROI.

Implementation: [Revenue Modeling Notebook](notebooks/04_revenue_modeling.ipynb)

---

## Statistical Analysis & Experiment Design

A randomized experiment was proposed to evaluate whether simplifying the add-to-cart experience improves customer purchase conversion.

**Experiment status: Proposed — Not Conducted**

| Design Component | Specification |
|---|---|
| Experiment ID | EXP_H1_001 |
| Control | Existing add-to-cart interface |
| Treatment | Simplified add-to-cart interface |
| Randomization unit | Unique customer |
| Allocation | 50% control / 50% treatment |
| Primary metric | Customer purchase conversion |
| Secondary metric | Add-to-cart rate |
| Hypothesis test | Two-sided |
| Significance level | 5% |
| Target statistical power | 80% |
| Confidence level | 95% |

### Illustrative Sample Size Planning

| Planning Metric | Value |
|---|---:|
| Historical purchase participation | 11.65% |
| Historical Wilson 95% confidence interval | 11.40%–11.91% |
| Relative minimum detectable effect | 10% |
| Target treatment conversion | Approximately 12.81% |
| Absolute minimum detectable effect | Approximately 1.16 percentage points |
| Required customers per group | 12,412 |
| Total illustrative sample size | 24,824 |

The historical participation rate is a planning proxy, not a verified experiment-eligible baseline.

Guardrail metrics include cart-to-purchase conversion, revenue per eligible customer, and technical error rate.

No randomized experiment was conducted, and no treatment effect or causal uplift has been measured.

Resources:

- [Statistical Analysis Notebook](notebooks/05_statistical_analysis.ipynb)
- [Complete Experiment Design](docs/experiment_design.md)

---

## Business Recommendations

| Priority | Recommendation | Supporting Evidence |
|---|---|---|
| High | Investigate product discovery and add-to-cart friction | 97.70% view-to-cart drop-off |
| High | Investigate cart-to-purchase barriers | 50.49% drop-off after qualifying cart activity |
| High | Understand low-activity customer behavior | 30,626 customers with 2.15% purchase participation |
| Medium | Explore repeat-purchase opportunities | 4,446 customers recorded one purchase event |
| Medium | Investigate high-value customer behavior | Top 10% of purchasers contribute 60.20% of recorded value |
| Medium | Evaluate category and brand concentration | Smartphones contribute 70.03% of recorded value |

These priorities represent proposed investigation and experimentation opportunities, not proven interventions.

Detailed recommendations: [Business Recommendations](docs/business_recommendations.md)

---

## Tableau Dashboard Architecture

The published Tableau workbook uses six prepared analytical CSV files.

| Export | Analytical Purpose |
|---|---|
| [core_funnel.csv](dashboard/dashboard_exports/core_funnel.csv) | Funnel stages, conversion, and drop-offs |
| [kpi_baseline.csv](dashboard/dashboard_exports/kpi_baseline.csv) | Executive KPI baseline |
| [activity_segments.csv](dashboard/dashboard_exports/activity_segments.csv) | Customer activity and value segmentation |
| [purchase_frequency_segments.csv](dashboard/dashboard_exports/purchase_frequency_segments.csv) | Purchase frequency distribution |
| [financial_scenarios.csv](dashboard/dashboard_exports/financial_scenarios.csv) | Hypothetical participation improvements |
| [sensitivity_scenarios.csv](dashboard/dashboard_exports/sensitivity_scenarios.csv) | Financial sensitivity analysis |

Customer, journey, and event-level metrics are maintained as distinct analytical grains to prevent misleading aggregation.

---

## Repository Structure

```text
product-funnel-analysis/
|
|-- dashboard/
|   |-- dashboard_exports/
|   |   |-- BUILD_GUIDE.md
|   |   |-- activity_segments.csv
|   |   |-- core_funnel.csv
|   |   |-- financial_scenarios.csv
|   |   |-- kpi_baseline.csv
|   |   |-- purchase_frequency_segments.csv
|   |   `-- sensitivity_scenarios.csv
|   |-- screenshots/
|   |   |-- 01_executive_overview.png
|   |   |-- 02_customer_behavior.png
|   |   `-- 03_financial_impact.png
|   `-- product_funnel_dashboard.twbx
|
|-- data/
|   `-- october_profile.json
|
|-- docs/
|   |-- 01_business_understanding.md
|   |-- 02_dataset_selection.md
|   |-- 03_funnel_definition.md
|   |-- assumptions.md
|   |-- business_recommendations.md
|   |-- cleaning_log.md
|   |-- data_dictionary.md
|   `-- experiment_design.md
|
|-- notebooks/
|   |-- 01_data_exploration.ipynb
|   |-- 02_data_cleaning.ipynb
|   |-- 03_python_analysis.ipynb
|   |-- 04_revenue_modeling.ipynb
|   `-- 05_statistical_analysis.ipynb
|
|-- sql/
|   |-- 01_create_tables.sql
|   |-- 02_data_validation.sql
|   |-- 03_funnel_analysis.sql
|   |-- 04_segment_analysis.sql
|   `-- 05_revenue_analysis.sql
|
|-- .env.example
|-- .gitignore
|-- requirements.txt
|-- test_connection.py
`-- README.md
```

Raw datasets, cleaned datasets, local credentials, virtual environments, and backup files are intentionally excluded from version control.

---

## Reproducibility

### Option A — Explore the Completed Analysis

The project can be reviewed without downloading the original dataset or configuring PostgreSQL.

- Explore the published Tableau dashboards.
- Review the prepared dashboard CSV exports.
- Inspect the SQL scripts and Python notebooks.
- Read the analytical documentation and validation reports.

### Option B — Reproduce the Analytical Workflow

#### 1. Clone the Repository

```powershell
git clone https://github.com/kunalsadhudata/product-funnel-analysis.git
cd product-funnel-analysis
```

#### 2. Create the Python Environment

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

#### 3. Obtain the Source Dataset

Download `2019-Oct.csv` from the linked Kaggle dataset.

Create the local data directories if required:

```powershell
New-Item -ItemType Directory -Force data/raw, data/clean
```

Place the source file in `data/raw/` and review the input paths in the exploration notebook before execution.

#### 4. Prepare the Analytical Dataset

Run the notebooks in the following analytical sequence:

1. `01_data_exploration.ipynb` — Profiling and customer sampling.
2. `02_data_cleaning.ipynb` — Cleaning and validation.

Expected analytical sample:

```text
Records:    849,220
Customers:   60,939
```

The documented cleaned dataset is:

```text
data/clean/october_customer_sample_clean.csv
```

#### 5. Configure PostgreSQL

Install PostgreSQL and create a local database named `product_funnel`.

Use `.env.example` as a reference and configure a local `.env` file with your own database connection details.

Never commit real credentials.

Test the connection:

```powershell
python test_connection.py
```

#### 6. Execute the SQL Workflow

- Execute `sql/01_create_tables.sql`.
- Import the cleaned CSV into `public.ecommerce_events` using PostgreSQL or pgAdmin.
- Execute `sql/02_data_validation.sql`.
- Execute the remaining funnel, segmentation, and purchase-value SQL scripts.

#### 7. Complete the Python Analysis

Review the data dependencies and execute:

- `03_python_analysis.ipynb`
- `04_revenue_modeling.ipynb`
- `05_statistical_analysis.ipynb`

Compare analytical results against the documented baseline and prepared dashboard exports.

#### 8. Explore the Tableau Workbook

Open `dashboard/product_funnel_dashboard.twbx` using compatible Tableau software, or access the published Tableau Public workbook.

The six prepared dashboard CSV files are included for reviewing and rebuilding the visualizations.

### Reproducibility Status

The original analytical workflow and documented validation checks were completed during project development.

Fresh-clone end-to-end execution has not been independently verified. Local paths, database configuration, source data availability, and software compatibility may require adjustment.

---

## Development Environment

| Component | Version |
|---|---|
| Operating system | Windows 11 |
| Python | 3.13.15 |
| PostgreSQL | 18 |
| pgAdmin | 4 |
| Git | 2.56.0.windows.4 |
| pandas | 3.1.0 |
| NumPy | 2.5.4 |
| Matplotlib | 3.11.2 |
| seaborn | 0.13.2 |
| SciPy | 1.18.1 |
| statsmodels | 0.15.0 |
| SQLAlchemy | 2.1.8 |
| psycopg | 3.3.7 |
| python-dotenv | 1.2.4 |
| Jupyter | 1.1.1 |
| ipykernel | 7.4.0 |

Python package versions reflect the inspected local environment during repository documentation. Dependencies are listed in `requirements.txt` and are not currently version-pinned.

---

## Project Documentation

| Document | Description |
|---|---|
| [Business Understanding](docs/01_business_understanding.md) | Business context and analytical objectives |
| [Dataset Selection](docs/02_dataset_selection.md) | Source dataset and sampling methodology |
| [Funnel Definition](docs/03_funnel_definition.md) | Journey definitions and KPI calculations |
| [Data Dictionary](docs/data_dictionary.md) | Dataset schema and field definitions |
| [Cleaning Log](docs/cleaning_log.md) | Data quality decisions and validation evidence |
| [Assumptions](docs/assumptions.md) | Analytical assumptions and limitations |
| [Business Recommendations](docs/business_recommendations.md) | Findings and proposed business actions |
| [Experiment Design](docs/experiment_design.md) | Proposed randomized experiment |
| [Dashboard Build Guide](dashboard/dashboard_exports/BUILD_GUIDE.md) | Final dashboard documentation and historical build reference |
| [Full Dataset Profile](data/october_profile.json) | Original dataset profiling results |

---

## Validation Summary

| Validation Activity | Documented Result |
|---|---|
| Customer sampling rule validation | Passed |
| Customer-level event-count reconciliation | 0 mismatches |
| Cleaned dataset row-count preservation | Passed |
| Cleaned CSV read-back verification | Passed |
| Pre-cleaning and post-cleaning funnel reconciliation | 0 differences |
| PostgreSQL import and data quality validation | Completed |
| Financial scenario validation | Passed |
| Tableau dashboard publication | Completed |
| Randomized experiment execution | Not conducted |
| Independent fresh-clone execution | Not verified |

Validation results reflect documented project development checks rather than a new independent audit of the complete pipeline.

---

## Assumptions & Limitations

- The analysis uses a historical October 2019 customer sample.
- Sample results may differ from full-population behavior.
- The observation window may truncate customer journeys.
- Strict same-session funnel definitions can exclude longer purchasing journeys.
- Missing category and brand information limits some segmentation analyses.
- Exact duplicate candidates are retained because unique event identifiers are unavailable.
- Purchase events do not necessarily represent unique orders.
- Recorded purchase-event value is not confirmed net revenue.
- Currency remains unverified.
- Customer activity and purchase participation relationships are observational.
- Financial scenarios are hypothetical and depend on modeling assumptions.
- The proposed A/B experiment has not been conducted.
- Tableau uses prepared CSV exports rather than a live PostgreSQL connection.
- Independent fresh-clone reproducibility remains unverified.

---

## Future Improvements

- Extend the analysis across multiple months.
- Investigate cross-session and longer-duration customer journeys.
- Introduce customer retention and cohort analysis.
- Evaluate conversion patterns across additional product and customer attributes.
- Improve reproducibility through automated data preparation and dependency version pinning.
- Add automated SQL-to-Python reconciliation tests.
- Validate proposed product improvements through randomized experiments.
- Incorporate verified order, payment, refund, and margin data where available.

---

## Conclusion

This project demonstrates an end-to-end product analytics workflow, from large-scale dataset profiling and deterministic sampling to chronological funnel analysis, customer segmentation, financial scenario modeling, statistical experiment planning, and interactive business reporting.

The primary finding is that product-view-to-cart progression represents the largest observed funnel bottleneck, with a 97.70% drop-off rate.

Customer segmentation and purchase-event value analysis provide additional context for prioritizing product discovery, customer engagement, and repeat-purchase investigations.

The project emphasizes analytical validation, clearly defined metric denominators, reproducible methodology, and responsible interpretation of observational findings.

---

## Author

**Kunal Sadhu**

Data Analytics Portfolio Project

[GitHub Profile](https://github.com/kunalsadhudata) · [Tableau Public Portfolio](https://public.tableau.com/app/profile/kunalsadhu.data/vizzes)
