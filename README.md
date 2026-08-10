# Credit Card Default Risk Analysis

Analysis of credit card default risk using financial, demographic, and
behavioral data from credit card clients in Taiwan (dataset "Default of
Credit Card Clients", UCI Machine Learning Repository).

## Authors 
- Angie Daniela Sarmiento Briceño
- Gustavo Reynoso Díaz
- Liceth Katherine Forero Tusarma
- Santiago Hernández Riano
- Yovanni Rojas Cardona

**Course:** Data Analytics | University of Niagara Falls

## Objective
Identify patterns in repayment history, credit limits, and billing amounts
that can help predict a client's probability of default.

## Research Questions
- How does previous repayment behavior influence the risk of credit card
  default among clients?
- Which financial variables (bill amounts, payment amounts, credit limits)
  are most strongly associated with default risk?

## Dataset
- 30,000 observations, 24 explanatory variables + 1 binary target variable
- Source: UCI Machine Learning Repository
- No missing values

## Repository Structure
notebooks/ → Python code (EDA, statistical analysis, models)
data/ → Original dataset and cleaned dataset
reports/ → Full report in PDF

## Methodology
1. Data preparation and cleaning (column renaming, feature engineering such
   as AVG_REPAYMENT_STATUS, MAX_REPAYMENT_DELAY, etc.)
2. Exploratory data analysis and visualization (Matplotlib, Seaborn, Tableau)
3. Preliminary statistical analysis and correlation matrix
4. Predictive models: Logistic Regression, Decision Tree, Random Forest

## Key Results
| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|---|---|---|---|---|---|
| Logistic Regression | 0.680 | 0.367 | 0.620 | 0.461 | 0.708 |
| Decision Tree | 0.771 | 0.484 | 0.552 | 0.516 | 0.757 |
| Random Forest | 0.783 | 0.508 | 0.586 | 0.544 | **0.776** |

Random Forest achieved the best overall performance. Recent repayment
status (PAY_0) and maximum repayment delay (MAX_REPAYMENT_DELAY) are the
strongest predictors of default.

## Tools Used
Python (pandas, scikit-learn, matplotlib, seaborn), Tableau

## Next Steps
Hyperparameter tuning, class imbalance handling (SMOTE), testing
XGBoost/Gradient Boosting.
