# The Inflation Paradox: Why Did NPL Ratios Keep Falling During the Inflation Shock?

SoftUni Data Science project. Countries: Bulgaria, Greece, Croatia, Spain and Portugal. Period: 2016–2024.

## Contents
- `Macroeconomic_Factors_and_Credit_Risk.ipynb`: documented Python analysis, EDA, rank correlations, exploratory country-fixed-intercept regression, robustness checks and limitations.
- `data/npl.csv`: World Bank `FB.AST.NPER.ZS` annual NPL ratio, from the provided World Bank export.
- `data/inflation.csv`: Eurostat HICP annual average change (`RCH_A_AVG`, `TOTAL`), transcribed from supplied table.
- `data/unemployment.csv`: Eurostat annual unemployment (`une_rt_a`, total sex, 15–74, % of labour force), transcribed from supplied table.
- `requirements.txt`: Python dependencies.

## How to run
1. Use Python 3.11+ and install dependencies: `pip install -r requirements.txt`.
2. Open `Macroeconomic_Factors_and_Credit_Risk.ipynb` in Jupyter and run all cells.
3. Run from the repository root so `data/` is found. No API access is required.

## Methods
Descriptive statistics; country time-series plots; 2021–2022 event comparison; pre/post period comparison; scatter plots; Pearson and Spearman correlations; one-year lag sensitivity; OLS with country fixed intercepts (descriptive only); first-difference sensitivity checks.

## Findings and interpretation
The notebook computes the estimates from the bundled data. The central finding to inspect is that all five countries show higher inflation in 2022 versus 2021, while NPL ratios fell in four and rose slightly in Spain. This is a descriptive contrast, not a causal paradox. Country-specific and structural effects limit pooled interpretations. Statistical significance is not equated with practical or causal importance.

## Important limitation
The original ECB consumer lending rate export was pasted as text in the conversation, but not supplied as a CSV file. Consequently **interest rates are not included in the final numerical analysis**. The title intentionally uses the broader term macroeconomic factors. No unsupported interest-rate results are presented.

## Sources
- [World Bank NPL indicator](https://data.worldbank.org/indicator/FB.AST.NPER.ZS)
- [Eurostat HICP](https://ec.europa.eu/eurostat/databrowser/view/prc_hicp_ainr/default/table)
- [Eurostat unemployment](https://ec.europa.eu/eurostat/databrowser/view/une_rt_a/default/table)
- [ECB MIR, potential extension](https://data.ecb.europa.eu/data/datasets/MIR)

## Data quality
The five selected countries have complete NPL, inflation and unemployment observations for 2016–2024 in the provided extracts. The Eurostat unemployment extract flags breaks for Bulgaria in 2019 and 2024. Values may be revised by source providers. Analysis is observational and exploratory.

## Additional documentation
- `DATA_DICTIONARY.md` explains variables and units.
- `REFERENCES.md` records source definitions and links.
- The notebook includes an abstract, mathematical framework, event study, sensitivity checks, regression diagnostics, conclusions and self-assessment.
