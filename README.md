# DATA4401-Project1: Iowa Liquor Sales Analysis

## Team Members

* [Dalilah Hicks](https://github.com/Dalilah-H)
* [Alexi Casco](https://github.com/alexileic)

## Project Overview

This is a team course project for DATA 4401 at Cal Poly; the work is shared team work, not claimed as a solo implementation. This project analyzes historical liquor sales from the **State of Iowa** to deliver tailored, linear-regression-based insights for two distinct clients:

* **Client A — Booze 'R' Us:** A retail liquor store chain seeking sales projections for the coming year and data-driven guidance on sales tactics and potential expansion into other states.
* **Client B — Drinking Excess Alcohol is Dangerous (DEAD):** A nonprofit organization focused on safer alcohol culture in Iowa, looking to understand the socioeconomic and regional factors that drive higher or lower alcohol purchases.

Key components of the workflow include data cleaning and aggregation, feature engineering with external demographic and socioeconomic datasets, time-series validation for forecasting (Client A) and inferential model selection with robust standard errors (Client B), ethical evaluation, and client-specific reporting.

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

Each client uses a tailored observational unit and feature set originally prepared in separate Google Colab notebooks (which can also be run in any standard Jupyter environment such as VS Code or JupyterLab):

* **Client A — Booze 'R' Us (`booze_store_month_category.csv`):**
  * **Observational Unit:** `Store × Month × Liquor Category` (2018–2025).
  * **Target Variable:** Next month's sales dollars (`Target`, shifted `-1` month within each store-category series).
  * **Engineered Features:** `average_bottle_price`, `quarter`, `Sales_Return` (MoM % growth), lagged sales (`Lag1`, `Lag2`, `Lag3`), momentum windows (`Momentum_3`, `Momentum_6`), and 3-month rolling statistics (`Rolling_Mean_3`, `Rolling_Std_3`), plus county population and college features.
* **Client B — DEAD (`dead_county_month.csv`):**
  * **Observational Unit:** County × Month across Iowa counties from 2018–2025 (99 counties / 9,504 rows prepared in the notebook; the final modeling dataset dropped O'Brien County due to missing urban/rural classification and 6 county-months missing average price, leaving **98 counties and 9,402 observations**).
  * **Target Variable:** Natural log of monthly alcohol volume purchased per 1,000 county residents (`log(liters_per_1000_residents)`).
  * **Key Features & Transformations:** `average_price_per_liter`, store availability (active stores per 1,000 residents), `college_count`, `population_growth_rate`, `unemployment_rate`, `poverty_rate`, age distribution shares (`<18`, `18–24`, `25–34`), `median_household_income` (scaled by $10,000), urban/rural classification, and categorical month and year indicators.

## Modeling & Evaluation

* **Models:**
  * **Client A — Booze 'R' Us:** Regularized linear regression models (Ridge and Lasso) for next-month store-category demand forecasting.
  * **Client B — DEAD:** Multiple linear regression (OLS) with a log-transformed outcome to evaluate county-level associations with recorded liquor volume.
* **Validation & Model Selection:**
  * **Client A:** Uses a chronological time-series split to prevent data leakage (trained on January 2018–December 2024; evaluated on January–November 2025), comparing models with RMSE, MAE, and R² (~0.76).
  * **Client B:** Uses inferential model selection (comparing Adjusted R², AIC, and BIC across specifications), GVIF multicollinearity checks, residual diagnostics, and county-clustered robust standard errors to account for repeated monthly observations within counties.
* **Ethics:** Each client report addresses data limitations (using state-to-retailer sales as a proxy for individual consumption and treating findings as associational rather than causal), missing-data handling, and responsible outreach/marketing recommendations.

## Final Reports
* [Client A Final Report — Booze 'R' Us](https://docs.google.com/document/d/1fcmDqZObh7TkgIEKa-M7ppurMn7HfE6rpSP4fGyGz-A/edit?usp=sharing)
* [Client B Final Report — DEAD](https://docs.google.com/document/d/1nmK2eTHU9Fh-IxCd1FJpcUYbKPKJKvA0cmP5upKaj6A/edit?usp=sharing)

## Presentation Slides
* [Client A Presentation Slides — Booze 'R' Us](https://canva.link/elarv6xhcs5wtj8)
* [Client B Presentation Slides — DEAD](https://canva.link/7qcanlv5gjxddke)


## Requirements

```bash
pip install pandas numpy scikit-learn matplotlib seaborn statsmodels
```

## Running the Project

1. Clone or download this repository and install the required packages listed in **Requirements** (for example, inside a Python virtual environment or Conda environment).
2. Download the primary Iowa Liquor Sales dataset and the external demographic, economic, and college datasets referenced in the final reports.
3. Open the notebooks in your preferred notebook environment and update the file paths to point to your downloaded CSV files. They were originally created in Google Colab, but can be run locally in VS Code, JupyterLab, or any standard Jupyter environment.
4. Run the cells from top to bottom to reproduce the cleaned datasets (`booze_store_month_category.csv` and `dead_county_month.csv`), along with **Client A's** model results and evaluation plots. *(Client B's OLS modeling and evaluation plots were completed separately in R and will be added to this repository later.)*

## Repository Contents

* `README.md` — Project overview, data sources, methodology, and links to final reports and presentation slides.
* `DATA_4401_Project_1_Data_Preparation_CLIENT_A.ipynb` — Data cleaning, feature engineering, aggregation, Ridge/Lasso modeling, and evaluation plots for Booze 'R' Us (`booze_store_month_category.csv`).
* `DATA_4401_Project_1_Data_Preparation_CLIENT_B.ipynb` — County-month aggregation and external dataset merging pipeline for DEAD (`dead_county_month.csv`). *(Client B modeling and evaluation scripts in R are pending upload.)*
