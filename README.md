# Retail Transaction Data Cleaning and Quality Validation

## Project Overview

This project focuses on cleaning and validating a fictional retail transaction dataset using Python and Pandas.

The objective was to identify data quality issues, remove exact duplicate records, handle invalid dates and missing prices, separate unreliable records, and generate a clean dataset suitable for further analysis.

The project follows a reproducible data cleaning workflow while preserving the original raw dataset.

## Project Objectives

- Inspect the dataset and understand its structure.
- Identify and remove exact duplicate records.
- Check for repeated order IDs.
- Detect invalid or missing transaction dates.
- Identify missing unit prices.
- Standardize category values by removing unnecessary whitespace.
- Separate valid records from quarantined records.
- Calculate transaction revenue for non-returned transactions.
- Generate a data quality log.
- Validate the cleaned dataset using defined test cases.

## Tools and Technologies

- **Python** – Data processing and cleaning
- **Pandas** – Data manipulation and validation
- **NumPy** – Conditional calculations
- **Jupyter Notebook** – Implementation and documentation

## Dataset Description

The project uses a fictional retail sales transaction dataset containing 525 original records and 8 columns.

| Column | Description |
|---|---|
| order_id | Unique transaction identifier |
| date | Transaction date and time |
| region | Fictional sales region |
| category | Product category |
| quantity | Number of units purchased |
| unit_price | Selling price per unit |
| unit_cost | Cost per unit |
| returned | Indicates whether the transaction was returned (1 = Yes, 0 = No) |

## Data Cleaning Workflow

### 1. Data Loading and Inspection
- Loaded the original CSV file using Pandas.
- Preserved the original dataset.
- Created a separate working copy.
- Inspected records, columns, and data types.

### 2. Duplicate Removal
- Identified 25 exact duplicate rows.
- Removed duplicates while retaining the first occurrence.
- Checked for repeated order IDs after deduplication.

### 3. Date Validation
- Converted transaction dates into Pandas datetime format.
- Used error handling to identify invalid dates.
- Identified 10 records with invalid or missing dates.

### 4. Missing Value Handling
- Identified 8 records with missing unit prices.
- Quarantined records with invalid dates or missing unit prices rather than silently deleting them.

### 5. Data Standardization
- Removed unnecessary leading and trailing whitespace from category values.

### 6. Data Segregation
Separated the dataset into:
- **Clean dataset:** Records that passed the defined validation rules.
- **Quarantined dataset:** Records containing invalid dates, missing unit prices, or both.

### 7. Revenue Calculation

Calculated revenue for valid, non-returned transactions using:

`Revenue = Quantity × Unit Price`

Returned transactions were assigned zero revenue.

### 8. Data Quality Logging
Generated a data quality log to document identified issues, affected records, and cleaning actions.

## Final Data Quality Results

| Metric | Result |
|---|---:|
| Original records | 525 |
| Exact duplicate rows removed | 25 |
| Records after deduplication | 500 |
| Invalid or missing dates | 10 |
| Missing unit prices | 8 |
| Unique quarantined records | 17 |
| Clean records | 483 |
| Remaining exact duplicates | 0 |

**Note:** One record contained both an invalid date and a missing unit price. Therefore, 10 + 8 issue occurrences resulted in 17 unique quarantined records.

### Record Reconciliation

`Clean Records + Quarantined Records = Deduplicated Records`

`483 + 17 = 500`

All records were accounted for after deduplication.

## Validation and Testing

The cleaned dataset was validated using the following checks:

| Test Case | Expected Result | Observed Result |
|---|---:|---:|
| Remaining exact duplicates | 0 | 0 |
| Missing dates in clean dataset | 0 | 0 |
| Missing unit prices in clean dataset | 0 | 0 |
| Record reconciliation | 500 | 500 |

All four validation checks passed successfully.

## Repository Structure

```text
Retail-Transaction-Cleaning/
│
├── retail-sales-raw.csv
├── retail-sales-clean.csv
├── quarantined-records.csv
├── data-quality-log.csv
├── retail_transaction_cleaning.ipynb
├── README.md
│
└── screenshots/
    ├── validation-results.png
    ├── data-quality-log.png
    └── cleaning-summary.png
```

## How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries:

```bash
pip install pandas numpy jupyter
```

3. Open Jupyter Notebook:

```bash
jupyter notebook
```

4. Open `retail_transaction_cleaning.ipynb`.
5. Ensure the original CSV file is in the expected working directory.
6. Run all notebook cells from top to bottom.
7. Review the generated clean dataset, quarantined records, and data quality log.

## Assumptions and Limitations

- The dataset contains fictional retail transaction records.
- Exact duplicate rows are removed while preserving the first occurrence.
- Records with invalid or missing dates and missing unit prices are quarantined.
- Other fields are not automatically corrected unless specified in the cleaning workflow.
- Returned transactions are assigned zero revenue.
- The project focuses on data cleaning and validation, not predictive modeling or advanced business analysis.

## Key Learnings

Through this project, I gained practical experience in:

- Data quality assessment and validation.
- Handling duplicates and missing values.
- Date parsing and error handling.
- Data cleaning using Pandas and NumPy.
- Separating invalid records for further investigation.
- Maintaining data quality logs.
- Building reproducible data processing workflows.

## Conclusion

This project demonstrates a structured approach to preparing raw transaction data for analysis. By identifying data quality issues, applying appropriate cleaning rules, maintaining quarantined records, and validating the final output, the workflow ensures better data reliability and traceability.

**Project Status: Completed**
