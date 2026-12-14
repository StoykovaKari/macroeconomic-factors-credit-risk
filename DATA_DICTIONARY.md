# Data dictionary
| Field | Unit | Definition | Source |
|---|---|---|---|
| Country | text | Country name | Harmonized country key |
| Year | calendar year | 2016–2024 | Source time dimension |
| NPL_Ratio | % | Nonperforming loans / total gross loans | World Bank `FB.AST.NPER.ZS` |
| Inflation | % annual change | HICP annual average rate of change, TOTAL | Eurostat `prc_hicp_ainr` |
| Unemployment | % labour force | Ages 15–74, total sex | Eurostat `une_rt_a` |

Each CSV contains `Country`, `Year`, `Value`. The notebook renames `Value` when merging. No observations are simulated. Bulgaria unemployment has Eurostat break flags in 2019 and 2024. Interest rates are not included in this version.
