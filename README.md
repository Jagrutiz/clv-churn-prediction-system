# 📊 Customer Lifetime Value (CLV) & Churn Prediction System

An end-to-end data science pipeline for a telecom company — combining SQL feature engineering, machine learning, and business intelligence to identify at-risk customers and prioritize retention efforts based on revenue impact.

## 🎯 Business Problem

Telecom companies lose significant revenue to customer churn. This project builds a system to:
1. Predict which customers are likely to churn
2. Estimate each customer's lifetime value (CLV)
3. Prioritize retention efforts on customers who are both **high-risk** and **high-value**

## 🛠️ Tech Stack

- **Python** (pandas, scikit-learn, matplotlib, seaborn) — data processing & ML
- **SQL** (SQLite) — feature engineering
- **Power BI** — interactive business dashboard
- **Jupyter Notebook** — development environment

## 📁 Project Structure
clv-churn-project/
├── data/
│ ├── raw/ # Original Kaggle dataset
│ └── processed_features.csv # Cleaned, feature-engineered data
├── notebooks/
│ ├── 01_data_exploration.ipynb # Data loading & inspection
│ ├── 02_feature_engineering.ipynb # SQL-based RFM feature creation
│ └── 03_modeling.ipynb # ML training, evaluation, CLV calc
├── sql/
│ └── telco_churn.db # SQLite database
├── outputs/
│ └── clv_churn_predictions.csv # Final scored dataset (all customers)
└── powerbi/
└── clv_churn_dashboard.pbix # Interactive dashboard


## 🔄 Pipeline Overview

### 1. Data Sourcing
Used the [Telco Customer Churn dataset](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) (7,043 customers, 21 features).

### 2. Feature Engineering (SQL)
Loaded raw data into SQLite and engineered features adapted from the RFM (Recency, Frequency, Monetary) framework for a subscription business context:
- **Frequency** → count of active services per customer
- **Monetary** → average monthly revenue
- **Recency proxy** → contract commitment level
- **Tenure segments** → New / Established / Loyal / Veteran

### 3. Predictive Modeling
Trained and compared two classifiers:

| Model | ROC-AUC |
|---|---|
| Random Forest | 0.845 |
| Logistic Regression | 0.841 |

Random Forest was selected as the primary model (better handling of non-linear relationships, provides feature importance).

**CLV Calculation:**
CLV = Monthly Revenue × Expected Lifespan
Expected Lifespan = 1 / Churn Probability (capped at 60 months)


### 4. Business Intelligence Dashboard (Power BI)
Interactive dashboard featuring:
- **KPI cards**: Total Revenue at Risk ($452.92K), Customers at Risk (3,000+), Avg Churn Probability, High-Risk High-Value Customer Count (218)
- **Prioritized action table**: sorted by Revenue at Risk
- **Churn driver charts**: by Contract type and Payment Method

## 🔑 Key Findings

- **Month-to-month contracts** churn at 62% average probability vs. just 9% for two-year contracts
- **Electronic check** payment method customers churn at 62% — roughly double any other payment method
- **218 customers** are simultaneously high-risk and above-median value — the priority retention list
- Total identified revenue at risk: **$452,920**

## 🚀 How to Run

1. Clone this repo
2. Set up environment:
python -m venv venv
venv\Scripts\activate
pip install pandas numpy scikit-learn matplotlib seaborn jupyter sqlalchemy openpyxl

3. Run notebooks in order: `01_data_exploration.ipynb` → `02_feature_engineering.ipynb` → `03_modeling.ipynb`
4. Open `powerbi/clv_churn_dashboard.pbix` in Power BI Desktop, refresh data source

## 📸 Dashboard Preview

*(Add a screenshot of your Power BI dashboard here)*

## 👤 Author

Jagruti Zunjarrao — [GitHub](https://github.com/Jagrutiz)