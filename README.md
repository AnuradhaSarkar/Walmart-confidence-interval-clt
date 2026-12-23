# Walmart: Confidence Intervals and Central Limit Theorem

## Business problem
Analyse Walmart Black Friday purchase behaviour, using sampling distributions and confidence intervals to compare average transaction spending across customer groups.

## Tools and concepts
Python, Pandas, NumPy, Matplotlib, Seaborn, Central Limit Theorem, Sampling, Confidence Intervals

## Key findings
- The dataset contains 550,068 transactions and 5,891 unique customers.
- Average purchase amount is approximately 9,264; the distribution is right-skewed.
- Male transactions have a higher mean purchase amount than female transactions in this sample (approximately 9,438 vs. 8,735).
- The notebook demonstrates how sample-mean distributions narrow as sample size increases and compares confidence intervals across gender, marital status, and age groups.

## Notebook
Open [`analysis.ipynb`](analysis.ipynb) to review the complete analysis, code, visualisations, and conclusions.

## How to run
1. Open `analysis.ipynb` in [Google Colab](https://colab.research.google.com/) or Jupyter Notebook.
2. Install the required Python libraries if they are not already available: `pandas`, `numpy`, `matplotlib`, `seaborn`, `scipy`, and `statsmodels` (as needed by the notebook).
3. Make the dataset available at the path used in the notebook, or update the data-loading cell.
4. Run the notebook from top to bottom.

## Dataset notes
The notebook downloads `walmart_data.csv` using `gdown`. Run in Google Colab or update the download and file path cells for your environment.

## Scope
This repository contains an educational case-study analysis. Findings describe the supplied dataset and should not be interpreted as causal conclusions.
