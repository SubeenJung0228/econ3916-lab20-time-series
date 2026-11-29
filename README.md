# Decomposing Economic Time Series

## Objective
I broke U.S. retail sales and real GDP into their trend, seasonal, and irregular parts to see how seasonality and growth patterns have changed over time.

## Methodology
- I pulled two series from FRED using `fredapi`: U.S. retail sales, not seasonally adjusted (RSXFSN, 322 months), and real GDP (GDPC1, from 1990).
- I ran a classical multiplicative decomposition on retail sales to estimate monthly seasonal factors.
- I ran STL on log retail sales with outliers downweighted, then compared its residual standard deviation to the classical decomposition's.
- I tested GDP for stationarity with both the ADF and KPSS tests, reading the results as a 2x2 table, once in levels and once after first-differencing.
- I looked for structural breaks in quarterly GDP growth using PELT from the `ruptures` library, with an rbf cost and a penalty of 1.
- I wrote a function, `seasonal_index()`, that rebuilds the classical seasonal factors with pandas, and used it to compare December's factor across two decades.

## Key Findings
- Retail sales have strong seasonality. December's seasonal factor was 1.1465, and the weakest month was February at 0.8885.
- STL left a residual standard deviation of 0.0236, compared with 0.0204 for the classical decomposition. Because STL downweights outliers, unusual months stay in the residual instead of bending the trend and seasonal estimates, so a somewhat larger residual is what I'd expect.
- GDP is non-stationary in levels and should be differenced. After first-differencing, both tests agreed it is stationary and can be modeled as is.
- PELT found structural breaks in quarterly GDP growth at 1991-04-01, 2000-01-01, 2020-01-01, and 2021-04-01. The last two bracket the 2020 pandemic shock and recovery.
- The December peak has weakened over time. `seasonal_index()` gave a December factor of 1.1637 for 2000–2009 and 1.1274 for 2015–2024, so holiday sales now stand out less from the rest of the year than they used to.
