# Mutual Fund Evaluation & Portfolio Optimization

This project evaluates Indian **Small Cap** and **Mid Cap** mutual funds using historical performance and risk metrics to identify the top-performing funds and construct a data-driven equity basket.  
The resulting Zerodha basket, created in July 2025, has shown stronger performance than comparable small and mid-cap benchmarks, demonstrating the potential of quantitative portfolio selection.

## Project Overview
- **Objective:** Identify consistently strong mutual funds and their common stock holdings to design an optimized equity portfolio.  
- **Data Source:** [Moneycontrol](https://www.moneycontrol.com/) – Direct Plan Growth Small & Mid Cap fund data (returns, risk ratios, and holdings).  
- **Approach:** Quantitative evaluation of funds using multi-factor scoring and portfolio overlap analysis.

## Methodology

1. **Data Collection**
   - Downloaded fund performance and risk ratio data (3Y, 5Y returns, Sharpe, Sortino, Jensen’s Alpha, Treynor’s Ratio, Standard Deviation, CRISIL rating) from Moneycontrol.
   - Cleaned and standardized Excel datasets for analysis in Python.

2. **Fund Scoring**
   - Applied a **weighted scoring model** to evaluate each fund based on the following metric weights:

     ```python
     weights = {
         '3Y': 0.20,
         '5Y': 0.20,
         'Sharpe Ratio': 0.20,
         "Jension's Alpha": 0.15,
         "Treynor's Ratio": 0.10,
         'Standard Deviation': 0.10,
         'Crisil Rating': 0.05
     }
     ```
   - Computed a composite score to rank funds within each category (Small Cap and Mid Cap).

3. **Cross-Holding Analysis**
   - Extracted fund portfolios to identify **overlapping high-weight stocks** among top-ranked funds.
   - Merged holdings across funds to determine common exposures
     
4. **Portfolio Construction**
   - Built a Zerodha basket using the top common holdings from both categories.
   - Tracked basket performance against broader small and mid-cap market indices.
     
## Results
- Top 5 Small Cap and Mid Cap funds identified based on risk-adjusted returns.  
- Constructed a blended basket of **common high-conviction stocks** with sectoral balance.  
- As of October 2025, the basket continues to perform favorably relative to broader small and mid-cap benchmarks.
