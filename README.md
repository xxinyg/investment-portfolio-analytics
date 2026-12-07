# Investment Portfolio Analytics | Stock Pairs Research

**Do unusually wide spreads between highly correlated stocks narrow within 20 trading sessions?**

I screened 36 pairs across nine U.S. stocks in beverages, payments, and oil and gas. I ranked pairs by daily-return correlation in 2020–2023, then evaluated spread convergence from January 2024 through November 2026. Visa–Mastercard was the primary test and Chevron–ConocoPhillips was an exploratory follow-up.

| Pair | Development correlation | Evaluation correlation | Divergence signals that narrowed | Comparison dates that narrowed |
|---|---:|---:|---:|---:|
| Visa–Mastercard | 0.9179 | 0.8688 | 1 of 6 | 6 of 21 |
| Chevron–ConocoPhillips | 0.8708 | 0.8104 | 1 of 5 | 10 of 22 |

The two pairs remained strongly correlated, and their spreads rarely narrowed after divergence under the specified rule. The small signal counts and different starting distances make the comparisons descriptive.

![Visa–Mastercard spread with the two-standard-deviation thresholds and retained divergence signals](figures/V-MA-spread.png)

## Explore the project

1. [Try the live Stock Correlation Explorer](https://stock-correlation-explorer.belovedpineapple9.chatgpt.site). ChatGPT built the explorer. The synthetic dataset lets you try the interface immediately.
2. [Read the research report](reports/stock-pairs-research.md) for the method, all nine within-industry comparisons, figures, limitations, and reproduction steps.
3. [Download the original adjusted-price CSV](data/pairs_prices_9stocks.csv) to reproduce the results in the explorer. The [full correlation ranking](data/stock-pair-correlations.csv) and both trace exports are in [data/](data/).
4. [Read the learning log](learning-log.md) for the research decisions and verification steps.

**Author:** Ou Xin Ying · Data Science and Economics, National University of Singapore
