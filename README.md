# S&P 500 Portfolio Analysis

A Monash University academic group project exploring historical equity data, portfolio construction and the relationship between risk and return. We used Python to clean and explore stock prices, investigate sector behaviour, and compare Minimum Variance and Maximum Return portfolios with benchmark and machine-learning extensions.

## My contribution

My contribution focused on exploratory data analysis, data preparation and the Minimum Variance Portfolio. Other team members developed additional strategies and sections of the group report. The full notebook and report represent our team's work.

## Project files

- [Stock.ipynb](Stock.ipynb) — our original group-analysis notebook, prepared for public viewing. It includes the code for data cleaning, exploratory analysis, sector classification, portfolio optimisation, backtesting and regression/classification experiments.
- [Group report](Quantitative%20Portfolio%20Optimization%20Report.pdf) — the original analysis, figures, findings and team credits.
- [requirements.txt](requirements.txt) — Python packages identified from the notebook imports.
- [Data notes](data/README.md) — required input and local setup.

## Analysis

1. Filter historical US equity identifiers, inspect missing data and convert prices to returns.
2. Explore stock-level return distributions, volatility, risk-return relationships and sector correlations.
3. Use optimisation and constraints to construct and compare portfolio allocations.
4. Compare equal-weight, optimised-weight and dynamic strategies using a historical evaluation period.
5. Explore regression and classification as extensions to the portfolio analysis.

The notebook defines a training period from September 1993 through 1 January 2013 and a later evaluation period through 31 July 2019.

## Running the notebook

The notebook requires the original historical adjusted-price file, `adjprice.csv`, in the project root. This file is not redistributed. With authorised access to the input, install dependencies with `pip install -r requirements.txt`, then open the notebook in Jupyter. The sector-mapping section uses external services and may take time. An optional OpenFIGI API key can be supplied through the `OPENFIGI_API_KEY` environment variable; no credential is committed.

This public copy retains the team's original analytical logic and written interpretations. Stored notebook outputs were cleared to avoid sharing restricted input-derived records, and the embedded credential was removed. An unused Colab-only import was also removed. The project has not been rerun for this publication; the dependency list is not a tested or pinned environment.

## Limitations and next steps

- Stock availability filtering occurs before the time split, so the later evaluation may be affected by look-ahead or selection bias.
- The calendar frequency and 252-day annualisation assumption need to be reconciled, and the ticker filtering rules should be checked against the source identifiers.
- The timing of next-day targets, prediction signals and simulated returns needs to be checked to rule out future-information leakage.
- Figures in the notebook narrative and report need reconciliation before presenting a single verified performance comparison.

These are coursework experiments, not independently reproduced results or evidence of future investment performance.

## Attribution

University group project published with team permission. Individual contributions are described above; the original group report retains team credits. Data and third-party material remain subject to their own usage terms.
