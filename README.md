# EV Charging Patterns — Exploratory Data Analysis & Interactive Dashboard

An exploratory data analysis (EDA) workflow and interactive web dashboard for **`ev_charging_patterns.csv`**, examining charging behavior, energy consumption, charging rates, State of Charge (SoC) shifts, and median imputation impact across **1,320 charging sessions**.

## Key Highlights

- **Dataset Scale & Schema:** **1,320 rows** across **20 columns** (`10` numeric `float64` features and `10` categorical `object` features).
- **Missing Data & Median Imputation:** Handles **66 missing entries (5.0%)** using column medians—including **42.69 kWh** (`Energy Consumed`), **25.60 kW** (`Charging Rate`), and **152.26 km** (`Distance Driven`).
- **SoC Trajectory:** Average **Start SoC** rises from **49.13%** to an average **End SoC** of **75.14%**.
- **Interactive Dashboard (`ev_charging_dashboard.html`):**
  - **KPI & Data Integrity Summary:** Overview of all 10 numeric metrics and imputation diagnostics.
  - **Distribution & KDE Explorer:** Compare distributions **before imputation (`1,254` rows)** vs. **after median imputation (`1,320` rows)** across key variables (`Energy Consumed`, `Charging Rate`, `Distance Driven`, `Charging Cost`, and `Temperature`).
  - **Five-Number Summary Boxplots:** Min, Q1, Median, Mean, Q3, and Max across numeric columns in native units or normalized (`0–100%`) view.
  - **Categorical Breakdowns:** Filterable views by **Charger Type**, **User Type**, **Time of Day**, and **Charging Station Location**.
  - **Live CSV Uploader:** Load a local CSV file in the browser to inspect records and run median imputation on the fly.

## Repository Structure

```text
.
├── ev_charging_dashboard.html   # Interactive data analysis dashboard
├── ev_charging_patterns.csv     # Source dataset (1,320 sessions, 20 columns)
└── README.md                    # Project documentation
