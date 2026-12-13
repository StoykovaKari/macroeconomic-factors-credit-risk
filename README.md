# Macroeconomic Factors and Credit Risk: Evidence from Five European Countries

## Project overview
This SoftUni Data Science project explores associations between macroeconomic indicators and banking-sector non-performing loan (NPL) ratios in **Bulgaria, Greece, Croatia, Germany and Spain**, over **2016–2024**. It is an exploratory analysis, not a causal study or a production credit-risk model.

## Research questions
1. How did NPL ratios, HICP inflation and unemployment evolve across the five countries?
2. Are inflation and consumer lending interest rates associated with NPL ratios?
3. Do the patterns persist after accounting for unemployment and differences between countries?
4. Are apparent relationships sensitive to time trends, missing data and lag assumptions?

## Data sources
| Variable | Provider | Series | Frequency |
|---|---|---|---|
| NPL ratio (% of gross loans) | World Bank WDI | `FB.AST.NPER.ZS` | Annual |
| HICP inflation (annual average % change) | Eurostat | `prc_hicp_ainr`, `RCH_A_AVG`, `TOTAL` | Annual |
| Unemployment (% of labour force, ages 15–74, total sex) | Eurostat | `une_rt_a` | Annual |
| Interest rate on new consumer loans to households (% p.a.) | ECB | `MIR.M.<area>.B.A2B.A.R.A.2250.EUR.N` | Monthly |

Sources: [World Bank](https://data.worldbank.org/indicator/FB.AST.NPER.ZS), [Eurostat HICP](https://ec.europa.eu/eurostat/databrowser/product/page/PRC_HICP_AINR), [Eurostat unemployment](https://ec.europa.eu/eurostat/databrowser/view/une_rt_a/default/line), [ECB MIR](https://data.ecb.europa.eu/data/datasets/MIR).

## Methodology
- Inspect and join data by country and year; report missing observations.
- Convert ECB monthly interest rates to descriptive annual means, retaining counts of available months.
- Explore trends, distributions and country-level comparisons using pandas and matplotlib.
- Examine associations with appropriate statistical tests, paying attention to serial dependence and country effects.
- Distinguish statistical association from causality and statistical from practical significance.

## How to run
1. Use Python 3.11 or newer.
2. Install dependencies: `pip install -r requirements.txt`.
3. Open `Macroeconomic_Factors_and_Credit_Risk.ipynb` in JupyterLab or Jupyter Notebook.
4. Run cells from top to bottom. For the current draft, World Bank data are embedded as extracted values and Eurostat observations are transcribed from the supplied exports. The ECB monthly data require a CSV file named `ecb_consumer_rates.csv` alongside the notebook to execute the optional interest-rate integration section.

**Planned improvement:** replace embedded/transcribed data with API requests to World Bank, Eurostat and ECB, with local cache and extraction timestamps. The current notebook is a working draft and does **not yet** perform all four API requests.

## Data quality and limitations
- The supplied World Bank extract has no German NPL observations for 2016–2021. Do not impute these silently.
- The ECB Croatia interest-rate series has missing months; annual averages must be accompanied by coverage counts.
- The ECB interest-rate measure covers **new consumer lending to households**, while the NPL ratio covers **all gross bank loans**. The series are not directly portfolio-matched.
- The sample is small (maximum 45 country-year observations) and serially dependent. Naive pooled correlations can be misleading.
- Eurostat unemployment flags include breaks in series for Bulgaria in 2019 and 2024.
- Published data may be revised; record retrieval dates when switching to live APIs.

## Findings
Pending final data integration, EDA and hypothesis testing. No causal conclusions are claimed.

## Repository checklist
- [ ] Final notebook executes end-to-end
- [ ] API ingestion and cache are implemented
- [ ] All missingness and coverage checks are documented
- [ ] Findings are updated to match computed results
- [ ] At least 10 meaningful Git commits
- [ ] Sources and environment are documented
