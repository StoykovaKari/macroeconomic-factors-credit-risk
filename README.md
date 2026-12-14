# Macroeconomic Factors and Credit Risk: Evidence from Five European Countries

SoftUni Data Science project, 2016–2024, Bulgaria, Greece, Croatia, Germany and Spain.

## Running offline
1. Install dependencies from `requirements.txt`.
2. Open `Macroeconomic_Factors_and_Credit_Risk.ipynb` in Jupyter.
3. Keep the CSV inputs in the `data/` folder.
4. Run all cells in order. No API requests or `requests` package are needed.

## Data
- `data/npl.csv`: World Bank `FB.AST.NPER.ZS` (original supplied CSV export).
- `data/inflation.csv`: Eurostat annual HICP `RCH_A_AVG`, `TOTAL` (transcribed from supplied table).
- `data/unemployment.csv`: Eurostat `une_rt_a`, 15–74, total, % of labour force (transcribed from supplied table).
- `data/interest_rates.csv`: **pending** original ECB MIR CSV export; optional until supplied.

The notebook performs country-year merging, missingness checks and preliminary visualization. It is a working draft, not a completed statistical analysis. The ECB series covers new consumer lending to households, unlike the all-loans NPL ratio.

Sources: https://data.worldbank.org/indicator/FB.AST.NPER.ZS ; https://ec.europa.eu/eurostat/databrowser/view/prc_hicp_ainr/default/table ; https://ec.europa.eu/eurostat/databrowser/view/une_rt_a/default/table ; https://data.ecb.europa.eu/data/datasets/MIR
