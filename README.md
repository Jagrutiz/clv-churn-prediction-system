# Customer Lifetime Value (CLV) & Churn Prediction System

An end-to-end data science project for a telecom company. It combines SQL feature engineering, machine learning and a Power BI dashboard to find customers who are likely to leave, and to focus retention work on those who are also the most valuable.

## Business Problem

Telecom companies lose a lot of revenue when customers leave. This project:

1. Predicts which customers are likely to churn
2. Estimates each customer's lifetime value (CLV)
3. Prioritises retention work on customers who are both **high-risk** and **high-value**

## Results at a Glance

| Item | Result |
|---|---|
| Customers analysed | 7,043 |
| Best model | Random Forest, ROC-AUC **0.845** (held-out test set) |
| Customers at risk (churn probability ≥ 50%) | **2,875** |
| High-risk, high-value customers | **218** |
| Revenue at risk (model estimate) | **$452,924** |

High-risk means a predicted churn probability of 50% or more. High-value means a predicted CLV at or above the median ($164).

## Tech Stack

- **Python** (pandas, scikit-learn, matplotlib, seaborn): data processing and machine learning
- **SQL** (SQLite): feature engineering
- **Power BI**: interactive business dashboard
- **Jupyter Notebook**: development

## Pipeline

### 1. Data
The [Telco Customer Churn dataset](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) from Kaggle (7,043 customers, 21 features).

### 2. Feature Engineering (SQL)
The raw data was loaded into SQLite. Features were adapted from the RFM (Recency, Frequency, Monetary) framework for a subscription business:
- **Frequency:** number of active services per customer
- **Monetary:** average monthly revenue
- **Recency proxy:** contract commitment level
- **Tenure segments:** New / Established / Loyal / Veteran

### 3. Predictive Modelling
Two classifiers were trained and compared on a held-out test set:

| Model | ROC-AUC |
|---|---|
| Random Forest | 0.845 |
| Logistic Regression | 0.841 |

Random Forest was chosen as the main model. It handles non-linear relationships and gives feature importance.

**CLV and revenue at risk (simplified):**

```
Expected Lifespan (months) = 1 / Churn Probability
                             (churn probability floored at 2%, so lifespan is at most 50 months)
CLV = Monthly Revenue x Expected Lifespan
Revenue at Risk = CLV x Churn Probability
```

### 4. Dashboard (Power BI)
The dashboard was built in Power BI Desktop from `outputs/clv_churn_predictions.csv`. It has:
- **KPI cards:** total revenue at risk ($452.9K), customers at risk (2,875), average churn probability (0.41), and high-risk, high-value customers (218)
- **Priority action table** of at-risk customers, sorted by revenue at risk
- **Churn driver charts** by contract type and payment method
- **Contract slicer** to filter the page

![Dashboard](powerbi/dashboard.png)

## Key Findings

- **Month-to-month contracts** have an average predicted churn probability of 62%, against 9% for two-year contracts.
- **Electronic check** customers have an average predicted churn probability of 62%, roughly double any other payment method.
- **218 customers** are both high-risk and above the median in value. This is the priority list for retention.
- Total revenue at risk is estimated at **$452,924**.

## Limitations

- The dataset is a single snapshot with no dates, so "recency" is approximated from contract type.
- The CLV formula is simplified. It assumes the churn probability stays constant over time.
- Revenue at risk is a model-based estimate, not revenue that was actually lost.
- The percentages above are average predicted probabilities, not observed churn rates.
- Scores for the dashboard were generated for all 7,043 customers, including those used to train the model. The ROC-AUC of 0.845 is measured on a held-out test set only, so the dashboard figures are slightly optimistic compared with predictions on unseen customers.

## Project Structure

```
data/
  raw/                          # original Kaggle dataset
  processed_features.csv        # cleaned, feature-engineered data
notebooks/
  01_data_exploration.ipynb     # data loading and inspection
  02_feature_engineering.ipynb  # SQL-based RFM feature creation
  03_modeling.ipynb             # model training, evaluation, CLV
sql/
  telco_churn.db                # SQLite database
outputs/
  clv_churn_predictions.csv     # scored dataset for all customers
powerbi/
  clv_churn_dashboard.pbix      # Power BI dashboard
  dashboard.png                 # dashboard screenshot
```

## How to Run

1. Clone this repo.
2. Set up the environment:
   ```
   python -m venv venv
   venv\Scripts\activate
   pip install pandas numpy scikit-learn matplotlib seaborn jupyter sqlalchemy openpyxl
   ```
3. Run the notebooks in order: `01_data_exploration.ipynb`, then `02_feature_engineering.ipynb`, then `03_modeling.ipynb`.
4. Open `powerbi/clv_churn_dashboard.pbix` in Power BI Desktop to explore the dashboard.

## Author

Jagruti Zunjarrao
[GitHub](https://github.com/Jagrutiz) · [LinkedIn](https://www.linkedin.com/in/jagruti-zunjarrao-b89b90339) · jagrutizunjarrao31@gmail.com
