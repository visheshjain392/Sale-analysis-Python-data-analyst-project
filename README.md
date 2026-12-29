# Diwali Sales Analysis with Python

An exploratory sales-analysis portfolio exercise using pandas, NumPy, Matplotlib and Seaborn. The notebook illustrates data cleaning and comparisons of recorded amounts and order totals across customer groups, states and product categories.

## Repository contents
- [Diwali_Sales_Analysis.ipynb](Diwali_Sales_Analysis.ipynb): analysis and saved notebook outputs.
- `Diwali Sales Data.csv`: input file referenced by the notebook. Dataset source, licensing and provenance have not been independently verified.

## Local setup

```bash
git clone https://github.com/visheshjain392/Sale-analysis-Python-data-analyst-project.git
cd Sale-analysis-Python-data-analyst-project
python -m pip install numpy pandas matplotlib seaborn notebook
jupyter notebook Diwali_Sales_Analysis.ipynb
```

Run cells in order with Python 3. The CSV is read from the repository root. Dependency versions are not pinned. Execution against the original dataset and a native Jupyter browser session has not been verified.

## Analysis in the notebook

- Inspect shape, schema and missing values; remove two unused columns and rows with missing values; convert `Amount` to integer.
- Plot record counts by gender, age group, marital status, occupation and product category.
- Aggregate recorded amounts by gender, age group, state, marital status and gender, occupation and product category.
- Rank the top 10 states and products by recorded order totals, and top states/categories by recorded amounts.

## Reproducibility check (fictional data, 29 December 2026)

All 28 unchanged code cells ran in order against a six-row synthetic CSV in an isolated IPython terminal shell. Fourteen figures were generated and eight independent assertions passed, including row/column cleanup and totals by state, gender and product. Environment: Python 3.12.16, pandas 2.2.3, NumPy 2.3.5, Matplotlib 3.10.8, Seaborn 0.13.2 and IPython 9.19.1. This is a controlled synthetic check, not execution against the repository's original CSV.

## Interpretation and limitations

Record counts are not necessarily unique customers. Converting `Amount` to an integer discards fractional amounts in the synthetic check. The existing `df.rename(...)` call does not persist a renamed column because it is not assigned back. This exploratory notebook does not implement duplicate removal, monthly trend analysis, a correlation heatmap or a validated profitability model. Saved outputs are historical; they are not a fresh rerun, client results or causal evidence. Verify input provenance and permission before reusing the dataset or outputs.

**Vishesh Jain** · Python / SQL / Power BI / Excel
