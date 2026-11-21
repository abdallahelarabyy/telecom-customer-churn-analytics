# Telecom Customer Churn Analytics

An end-to-end, AI-assisted data analytics project: from raw data to a predictive model and an interactive Power BI dashboard that tells a telecom company **who is leaving, why, what it costs, and who to call next**.

![Executive Overview](Figures/dashboard/1-overview.png)

## The business problem

A California telecom company lost **28.4%** of its customers with a known outcome in Q2 2022: **1,869 customers** and **$139,113 of monthly revenue** (31.9%). Leadership needs to know:

1. Which customers churn, and what drives it?
2. Why do they leave?
3. Can we predict churn early enough to act?
4. What should we do about it?

## Dataset

[Maven Analytics: Telecom Customer Churn](https://mavenanalytics.io/data-playground) (public domain). 7,043 customers × 38 columns: demographics, location, services, contract, billing, revenue, and customer status (Stayed / Churned / Joined) with churn category and reason. It has real data-quality work to do: 30,849 missing values (mostly structural), 120 negative monthly charges, and skewed, outlier-heavy columns.

## Workflow

| Phase | Notebook / file | What it does | Output |
|---|---|---|---|
| 1. Cleaning | `Notebooks/01_data_cleaning.ipynb` | Profiles the data, proves every missing-value pattern before filling it, fixes 120 negative charges, treats outliers (IQR capping + flags), runs 7 consistency checks, engineers 15 features, logs every action | `Cleaned Data/telecom_churn_clean.csv` (7,043 × 53), `cleaning_log.csv` (27 actions) |
| 2. EDA | `Notebooks/02_eda.ipynb` | KPIs, histograms, bar, line and scatter charts, correlation, segment heatmap | 19 figures, `eda_key_findings.csv` |
| 3. Modeling | `Notebooks/03_modeling.ipynb` | Logistic Regression, Decision Tree, Random Forest, Linear Regression (0.5 threshold) and SVM in scikit-learn pipelines; accuracy, confusion matrix, ROC-AUC, 5-fold CV; robustness check; scores every customer | `model_comparison.csv`, `churn_predictions.csv`, `Models/churn_model.joblib` |
| 4. AI insights | `Notebooks/04_ai_insights.ipynb` | Automatic insight engine (ranks every segment by business impact and writes the insights) + Generative-AI narrative and recommendations | `AI Insights/ai_insights.md`, `ai_insights.csv` |
| 5. Dashboard | `Power BI/Telecom Churn Dashboard.pbix` | 6-page interactive Power BI report with KPIs, slicers, drill-down, model performance and predictive risk | dashboard + `Figures/dashboard/` |

## Key insights

| Area | Finding |
|---|---|
| Contract | Month-to-month customers churn at **51.7%** vs **2.6%** on two-year contracts, and cause 87% of the lost monthly revenue |
| Tenure | **77.2%** of customers in their first 6 months left |
| Product | Fiber Optic, the premium product, churns at **42.1%**; month-to-month fiber customers at **61.6%** |
| Offers | Offer E customers churn at **67.6%** (Offer A: 6.7%) |
| Services | Online Security cuts churn from **44.7% to 15.0%**; Premium Tech Support from 44.5% to 15.5% |
| Reasons | Competitors cause **45%** of churn (better devices, better offers) |
| Geography | San Diego churns at **66.5%**; 152 of its 185 churners left for a competitor |
| No effect | Gender (28.7% vs 28.1%) |

## Model results

| Model | Test accuracy | Precision | Recall | ROC-AUC | 5-fold CV |
|---|---|---|---|---|---|
| **Random Forest** | **86.9%** | 84.3% | 66.0% | **0.924** | **87.5%** |
| SVM | 85.2% | 75.4% | 71.1% | 0.908 | 85.5% |
| Linear Regression (0.5 threshold) | 84.5% | 74.7% | 68.7% | 0.902 | 84.9% |
| Decision Tree | 84.1% | 80.2% | 58.6% | 0.900 | 85.5% |
| Logistic Regression | 83.6% | 72.6% | 67.9% | 0.913 | 85.4% |

Baseline (always predict "Stayed"): **71.6%**. All five models beat it; Random Forest wins by **+15.3 points**.

**Robustness check:** the data contains no customer with 1–3 months of tenure labelled "Stayed" (they are all Churned or Joined), which makes short tenure an easy rule and inflates accuracy. On customers with 4+ months, Random Forest still reaches 86.2% against a 78.8% baseline. For the same reason, the 454 new (Joined) customers are not scored.

![Model Performance](Figures/dashboard/4-model-performance.png)

## Recommendations

1. Move month-to-month customers onto 1- and 2-year contracts (loyalty discount or device upgrade).
2. Launch a first-6-months onboarding programme.
3. Fix the Fiber Optic experience (price and reliability vs competitors).
4. Bundle Online Security + Premium Tech Support for the first 3 months.
5. Counter competitor offers, starting in San Diego.
6. Redesign or retire Offer E.
7. Use the model's call list every month: **143 active high-risk customers, $12,360 per month**.
8. Grow the referral programme (2+ referrals: 5.7% churn vs 38.8%).

## The dashboard

| Page | What it shows |
|---|---|
| Overview | KPI cards (incl. **Model Accuracy**), churn by contract, churn over the customer lifetime, status mix, revenue lost |
| Churn Drivers | Drill-down Contract → Internet Type → Offer, contract × internet heatmap, add-on services, tenure, dependents |
| Why Customers Leave | Churn category → reason drill-down, revenue lost by reason, cities ranked, category by contract |
| Model Performance | Accuracy card with baseline and lift, accuracy by model, confusion matrix (model slicer), all metrics, feature importance |
| Risk Explorer | Risk levels vs outcome, risk by contract, churn probability by tenure, retention call list |
| AI Insights | Executive summary, ranked insights, recommendations and limitations |

| | |
|---|---|
| ![Churn Drivers](Figures/dashboard/2-churn-drivers.png) | ![Why Customers Leave](Figures/dashboard/3-why-customers-leave.png) |
| ![Risk Explorer](Figures/dashboard/5-risk-explorer.png) | ![AI Insights](Figures/dashboard/6-ai-insights.png) |

## Project structure

```
Telecom Churn Analysis/
├── Raw Data/            original CSVs (never edited)
├── Notebooks/           01_data_cleaning → 02_eda → 03_modeling → 04_ai_insights
├── Cleaned Data/        clean dataset, cleaning log, model outputs and predictions
├── Figures/             28 analysis charts + dashboard screenshots
├── AI Insights/         insight report, insights table, AI assistance log
├── Models/              trained Random Forest pipeline (created by notebook 03, not in the repo)
├── Power BI/            Telecom Churn Dashboard.pbix
└── Presentation/        slide deck (.pptx and .pdf)
```

## How to run it

1. Install Python 3.10+ and the packages: `pip install -r requirements.txt`
2. Run the notebooks in order: `01` → `02` → `03` → `04`. Notebook 03 also recreates `Models/churn_model.joblib`, which is not stored in the repo (28 MB).
3. Open `Power BI/Telecom Churn Dashboard.pbix` in Power BI Desktop. The report opens with its data already loaded. Before you click **Refresh** on another computer, go to **Transform data → Edit parameters** and set **DataFolder** to the folder you cloned the project into (ending with `\`).
4. In Power BI Desktop, hold **Ctrl** while clicking the page buttons in the header (no Ctrl needed in reading view or the Power BI service).

## AI assistance

Generative AI (Claude, Anthropic) was used as an assistant throughout: to recommend cleaning rules and flag anomalies, plan the charts, design the modeling pipeline (it flagged the leakage columns and the tenure labelling trap), and draft the narrative and recommendations. Every suggestion was verified against the data in the notebooks, and every number in the AI text is inserted from calculated variables. See `AI Insights/ai_assistance_log.md`.

## Tools

Python (pandas, NumPy, matplotlib, seaborn, scikit-learn) · Jupyter in VS Code · Power BI Desktop (Power Query, DAX) · Generative AI (Claude)
