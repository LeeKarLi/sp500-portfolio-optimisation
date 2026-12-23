# Data

The notebook expects `adjprice.csv` in the repository root, with a Date column (YYYYMMDD) and historical adjusted US equity prices from September 1993 to July 2019. The original file is not included.

The sector lookup uses OpenFIGI and Yahoo Finance. If you have an OpenFIGI API key, set it as the `OPENFIGI_API_KEY` environment variable. Keep the key, source data and generated CSV files out of Git.

The package list is based on the original imports; the public copy has not been rerun.
