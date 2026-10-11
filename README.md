# PCA, K-Means Clustering & Long-Short Strategy — S&P 500

> Master's degree project — *N.F., T.L.*
> All rights reserved. See `LICENSE` for details.

---

## Overview

This project applies **Principal Component Analysis (PCA)** and **K-Means clustering** to a random sample of S&P 500 stocks to extract latent factor structure from cross-sectional return data. The resulting factor profiles are used to construct a **long-short equity strategy**, which is evaluated out-of-sample against the S&P 500 index.

The entire pipeline — from PCA estimation to cluster formation and portfolio weights — is built exclusively on **in-sample data (2018–2022)** and evaluated on **out-of-sample data (2023–2025)**, ensuring a clean separation between model fitting and performance validation.

---

## Project Structure

```
.
└── pca_kmeans_sp500.ipynb    # Main Jupyter notebook (full analysis)
```

> Note: no local data files are required. Stock prices are downloaded automatically via `yfinance`; factor data is retrieved via `fmfinance` from the Kenneth French Data Library and FRED.

---

## Methodology

### 1. Data Collection
The S&P 500 constituent list is scraped from Wikipedia using `requests` and `BeautifulSoup`. A random sample of **100 stocks** is drawn (seed = 271828 for reproducibility) and monthly adjusted prices are downloaded via `yfinance`. Stocks with incomplete return history are removed, leaving a final sample of **95 stocks**. Monthly excess returns are computed by subtracting the risk-free rate from the French Data Library.

### 2. In-Sample / Out-of-Sample Split

| Period | Dates |
|--------|-------|
| **In-Sample** | February 2018 → December 2022 |
| **Out-of-Sample** | January 2023 → December 2025 |

All model estimation (PCA, clustering, portfolio weights) is performed exclusively on in-sample data.

### 3. PCA on Excess Returns
PCA is applied to the standardized in-sample excess return matrix. The number of components is selected using two criteria: the **scree plot** (Kaiser threshold) and the **cumulative explained variance** table. Three components are retained, capturing 53% of total variance.

**Component interpretation** (via correlation with Carhart 4-factor scores):

| Component | Primary Factor | Correlation | Interpretation |
|-----------|----------------|-------------|----------------|
| PC1 | Mkt-RF | +0.97 | Market factor |
| PC2 | HML | −0.84 | Value / Growth dimension |
| PC3 | SMB | −0.43 | Size dimension |

Macroeconomic factors (Dollar index, EUR/USD, default spread, housing starts, industrial production, consumer sentiment, inflation expectations, oil price — sourced from FRED via `fm.fred()`) show no significant correlation with any component (all below 0.25 in absolute value), confirming that Fama-French factors dominate the latent structure.

### 4. K-Means Clustering on Factor Loadings
K-Means clustering is applied to the matrix of factor loadings (one row per stock, one column per component). The optimal number of clusters is selected via the **Elbow method** and **Silhouette score**, both pointing to **K = 3**.

**Cluster profiles:**

| Cluster | Size | PC1 | PC2 | PC3 | Factor Profile |
|---------|------|-----|-----|-----|----------------|
| Cluster 0 | 28 stocks | +0.112 | −0.114 | −0.030 | Value / Cyclical (financials, energy) |
| Cluster 1 | 37 stocks | +0.098 | +0.083 | −0.062 | Market-like, no dominant factor |
| Cluster 2 | 30 stocks | +0.089 | +0.028 | +0.127 | Defensive / Large-cap (staples, utilities, REITs) |

![K-Means clusters (K=3) in the space of the first three PCA loadings.](images/clusters_loadings.png)
*K-Means clusters (K=3) in the space of the first three PCA loadings.*

### 5. Long-Short Strategy
A **long-short strategy** is constructed between the two most contrasting clusters:

- **Long: Cluster 0** — value/cyclical profile. In a rising rate environment (Fed Funds Rate reached 4.10% by end-2022), financials benefit from wider net interest margins.
- **Short: Cluster 2** — defensive/bond-proxy profile. Rising yields compress the valuation of high-dividend defensive stocks.

Both legs are **equal-weight**. Weights are fixed in-sample and held constant throughout the out-of-sample period. The strategy return is computed as the difference between the long and short portfolio returns.

### 6. Out-of-Sample Evaluation (2023–2025)
Performance is benchmarked against the **S&P 500 index (^GSPC)** and evaluated using `quantstats`.

**Key results:**

| Portfolio | CAGR (%) | Volatility (%) | Sharpe | Sortino | Max DD (%) |
|-----------|----------|----------------|--------|---------|------------|
| Cluster 0 (long) | 16.15 | 16.75 | 0.980 | 1.871 | −13.92 |
| Cluster 2 (short) | 2.47 | 11.91 | 0.264 | 0.377 | −11.40 |
| L/S Strategy | 13.18 | 13.02 | 1.019 | 1.741 | −13.57 |
| ^GSPC (benchmark) | 15.75 | 11.91 | 1.294 | 2.414 | −9.88 |

The long leg performs well (CAGR 16.15%, slightly above the benchmark), but the short leg erodes returns: in a sustained bull market, even defensive stocks delivered positive returns (2.47% CAGR), reducing the strategy's net gain by approximately 3 percentage points annually.

![Out-of-sample cumulative returns 2023–2025: cluster portfolios and long-short strategy vs S&P 500 and Russell 2000.](images/oos_cumulative_returns.png)
*Out-of-sample cumulative returns 2023–2025: cluster portfolios and long-short strategy vs S&P 500 and Russell 2000.*

---

## Requirements

```bash
pip install -r requirements.txt
```

Python 3.9+ recommended. Run in Jupyter Notebook or JupyterLab.

---

## Usage

1. Clone the repository
2. Install the required packages (see above)
3. Open and run `pca_kmeans_sp500.ipynb` sequentially from top to bottom

> All data downloads are handled automatically within the notebook. No local files need to be provided.

---

## License

This project is protected by copyright. See the [`LICENSE`](LICENSE) file for full terms.
**Reusing, copying, modifying, or redistributing** the code or data without explicit written permission from the authors is not permitted.
