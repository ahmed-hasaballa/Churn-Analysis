# Customer Churn Analysis

Exploratory data analysis of **440,000+ telecom customers** to understand which customer behaviours are linked to churn (customers leaving the company).

## Dataset

- **Source:** Kaggle customer churn dataset (`customer_churn_dataset-training-master.csv`)
- **Size:** 440,833 rows × 12 columns
- **Columns:** Age, Gender, Tenure, Usage Frequency, Support Calls, Payment Delay, Subscription Type, Contract Length, Total Spend, Last Interaction, Churn (target), CustomerID

The CSV file is not included in this repository. Download it from Kaggle and place it next to the notebook.

## Tools

Python · Pandas · NumPy · Matplotlib · Seaborn · scikit-learn · Jupyter Notebook

## Workflow

1. **Data cleaning**
   - Found and dropped 1 empty row (440,832 rows remain)
   - Checked duplicates: none found
   - Dropped `CustomerID`, which carries no analytical value
   - Checked every numerical column for outliers with box plots
2. **Exploratory Data Analysis**
   - **Univariate:** distribution of every numerical and categorical column
   - **Bivariate:** churn compared across Gender, Subscription Type, Contract Length, and every numerical feature
   - **Multivariate:** correlation heatmap across all features
3. **Preprocessing**
   - Scaled numerical features to [0, 1] with `MinMaxScaler`
   - Encoded categorical columns with `LabelEncoder`

## Key Findings

- **Subscription types are evenly split:** Standard 149,128 · Premium 148,678 · Basic 143,026
- **Monthly contracts are the least common:** Annual 177,198 · Quarterly 176,530 · Monthly 87,104
- **Support Calls** show clear spikes; customers who call support often are a likely churn risk, as frequent calls usually signal dissatisfaction.
- **Payment Delay** forms separate clusters of on-time and late payers; repeated delays can point to dissatisfaction or financial strain.
- **Last Interaction:** customers who have not interacted recently are a target for retention campaigns.
- **Usage Frequency:** low-usage customers may not see value in the service, while high-usage customers are good candidates for upselling.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook "churn analysis.ipynb"
```

Update the `pd.read_csv(...)` path in the notebook to point to where you saved the CSV.

## Author

**Ahmed Samir**, Data Analyst · [LinkedIn](https://www.linkedin.com/in/ahmed-samir-897a92367/)
