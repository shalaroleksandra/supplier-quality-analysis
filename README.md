# Supplier Analysis: Quality, Speed and Costs

## Question
Which suppliers should be audited first?

## Data
[Supply Chain Analysis (Kaggle)](https://www.kaggle.com/datasets/harshsingh2209/supply-chain-analysis):
100 SKUs, 5 suppliers, 24 columns. No official documentation, probably synthetic data.

## Key findings
- Supplier 4 fails 67% of inspections versus 29% for the other suppliers
  (adjusted p = 0.027): the first audit candidate.
- Average defect rate, speed and costs show no significant differences between suppliers.
- Product type does not appear to explain Supplier 4's failures.

![Inspection results by supplier](inspection_results.png)

## Recommendation
Audit Supplier 4 first. Defect rates, speed and costs give no reason to prioritise
any other supplier.

## Methods
Python (pandas, scipy, matplotlib, seaborn): data checks, group comparisons, Fisher's exact
test, Kruskal–Wallis test, Bonferroni correction.

## Limitations
- 15–27 SKUs per supplier: small real differences could go undetected.
- 6 of Supplier 4's inspections are still pending; other suppliers have many more pending
  (Supplier 3: 10 of 15), so the ranking could change.
- The data does not explain why Supplier 4 fails more.
- Probably synthetic data; column meanings are assumptions (see the notebook).

## Next steps
- Obtain dated, batch-level inspection data and wait for pending inspections to finish.
- Audit Supplier 4's inspection criteria and its haircare production process.
- Repeat the analysis on a larger, documented dataset.

## How to run
1. `pip install pandas numpy matplotlib seaborn scipy kagglehub jupyter`
2. Open `supply_chain.ipynb` and run all cells (the dataset downloads from Kaggle).