# Time Series Analysis of Global Mean Sea Level

PSTAT 174 (Time Series) final project, UC Santa Barbara, March 2026.

Monthly Global Mean Sea Level (GMSL) from January 1880 through January 2024, modeled
and forecast with the Box-Jenkins seasonal ARIMA approach, then tested against
atmospheric CO2 with a lagged regression with ARIMA errors.

**Report:** [`PSTAT174-Final_.pdf`](PSTAT174-Final_.pdf) · **Source:** [`PSTAT174-Final_.Rmd`](PSTAT174-Final_.Rmd)

## Findings

- Box-Jenkins model selection chose SARIMA(1,1,1)×(1,1,1)₁₂. All coefficients are
  significant and residual diagnostics support the fit; the report includes a
  12-month forecast.
- Regressing GMSL on CO2 gives R² = 0.939 and a slope of about 1.95 mm per ppm, but the
  regression residuals need the same SARIMA structure as raw GMSL, and the AIC does not
  improve. The association is driven by a shared nonstationary trend, a classic spurious
  regression, which motivates cointegration or error-correction models as a next step.

## Data

`data/Data_Fully_Refined.csv`: 1,729 monthly observations of 12 variables. GMSL comes
from the Church and White (2011) reconstruction (tide gauges plus satellite altimetry).
Predictors are from public NOAA, Global Carbon Project, and NSIDC sources: CO2
concentration and emissions, N2O and methane, land and sea-surface temperature
anomalies, Arctic/Antarctic sea ice extent, and Niño 1.2 / Niño 3 indices.

## Reproduce

Open `PSTAT174FP.Rproj` in RStudio, install the packages, and knit `PSTAT174-Final_.Rmd`
to PDF (requires a LaTeX install with `xelatex`).

```r
install.packages(c("tidyverse", "astsa", "forecast"))
```
