
# Who Deserves the Next Retention Dollar?
### Scoring and Targeting Customers by Repeat-Purchase Potential

**Author:** Pratima Gurung  
**Graduate Capstone Project | Marketing Analytics and Insights**

## Project Overview

The goal of this project is to help an online retailer identify which customers to prioritize for retention offers based on their repeat-purchase probability and historical spending.

Instead of offering discounts to every customer, this project explores how customer segmentation, predictive modeling, and financial analysis can support better retention decisions.

## Dataset

I used the Online Retail II dataset from the UCI Machine Learning Repository, which contains transaction records from a UK-based online retailer between 2009 and 2011.

- Original transaction records: 1,067,371
- Cleaned transaction records: 805,549
- Customers analyzed: 5,281

[Dataset Source](https://archive.ics.uci.edu/dataset/502/online+retail+ii)

## Project Methodology

The project was divided into four main steps:

1. **Data Cleaning and RFM Segmentation:** Cleaned transaction data and grouped customers based on recency, frequency, and monetary value.
2. **Predictive Modeling:** Developed a logistic regression model to predict repeat purchases within 90 days using time-based evaluation.
3. **Retention Targeting:** Compared different customer selection strategies based on historical spending and predicted non-repeat risk.
4. **Financial Analysis:** Evaluated potential campaign margins under different assumptions.

## Key Findings

- Champions represented 15.6% of customers but accounted for 58.3% of historical spending.
- The logistic regression model achieved a ROC-AUC of 0.775.
- The highest-ranked decile had a repeat-purchase rate of 90.9%, compared to 43.4% overall.
- The model underestimated repeat-purchase probabilities.
- A combined targeting strategy identified 501 potential retention pilot candidates.
- Financial results showed that targeted retention is not always more profitable than random targeting.

## Business Recommendation

I recommend conducting a randomized controlled retention pilot before launching a large-scale campaign.

Predicting which customers will purchase again is different from predicting which customers will respond to a retention offer. Further testing is needed to measure actual campaign effectiveness and profitability.

## Tableau Dashboards

I developed four interactive dashboards to present the project findings:

- Customer Overview
- Model Performance
- Retention Targeting Strategies
- Campaign Economics

[View Interactive Tableau Dashboards](https://public.tableau.com/app/profile/pratima.gurung3511/viz/Retention_Scoring_Capstone/01-CustomerOverview)

## Project Notebooks

| Notebook | Description |
|---|---|
| `01_data_cleaning_rfm.ipynb` | Data cleaning and customer segmentation |
| `02_repeat_purchase_model.ipynb` | Predictive modeling and evaluation |
| `03_retention_targeting_economics.ipynb` | Targeting strategies and financial analysis |

## Tools Used

- Python
- Pandas and NumPy
- Scikit-learn
- Matplotlib
- Jupyter Notebook
- Tableau Public
- GitHub

## How to Run the Project

1. Clone or download this repository.
2. Download the Online Retail II dataset.
3. Install the required Python libraries.
4. Place the dataset in the appropriate data folder.
5. Run the three Jupyter notebooks in numerical order.

Raw data and customer-level outputs are excluded from the public repository.

## Limitations

- The dataset represents one retailer and a historical time period.
- Historical spending is used as a proxy for customer value.
- The model predicts repeat purchases, not responses to retention offers.
- Financial results are based on hypothetical campaign assumptions.