# DATA4401-Project1: Iowa Liquor Sales Analysis

## Team Members

* [Dalilah Hicks](https://github.com/Dalilah-H)
* [Alexi Casco](https://github.com/alexileic)

## Project Overview

This is a team course project for DATA 4401 at Cal Poly; the work is shared team work, not claimed as a solo implementation. This project analyzes historical liquor sales from the **State of Iowa** to deliver tailored, linear-regression-based insights for two distinct clients:

* **Client A — Booze 'R' Us:** A retail liquor store chain seeking sales projections for the coming year and data-driven guidance on sales tactics and potential expansion into other states.
* **Client B — Drinking Excess Alcohol is Dangerous (DEAD):** A nonprofit organization focused on safer alcohol culture in Iowa, looking to understand the socioeconomic and regional factors that drive higher or lower alcohol purchases.

Key components of the workflow include data cleaning and aggregation, feature engineering with an external data source, custom train/test splits and cross-validation (no black-box model selection), ethical evaluation, and client-specific reporting.

## Data Sources

### Primary Dataset
* **[Iowa Liquor Sales Dataset (2018–2025)](https://catalog.data.gov/?q=liquor+sales):** state-to-retailer sales transactions totaling **21,407,495** raw records (cleaned to **20,184,707** rows). *(Raw datasets are excluded from this repository per course guidelines.)*

### External Datasets — Client A (Booze 'R' Us)
* **[County Dataset](https://data.iowa.gov/catalog/dataset/1101):** annual county-level population estimates.
* **[College Dataset](https://educationdata.urban.org/documentation/colleges.html):** active postsecondary institution directory counts (2018–2024; 2024 carried forward for 2025).

### External Datasets — Client B (DEAD)
* **[County Dataset](https://data.iowa.gov/catalog/dataset/1101):** annual county population estimates and year-over-year growth rates.
* **[College Dataset](https://educationdata.urban.org/documentation/colleges.html):** active postsecondary institution counts and fall enrollment.
* **[Iowa Unemployment Dataset](https://data.iowa.gov/catalog/dataset/969):** monthly county unemployment rates.
* **[Iowa Poverty Dataset](https://data.iowa.gov/catalog/dataset/545):** county poverty rates and age-group distributions.
* **[Iowa Urban Classification Dataset](https://geodata.iowa.gov/datasets/iowa-county-boundaries-census/explore?location=41.938326%2C-93.389780%2C6&showTable=true):** Iowa urban classification.
* **[Median Income Data](https://hdpulse.nimhd.nih.gov/data-portal/social/table?demo=00011&demo_options=income_3&race=00&race_options=race_9_old_DNA_APM&sex=0&sex_options=sexboth_1&socialtopic=030&socialtopic_options=social_6&statefips=19&statefips_options=area_states):** Iowa Income | Table - Median household income.

## Data Preparation & Feature Engineering

Each client uses a tailored observational unit and feature set prepared in separate Google Colab notebooks:

* **Client A — Booze 'R' Us (`booze_store_month_category.csv`):**
  * **Observational Unit:** `Store × Month × Liquor Category` (2018–2025).
  * **Target Variable:** Next month's sales dollars (`Target`, shifted `-1` month within each store-category series).
  * **Engineered Features:** `average_bottle_price`, `quarter`, `Sales_Return` (MoM % growth), lagged sales (`Lag1`, `Lag2`, `Lag3`), momentum windows (`Momentum_3`, `Momentum_6`), and 3-month rolling statistics (`Rolling_Mean_3`, `Rolling_Std_3`), plus county population and college features.
* **Client B — DEAD (`dead_county_month.csv`):**
  * **Observational Unit:** `County × Month` across all 99 Iowa counties and 96 months (**9,504** rows; 6 missing county-months in Adams and Fremont counties imputed as `0` sales and `0` active stores).
  * **Target Variable:** Monthly alcohol volume sold (`total_liters_sold` and normalized `liters_per_1000_residents`).
  * **Engineered Features:** `average_price_per_liter`, `active_liquor_store_count`, `stores_per_1000_residents`, `college_enrollment_per_1000`, `population_growth_rate`, `unemployment_rate`, `poverty_rate`, age distribution shares, and `median_household_income`.

## Modeling & Evaluation

* **Models:** Linear regression variants tailored separately to each client's observational unit and target variable (e.g., Ridge and Lasso time-series demand forecasting for Client A; county-level OLS regression for Client B).
* **Validation:** Custom train/test splits, cross-validation folds, and model selection iterations implemented from scratch (no black-box selection), evaluated with standard regression metrics (e.g., RMSE, R²).
* **Ethics:** Each client report addresses data limitations (using state-to-retailer sales as a proxy for individual consumption), missing-data handling (dropping less than 0.1% missing county/category rows vs. zero-imputing inactive county-months), and ethical recommendations.

## Final Reports
* [Client A Final Report — Booze 'R' Us](https://docs.google.com/document/d/1fcmDqZObh7TkgIEKa-M7ppurMn7HfE6rpSP4fGyGz-A/edit?usp=sharing)
* [Client B Final Report — DEAD](https://docs.google.com/document/d/1nmK2eTHU9Fh-IxCd1FJpcUYbKPKJKvA0cmP5upKaj6A/edit?usp=sharing)

## Presentation Slides
* [Client A Presentation Slides — Booze 'R' Us](https://canva.link/elarv6xhcs5wtj8)
* [Client B Presentation Slides — DEAD](https://canva.link/7qcanlv5gjxddke)


## Requirements

```bash
pip install pandas numpy scikit-learn matplotlib seaborn statsmodels
