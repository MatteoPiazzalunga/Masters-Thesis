# Short-Run Residential Property Price Forecasting with Demographic Dynamics

Master’s thesis project (MSc Finance, Asset Management — University of Amsterdam) investigating whether incorporating municipality-level demographic shifts (net migration flows and working-age population share, ages 25–54) into a dynamic forecasting framework improves out-of-sample residential property price forecasts over a standard hedonic benchmark.

## Overview
- **Dataset:** Balanced panel of 91 Danish municipalities across 58 quarters (`2010Q3–2024Q4`, 5,278 observations) combining housing transaction prices (`rkr.statbank.dk`, Table `BM011`) and demographic register data (`StatBank Denmark`, Table `FOLK1A`).
- **Models & Benchmarks:** Compares a Hedonic OLS baseline (`M1`), a static demographic-augmented OLS model (`M2`), a dynamic Panel Vector Autoregression (`M3` Panel VAR with municipality fixed effects and lag order selected via AIC/BIC), and machine learning benchmarks (`M4a` LASSO and `M4b` Random Forest).
- **Key Findings:**
  - **Out-of-Sample Accuracy:** Panel VAR reduces out-of-sample RMSE by **58.5%** relative to the hedonic OLS benchmark (`0.064` vs. `0.154`; Clark-West test $p < 0.001$), outperforming LASSO (`32.3%` improvement) and Random Forest due to quarterly lagged-price updating and price momentum.
  - **Demographic Channels:** Both net migration (`Wald` $\chi^2 = 10.07, p = 0.0015$) and working-age share (`Wald` $\chi^2 = 246.99, p < 0.001$) add predictive information, operating through short-run friction/mean-reversion and compositional shifts in working-age share.
- **Methods & Diagnostics:** Panel unit root tests (IPS and municipal ADF), cross-sectional dependence checks, Impulse Response Functions (IRFs), Forecast Error Variance Decomposition (FEVD), pre-COVID validation window (`2017Q1–2019Q4`), time-trend specification checks, and VIF/suppressor diagnostics in **R**.

