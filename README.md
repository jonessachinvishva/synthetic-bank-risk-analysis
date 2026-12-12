# Synthetic Bank: Retail Banking Behaviour Under Interest-Rate Changes

MSc Data Science Research Project (MA7443), University of Leicester · June–August 2026 · Team of four

How do UK retail banking products respond when the Bank Rate moves? After 2008, rates stayed close to zero for over a decade, so banks have little recent customer data showing behaviour under higher rates. This project builds a 216-month dataset from public Bank of England, ONS and FCA data, models five retail banking products, generates a synthetic bank of 10,000 customers, and runs Bank Rate stress scenarios on it through a full-stack dashboard.

![Synthetic Bank dashboard](docs/dashboard.png)

---

## Key results

| | |
|---|---|
| Historical dataset | 216 monthly observations × 13 variables, 2008–2025 |
| Models compared | Linear regression, random forest, XGBoost (chronological 80:20 split) |
| Best model fit | R² = 0.996 (credit card lending, linear regression) |
| Economic-regime classifier | Logistic regression, 75% test accuracy |
| Synthetic data | TVAE selected over CTGAN (SDMetrics quality 92.73% vs 90.17%) |
| Synthetic bank | 10,000 customers × 216 months = 2.16 million customer-month records |
| Scenarios | 6 Bank Rate shocks from −2 to +3 percentage points (Bank Rate 1.75% to 6.75%) |

### Best model per banking product

| Product | Best model | R² | MAE | RMSE |
|---|---|---|---|---|
| Mortgage approvals | XGBoost | 0.715 | 3,322 | 4,413 |
| Consumer credit | Random forest | 0.922 | 584 | 788 |
| Savings accounts | Linear regression | 0.995 | 1,944 | 2,614 |
| Current accounts | Linear regression | 0.930 | 4,105 | 7,712 |
| Credit card lending | Linear regression | 0.996 | 197 | 236 |

### Effect of a +3 percentage-point Bank Rate shock

| Product | Change vs baseline |
|---|---|
| Savings accounts | +1.16% |
| Consumer credit | +0.34% |
| Credit card lending | +0.31% |
| Current accounts | −0.37% |
| Mortgage approvals | −2.52% |

All five models responded in a consistent direction across the six scenarios (monotonicity check passed). These are model-based estimates for scenario exploration, not causal forecasts.

---

## Data

Monthly, January 2008 to December 2025.

- **Bank of England:** Bank Rate, mortgage approvals, consumer credit, credit card lending, household current account deposits, household savings deposits
- **ONS:** CPI, GDP growth, unemployment rate, average weekly earnings, UK House Price Index
- **FCA:** savings product ownership, used to calibrate and validate the synthetic customers

---

## Method

1. **Data collection and cleaning:** sourced, cleaned, aligned and merged into `FINAL_DS.csv` (216 × 13).
2. **Exploratory and time-series analysis:** trends, correlations, ADF stationarity tests and seasonal decomposition.
3. **Predictive modelling:** linear regression, random forest and XGBoost compared for each of five banking products on a chronological 80:20 split (R², MAE, RMSE). Lagged values of each product were used as features.
4. **Economic-regime classification:** logistic regression classifying months as normal or difficult economic conditions (75% test accuracy; difficult-economy precision 1.00, recall 0.66).
5. **Synthetic customers:** CTGAN and TVAE compared with SDMetrics; TVAE selected and expanded to 10,000 customers over 216 months.
6. **Interest-rate scenarios:** Bank Rate shocked from −2 to +3 percentage points with other inputs held at baseline; the trained models predict each product's change.

---

## Dashboard

A 9-page **Next.js 14 / React** dashboard on a **FastAPI** backend with a SQLite database. Pages: overview, historical data, EDA, time series, predictive models, economic regime, synthetic data, scenario stress testing, and reports (downloadable executive summary). Includes user login and registration.

---

## Repository structure

```text
├── backend/              FastAPI app: routers (historical, eda, timeseries, predict,
│                         logistic, synthetic, customer, scenario, reports, auth) and services
├── frontend/             Next.js dashboard (src/app/dashboard/* pages, components, API client)
├── RAW_DATA/             original Bank of England and ONS downloads
├── CLEANED DATA/         cleaned series and FINAL_DS.csv (216 × 13)
├── python files/         notebooks: eda, TimeSeries, five product models, logistic_regression
├── synthetic_bank/       Synthetic_Bank.ipynb (CTGAN/TVAE), saved models (.pkl), outputs
├── SYNTHETIC_OUTPUT/     synthetic bank, SDMetrics reports, scenario results
├── package.json          runs backend and frontend together
└── run_terminal.bat      Windows shortcut for npm run dev
```

---

## How to run

Requires Python 3.10+ and Node.js 18+.

```bash
git clone https://github.com/jonessachinvishva/synthetic-bank-risk-analysis.git
cd synthetic-bank-risk-analysis

python -m venv .venv
.venv\Scripts\activate          # Windows
# source .venv/bin/activate     # macOS / Linux
pip install -r backend/requirements.txt

npm install
npm --prefix ./frontend install
npm run dev
```

- Dashboard: http://localhost:3000
- API docs: http://localhost:8000/docs

---

## Tools

Python (pandas, NumPy, scikit-learn, XGBoost, statsmodels, SDV: CTGAN/TVAE, SDMetrics), Jupyter, FastAPI, SQLite, Next.js, React, TypeScript, Tailwind CSS, Recharts, Git/GitHub.

---

## My contribution

I am Jones Sachin Vanathu Chinnappan. In a team of four, I:

- took primary responsibility for collecting the historical banking and economic data from the Bank of England, ONS and other sources
- cleaned, preprocessed and integrated the sources into the 216-month dataset with Saketh
- took primary responsibility for the interest-rate shock analysis, testing the six rate-change scenarios
- built all dashboard pages with Saketh and connected them to the backend API

## Team

Saketh Pakala Sivasubramanyam · Sharma Murali Christian · Jones Sachin Vanathu Chinnappan · Nilesh Anand

Supervisor: Dawei Hao · School of Computing and Mathematical Sciences, University of Leicester

<!-- No licence file is in the repo. Agree one with your team before adding it. -->
