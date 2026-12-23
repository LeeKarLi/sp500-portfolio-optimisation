# S&P 500 Portfolio Analysis

This was a group project at Monash University. We used historical stock prices (1993–2019) to study how portfolio choices affect risk and return.

My part of the project was data preparation, exploratory data analysis and the Minimum Variance Portfolio (MVP).

## What we did

- Cleaned the stock price data and looked at missing values.
- Compared stock returns, volatility and industry correlations.
- Used SciPy to find portfolio weights under different constraints.
- Compared minimum variance and maximum return portfolios, including equal-weight benchmarks.
- Tried machine learning models to see whether they could improve the portfolio strategy.

## Files

- [Stock.ipynb](Stock.ipynb) — our original group notebook.
- [Group report (PDF)](Quantitative%20Portfolio%20Optimization%20Report.pdf?raw=true) — download the original report with graphs, results and discussion.

## Running the notebook

You will need the original `adjprice.csv` file, which is not included here. Install the packages in [requirements.txt](requirements.txt) and see the [data notes](data/README.md) for setup. The notebook outputs have been cleared and the API key removed before sharing. I have not rerun the notebook since making this public copy.

## Limitations

The stock filtering was done before the train/test split. This, along with the choice of annualisation factor and timing of the ML predictions, needs to be checked before relying on the backtest results. Some figures in the report also need to be reconciled.

Shared with my teammates' permission. The notebook and report include work from the whole group.
