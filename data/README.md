# Data notes

The original group notebook requires `adjprice.csv` in the repository root (not this directory).

Expected input:
- A `Date` column in YYYYMMDD format.
- Historical adjusted equity prices, with the original US equity identifier columns.
- Coverage used by the coursework: 7 September 1993 to 31 July 2019.

The original dataset is not included. Use only an authorised copy and check its coverage, frequency, identifier format and usage terms before running the notebook. The sector classification section accesses OpenFIGI and Yahoo Finance; an optional OpenFIGI API key can be set in the environment as `OPENFIGI_API_KEY`. Do not commit credentials, the source prices, or generated CSV files. The public notebook has not been rerun.
