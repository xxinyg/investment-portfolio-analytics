# Screening for stock pairs with the Stock Correlation Explorer
*Research report and dashboard user guide*

**[Try the interactive demo](https://stock-correlation-explorer.belovedpineapple9.chatgpt.site).** Use the synthetic dataset to explore the interface. To reproduce this study, import the [original adjusted-price CSV](../data/pairs_prices_9stocks.csv) and use the settings in Section 7. ChatGPT built the explorer.

## 1. Purpose and objectives

**Purpose.** Find out whether US stocks with similar businesses tend to move together, then test whether unusually wide gaps between selected stocks tend to narrow.

- Rank stock pairs by how closely their daily returns moved together during the development period.
- Check whether selected relationships persist in a later period and whether their spreads narrow after a divergence.
- Publish a browser-based explorer for comparing pairs, inspecting historical signals, and exporting the analysis.

**Executive summary.** This study uses the Stock Correlation Explorer to examine daily return co-movement and test whether unusually wide fitted price spreads tend to narrow. In the January 2024–November 2026 evaluation period, one of six retained Visa–Mastercard signals and one of five Chevron–ConocoPhillips signals narrowed after 20 trading sessions.

## 2. Rationale and stock selection

The research question is whether shared business exposures explain which stocks move together. The sample uses three different potential drivers of co-movement: branded consumer demand, payments spending, and commodity prices. Each group has three companies so it can provide an internal comparison. That lets us ask whether the closest business models move together more than firms that share a broader industry exposure. Comparing across the three groups shows whether the screening idea holds across distinct settings in this sample.

| Group | Why this industry matters | Why these companies |
|---|---|---|
| Branded beverages | The companies compete for consumer demand and retail distribution. Product mix provides a reason for returns to diverge even when they sell through similar channels. | KO is a beverage-focused anchor. KDP overlaps in branded drinks and has a coffee and brewing business. PEP overlaps in beverages and has a substantial snack-food business. The comparison asks whether beverage focus or product overlap is more informative. |
| Card payments | Payment spending can affect all three firms. Consumer credit introduces another exposure within the group, giving us a way to test whether how firms earn their money matters. | V and MA are the close network peers. AXP operates a network and also issues cards and lends, so we can compare network peers with a payments firm exposed to borrower credit performance. |
| Oil and gas | Oil and gas prices give the group a shared commodity exposure. Refining has its own economics, so how far a company operates along the supply chain can matter even when all three produce oil and gas. | XOM and CVX span production and downstream operations. COP focuses on exploration and production. If all three move closely together, common commodity exposure is a plausible explanation. If XOM and CVX are closer, their similar business mix is another explanation to investigate. |

**Selection rule.** Fix the universe before reviewing the returns. Choose US-listed firms with comparable daily adjusted prices over the study window and a documented role in the comparison. Nine names give 36 unique pairs, including nine within-industry pairs. The choices are a purposive sample. Other companies could serve similar roles, and the ordering of correlations alone cannot establish which business exposure caused the result.

Business references: [PepsiCo](https://www.sec.gov/Archives/edgar/data/77476/000130817926000172/pep015012-ars.pdf), [Keurig Dr Pepper](https://www.sec.gov/ixviewer/ix.html?doc=%2FArchives%2Fedgar%2Fdata%2F1418135%2F000141813526000016%2Fkdp-20251231.htm), [CFPB card-network comparison](https://files.consumerfinance.gov/f/documents/cfpb_consumer-credit-card-market-report_2023.pdf), [ExxonMobil](https://www.sec.gov/Archives/edgar/data/34088/000003408826000045/xom-20251231.htm), [ConocoPhillips](https://www.sec.gov/Archives/edgar/data/1163165/000116316526000009/cop-20251231.htm).

## 3. Questions and hypotheses

| Question | Working hypothesis | What to record |
|---|---|---|
| Do stocks in the same industry move together more closely? | The median daily return correlation is higher for within-industry pairs than cross-industry pairs in this sample. | Both medians, number of pairs, and any exceptions. Treat this as a descriptive comparison because pairs share tickers. |
| Which pair will rank highest? | V–MA was the proposed candidate because both firms operate card-payment networks. | Predicted pair, actual rank, and how the closest business peers in each group ranked. |
| Does the spread narrow after a large divergence? | Selected spreads are closer to their development-period centre 20 trading sessions after a threshold crossing more often than after comparison dates. | Signal counts, fraction that narrowed, and median change in distance from the centre. |

## 4. Data and process

| Stage | Method | Recorded result |
|---|---|---|
| 1. Download and check | Download USD daily adjusted closes from Yahoo Finance. Import the CSV in the explorer and confirm the ticker columns and date coverage. | `pairs_prices_9stocks.csv` contained 1,738 rows and 10 columns, 31 Dec 2019–30 Nov 2026. The evaluation reconstructions use the same adjusted-price file. All 1,738 dates matched the expected NYSE sessions (see Appendix A.2). |
| 2. Calculate daily returns | Divide each adjusted close by that stock's previous trading-session close and subtract one. Use common aligned dates to compare pairs. Keep the December 2019 close as the base for the first return in 2020. | First KO return was −0.6504% using the 31 Dec and 2 Jan closes. Excluding the starting price row gives 1,737 aligned returns, 1,006 for development and 731 for evaluation. |
| 3. Screen pairs | Use only 2020–2023 to build the Pearson return correlation matrix. Rank unique pairs once, excluding the diagonal. Choose candidates before inspecting later results. | V–MA ranked first of 36 and was selected by maximum positive development correlation. Within-industry median 0.7741 (9 pairs), cross-industry median 0.4766 (27 pairs). |
| 4. Define the spread and signal | Use development data to fit the spread, estimate its centre and set a threshold. Record what counts as a new crossing, how comparison dates are chosen, and how you handle overlapping events. | Fit log(V) on log(MA) in 2020–2023. Spread = log(V) − (0.3335113 + 0.8580428 × log(MA)), with coefficients shown rounded. Standardise using the development residual mean and sample SD. Signal: absolute z-score crosses from below 2 to at least 2. Comparison: dates inside the band. Keep non-overlapping windows within each group in chronological order. |
| 5. Evaluate | Apply the fixed rules to 2024–November 2026. Compare spread distance on each signal date and 20 trading sessions later. Track signals with incomplete follow-up separately. | Six eligible signals retained after the spacing filter, 21 comparison dates, and zero pending signals. |
| 6. Audit and export | Inspect the fitted model, signal dates, and follow-up results in the browser. Export chart PNGs and trace CSVs for the report. | The recorded browser outputs cover both spread analyses and the CVX–COP evaluation correlation. |

A high return correlation screens for co-movement. Spread convergence is tested separately. If you revise a rule after seeing the evaluation results, record the change and treat the revised analysis as exploratory until you have fresh observations.

## 5. Results and interpretation

### Pair screening

The development rankings and industry medians were independently reproduced from the original price CSV. The explorer screenshots confirm the evaluation correlations for V–MA and CVX–COP across 731 shared daily returns.

All nine stocks contributed to the 36-pair screen. The table shows the nine within-industry comparisons, and the full ranking includes the 27 cross-industry pairs. The within-industry median development correlation was 0.7741, compared with 0.4766 for cross-industry pairs. [Full 36-pair correlation table](../data/stock-pair-correlations.csv)

| Industry | Pair | Development rank out of 36 | Development correlation | Evaluation correlation |
|---|---|---:|---:|---:|
| Payments | V–MA | 1 | 0.9179 | 0.8688 |
| Payments | V–AXP | 6 | 0.7219 | 0.5171 |
| Payments | MA–AXP | 7 | 0.7208 | 0.5405 |
| Oil and gas | CVX–COP | 2 | 0.8708 | 0.8104 |
| Oil and gas | XOM–CVX | 3 | 0.8641 | 0.8288 |
| Oil and gas | XOM–COP | 4 | 0.8594 | 0.8091 |
| Beverages | KO–PEP | 5 | 0.7741 | 0.6060 |
| Beverages | KDP–PEP | 18 | 0.5238 | 0.5249 |
| Beverages | KO–KDP | 26 | 0.4367 | 0.5164 |

V–MA led the payments group in both periods. Both pairs involving AXP had lower correlations and weakened more in evaluation. In oil and gas, CVX–COP ranked ahead of XOM–CVX in development, and XOM–CVX had the higher evaluation correlation. In beverages, KO–PEP remained the strongest pair in its group, although its correlation fell from 0.7741 to 0.6060.

V–MA was selected for the primary spread test because it had the highest development-period correlation. CVX–COP, second in the screen, was examined as an exploratory follow-up. The two tests estimate 20-session convergence under the stated rules for those pairs. Testing whether screening rank predicts convergence across the sample would require applying a prespecified spread test to more pairs and evaluating it on fresh data.


**Figure 1.** Pearson daily-return correlations for all nine stocks in the development period (2020–2023), calculated from the original CSV.

![Nine-stock correlation heatmap](../figures/Nine_Stock_Correlation_Heatmap.png)

**Figure 2.** V–MA daily returns during evaluation (January 2024–November 2026). Each point represents one shared session.

![V–MA scatterplot](../figures/V-MA-scatter.png)

### Spread evaluation

| Metric | Divergence signals | Comparison dates |
|---|---:|---:|
| Cases with full follow-up | 6 | 21 |
| Share that narrowed | 16.67% (1 of 6) | 28.57% (6 of 21) |
| Median decrease in distance from the centre (development SDs) | −0.575 | −0.230 |

V–MA daily returns remained strongly positively correlated in evaluation. The 20-session convergence hypothesis was not supported by this run. Both median reductions were negative, meaning the spread typically moved further from its fitted centre. The comparison is descriptive because starting distances differ, windows may overlap across groups, and only six signal cases were retained.

| Example | Signal date | Follow-up date | Starting distance | Follow-up distance |
|---|---|---|---:|---:|
| Only signal that narrowed | 25 Sep 2024 | 23 Oct 2024 | 2.06 | 1.75 |
| Largest widening among retained signals | 9 Apr 2026 | 7 May 2026 | 2.06 | 3.75 |

Distances are in development-period standard deviations. The September signal returned inside the band after 20 sessions. The April signal widened by about 1.69 standard deviations.

**Reading the spread chart.** A reading of +2 means the Visa–Mastercard spread is two standard deviations above its 2020–2023 mean. The spread is Visa’s observed log price minus the log price fitted using Mastercard’s log price.

The spread spent several stretches above +2 in 2025 and 2026, including a sustained period in the latter part of 2026. It approached +6 before the sample ended on 30 November 2026. These stretches show that a large gap from the fixed baseline can persist beyond 20 trading sessions. The chart raises a question about the stability of the fitted relationship and leaves the cause of the shift open.

**Figure 3.** Visa–Mastercard spread relative to the 2020–2023 baseline. Dashed horizontal lines mark zero and the ±2 SD thresholds. Gold markers show retained signals.

![V–MA explorer spread chart](../figures/V-MA-spread.png)

**Browser results.** With Visa as Stock A and Mastercard as Stock B, the explorer fitted an intercept of 0.3335113 and a slope of 0.8580428. It reported a fitting residual standard deviation of 0.0271229, zero pending signals, and seven crossings skipped because their windows overlapped. One of six signals narrowed (16.7%), compared with six of 21 ordinary dates (28.6%). Median movement toward zero was −0.575 and −0.230 development-period standard deviations, respectively. On 25 September 2024, the absolute spread was 2.058 standard deviations and fell to 1.749 at the 23 October follow-up. Late in the evaluation period, the signed spread remained visibly above +2 through the end of the chart, meaning Visa was above its fitted level given Mastercard.

### Exploratory follow-up · CVX–COP

CVX–COP ranked second in development, with a daily-return correlation of 0.8708. This exploratory follow-up was selected after reviewing V–MA. The browser run used CVX as Stock A and COP as Stock B and applied the same ±2 SD crossing rule and 20-trading-session follow-up.

| Pair | Signals that narrowed | Ordinary dates that narrowed | Median move toward zero, signals (SD) | Median move toward zero, ordinary dates (SD) |
| --- | ---: | ---: | ---: | ---: |
| V–MA | 1/6 (16.7%) | 6/21 (28.6%) | −0.575 | −0.230 |
| CVX–COP | 1/5 (20.0%) | 10/22 (45.5%) | −0.111 | −0.139 |

The CVX–COP fit was `log(CVX) = 1.8777338 + 0.6645941 × log(COP)`, with a fitting residual SD of 0.0573596. Five crossings were skipped because their follow-up windows overlapped, and zero were pending. The 16 April 2024 crossing was the only retained signal that narrowed. The absolute gap fell from 2.022 SD to 0.511 SD by 14 May. The 24 December 2025 signal widened from 2.015 SD to 3.070 SD by 26 January 2026. The signed spread spent much of 2026 above +2 SD, meaning Chevron traded above the level implied by its fitted relationship with ConocoPhillips.

For both pairs, the gap narrowed less often after a threshold crossing than on ordinary dates. The median signal outcome was a widening for both pairs. The ordinary dates started inside the band and there were few signals, so the comparison is descriptive. From 1 January 2024 through 30 November 2026, CVX–COP had a Pearson daily-return correlation of 0.8104 across 731 shared observations, down from 0.8708 in development. Each dot in the evaluation scatterplot shows Chevron’s return on the horizontal axis and ConocoPhillips’ return on the vertical axis for the same trading session. The upward pattern shows that their daily returns still tended to move together, even as the fitted price spread stayed above +2 SD for much of 2026.

**Figure 4.** CVX–COP daily returns during evaluation.

![CVX–COP scatterplot](../figures/CVX-COP-scatter.png)

**Figure 5.** CVX–COP spread relative to the 2020–2023 baseline. The gold markers show the five retained signals.

![CVX–COP explorer spread chart](../figures/CVX-COP-spread.png)

## 6. Limitations

- **Stock selection.** These hand-picked US stocks from three industries cannot represent the whole market. The within- and cross-industry medians describe this sample.
- **Shared market moves.** A high correlation can reflect market-wide movement. This study used unadjusted-for-market daily return correlations.
- **Stability and sample size.** Relationships can change, and extreme signals may be rare. V–MA correlation fell from 0.9179 to 0.8688, and only six evaluation signals qualified for the main comparison.
- **Spread movement and trading performance.** A narrowing spread measures convergence. A paper-trading return also depends on position sizes, execution timing, transaction costs, and short-borrow costs. The evaluation measured convergence only.

## 7. Reproduce the analysis and use the dashboard

**Web explorer.** Open the [Stock Correlation Explorer](https://stock-correlation-explorer.belovedpineapple9.chatgpt.site). ChatGPT built the website. It processes price data in the browser. Use the synthetic demo to explore the interface or import the original adjusted-price CSV to reproduce the study.

1. Click **Import price CSV**. Use a wide file with a `Date` column in YYYY-MM-DD format and one adjusted closing-price column per ticker. Include the 31 December 2019 close for the first January return.
2. In **Correlation**, set 1 January 2020 through 31 December 2023. Under **Compare several stock prices**, select all nine tickers and display all 36 ranked pairs. To check later co-movement, use **Compare two stock prices** and set 1 January 2024 through 30 November 2026.
3. For V–MA, select **V as Stock A** and **MA as Stock B**. Set the overall date range to **1 January 2020 through 30 November 2026**, then open **Spread analysis**. Set **Evaluation start** to **1 January 2024**, **Threshold** to **2**, and **Follow-up** to **20**. The cutoff separates the regression fit from the later test. Reversing the stock order changes the regression.
4. Select a date in the **Signal timeline** to highlight the crossing and its follow-up on the chart. The follow-up is counted in trading-session rows in the CSV. A positive reduction means the absolute z-score moved closer to zero. Pending signals have insufficient follow-up, and the spacing rule excludes eligible overlapping signal windows.
5. Use **Download chart PNG** for the figure and **Download full trace CSV** to audit the output. The trace includes prices, fitted values, residuals, z-scores, settings, follow-up dates, and outcomes.

## 8. Research log

| Date | Decision or finding | Why it matters | Evidence |
|---|---|---|---|
| 7 Dec 2026 | Deployed the browser explorer with Correlation and Spread analysis tabs. | A reader can import adjusted prices, reproduce the settings, and trace each signal. | Live explorer and synthetic calculation checks. |

## Appendix A. Data retrieval and reproducibility

### A.1 Download daily adjusted closing prices

The original download script is unavailable. This Python example reconstructs the documented Yahoo Finance retrieval and writes a CSV that the Stock Correlation Explorer can import. Install the dependencies with `python -m pip install pandas yfinance`.

```python
import yfinance as yf

tickers = ["KO", "KDP", "PEP", "V", "MA", "AXP", "XOM", "CVX", "COP"]

data = yf.download(
    tickers,
    start="2019-12-31",
    end="2026-12-01",
    interval="1d",
    auto_adjust=False,
    group_by="column",
    multi_level_index=True,
    progress=False,
)

if data is None or data.empty or "Adj Close" not in data.columns.get_level_values(0):
    raise RuntimeError("Yahoo Finance returned no adjusted closing prices.")

prices = data["Adj Close"].reindex(columns=tickers).sort_index()
missing_tickers = prices.columns[prices.isna().all()].tolist()
if missing_tickers:
    raise RuntimeError(f"No adjusted prices for: {', '.join(missing_tickers)}")

if prices.index.has_duplicates:
    raise ValueError("Duplicate trading dates in the download.")

aligned = prices.dropna(how="any")
if aligned.empty or (aligned <= 0).any().any():
    raise ValueError("Expected positive adjusted prices on shared trading dates.")

first_date = aligned.index[0].strftime("%Y-%m-%d")
last_date = aligned.index[-1].strftime("%Y-%m-%d")
if (first_date, last_date) != ("2019-12-31", "2026-11-30"):
    raise ValueError(f"Unexpected shared date coverage: {first_date} to {last_date}")

aligned.to_csv("pairs_prices_9stocks_recreated.csv", index_label="Date",
               date_format="%Y-%m-%d")
print(f"{len(aligned):,} shared price rows, {first_date} to {last_date}")
print(f"{len(prices) - len(aligned):,} rows omitted due to missing prices")
```

The download uses the **Adj Close** field explicitly. The end date is exclusive, so the request ends on 1 December to include 30 November. The 31 December 2019 row supplies the starting price for the first January 2020 return. Alignment keeps dates with prices for all nine stocks and does not fill missing prices. [yfinance download reference](https://ranaroussi.github.io/yfinance/reference/api/yfinance.download.html)

### A.2 Verify the data and dashboard outputs

| Check | Reference from this study |
|---|---|
| Original price file | `pairs_prices_9stocks.csv` contained 1,738 price rows and 10 columns, including `Date`. |
| Return calculation | 1,737 shared daily returns. KO's first return was −0.6504%. |
| Period split | 1,006 development returns in 2020–2023 and 731 evaluation returns from January 2024 through November 2026. |
| Spread setup | Use V as Stock A and MA as Stock B for the primary test, and CVX as Stock A and COP as Stock B for the second test. Use a threshold of 2 and a follow-up of 20 trading-session rows. |
| Signal audit | Save the full trace CSV for each pair with the settings used to generate it. The original runs retained six V–MA signals and five CVX–COP signals. |

The archived CSV matched all 1,738 expected NYSE sessions from 31 December 2019 through 30 November 2026, with no missing or extra dates. The check removed scheduled market holidays and the 9 January 2025 national day of mourning from the weekday calendar. Early-close dates count as trading sessions. [NYSE holiday calendar](https://www.nyse.com/markets/hours-calendars) · [NYSE announcement for 9 January 2025](https://ir.theice.com/press/news-details/2024/The-New-York-Stock-Exchange-Will-Close-Markets-on-January-9-to-Honor-the-Passing-of-Former-President-Jimmy-Carter-on-National-Day-of-Mourning/default.aspx).

Keep the original input CSV with the report and use it to reproduce the published figures. For a fresh download, record the retrieval date and `yfinance` version, compare its dates and prices with the archived CSV, and check the dates against the exchange trading calendar before attributing any differences to the analysis. A missing session can change both a daily return and the date of a 20-session follow-up.

The pair-level results were independently reproduced from the original CSV. The explorer scatterplot screenshots confirm both evaluation correlations. Both explorer trace exports used a 2 SD threshold and a 20-session follow-up. An independent calculation from the original CSV matched all 1,737 trace dates per pair, adjusted prices, fitted values, residuals, and z-scores. It also matched the retained signal and comparison dates, overlap exclusions, follow-up dates, spread changes, and narrowing outcomes. [V–MA full trace CSV](../data/V-MA-spread-trace.csv) · [CVX–COP full trace CSV](../data/CVX-COP-spread-trace.csv).
