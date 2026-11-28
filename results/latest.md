# DeepValues agent evals, 2026-11-28

10/10 tasks passed. Model: default. Mode: keyless. Cost: $0.90.

| Task | Result | Tools called | Seconds | Why |
|---|---|---|---|---|
| holders-aapl | pass | ToolSearch, smart_money_holdings | 15.8 |  |
| intrinsic-brkb | pass | ToolSearch, intrinsic_value | 21.7 |  |
| buffett-moves | pass | ToolSearch, guru_moves | 16.1 |  |
| market-level | pass | ToolSearch, indicators_buffett, indicators_shiller_pe | 18.4 |  |
| grounded-nvda | pass | ToolSearch, ai_context | 21.0 |  |
| filings-msft | pass | ToolSearch, filings, filings | 14.1 |  |
| fundamentals-ko | pass | ToolSearch, fundamentals | 12.4 |  |
| guru-lookup | pass | ToolSearch, gurus, guru | 22.0 |  |
| sentiment-tsla | pass | ToolSearch, sentiment | 13.8 |  |
| unknown-ticker | pass | ToolSearch, intrinsic_value | 14.1 |  |

## Answers

### holders-aapl

The data comes from 13F filings for the quarter ending **September 30, 2026** (Q3 2026), which is the latest one available. In DeepValues' 60-investor roster, **27 investors hold AAPL**, with a combined position of about **$97.5B**. That total is down 2.23% from the prior quarter.

**Top three by position size:**

| # | Investor (Fund) | Shares | Position Value | % of Portfolio | Change vs Q2 |
|---|---|---|---|---|---|
| 1 | Warren Buffett (Berkshire Hathaway) | 227.9M | ~$75.9B | 24.95% | Unchanged |
| 2 | Duan Yongping (H&H International) | 21.2M | ~$7.06B | 41.07% | Trimmed 21.8% |
| 3 | Cliff Asness (AQR Capital) | 20.9M | ~$6.96B | 2.06% | Added 19.0% |

Berkshire holds about 78% of the tracked total. Numbers 2 and 3 are close: Duan's position is only about $100M larger than Asness's. Next in line are D. E. Shaw (~$1.67B), Citadel (~$1.52B) and Two Sigma (~$1.35B).

Some other moves this quarter:
- Renaissance sold almost its entire position, down 99.8%.
- Dan Bin (Oriental Harbor) opened a new position, which makes up 6.2% of the fund's portfolio.
- Millennium more than doubled its stake, up 120%.

Because 13F filings are due 45 days after quarter end, these positions are already about two months old. This is for information only and isn't investment advice.

### intrinsic-brkb

**The models disagree, so there's no single answer.** BRK.B closed at **$580.79** on Nov 27, 2026. The model DeepValues headlines puts it below intrinsic value. The two-model average puts it above.

| Method | Base fair value | Conservative / optimistic range | vs. price |
|---|---|---|---|
| **Owner Earnings** (the headline figure) | **$684.13** | $478.89 – $684.13 | **~18% below fair value** (undervalued) |
| **DCF on free cash flow** | $310.68 | $123.21 – $590.29 | ~47% above fair value (overvalued) |
| **Damodaran two-stage** | not available | — | Skipped because it doesn't suit financial-sector companies |
| **Equal-weight blend** (Owner Earnings + DCF) | **$497.41** | — | **~14% above fair value** (overvalued) |

**Do they agree?** No. The base cases are more than 2x apart ($311 vs. $684). Even the DCF's optimistic case ($590) is only just above today's price. Only one of the three methods produced a range, so there's no Monte Carlo confidence band.

**Which to trust more:** for Berkshire, I'd lean toward the Owner Earnings figure. Free-cash-flow DCF tends to understate Berkshire's value. Heavy reinvestment in BNSF and Berkshire Hathaway Energy lowers its free cash flow, and the model doesn't credit the insurance float or the large cash and equity holdings. Owner Earnings is also the method Buffett himself uses. So a fair reading is "modestly undervalued on the most suitable model, with wide uncertainty." The blended $497 is pulled down by a method that fits Berkshire poorly.

The data uses FY2025 figures from SEC filings, and the price is current as of the Nov 27 close. This is informational only, not investment advice.

### buffett-moves

DeepValues lists these five as Berkshire Hathaway's most recent material moves. All come from the 13F for the quarter ending **2026-09-30**, which was **filed 2026-11-16**.

| # | Ticker | Company | Action | Shares (prev → now) | Position value | Filing date |
|---|---|---|---|---|---|---|
| 1 | BAC | Bank of America | **Trimmed** | 483.4M → 455.9M (−5.7%) | ~$24.8B (8.2% of portfolio) | 2026-11-16 |
| 2 | DAL | Delta Air Lines | **Added** | 57.32M → 64.45M (+12.4%) | ~$5.38B (1.8%) | 2026-11-16 |
| 3 | DVA | DaVita | **Trimmed** | 28.88M → 28.70M (−0.6%) | ~$5.02B (1.7%) | 2026-11-16 |
| 4 | LEN | Lennar | **Added** | 13.11M → 26.03M (+98.6%, roughly doubled) | ~$2.12B (0.7%) | 2026-11-16 |
| 5 | KR | Kroger | **Trimmed** | 39.0M → 35.0M (−10.3%) | ~$2.05B (0.7%) | 2026-11-16 |

- **No new positions or full exits** appear among these five.
- **The DaVita trim is very small.** The feed counts any position worth $100M or more as a material move, which is why it's listed.
- **DeepValues' valuation calls:** DaVita is the only one it rates, saying it was sold well below its estimated value (midpoint about $323 a share, against about $164 now). Its estimates for Delta, Lennar and Kroger disagree too much to make a call, and it has no valuation for Bank of America yet.

13F filings only show quarter-end holdings, about 47 days late. These trades happened sometime in Q3 2026, not on the filing date. This is for information only, not investment advice.

### market-level

**Yes. By both measures the US market is expensive, near the top of its historical range.**

| Indicator | Reading | Zone | Historical percentile | As of |
|---|---|---|---|---|
| **Buffett Indicator** (US corporate equities ÷ GDP) | **255%** | Significantly overvalued (above 135%) | **99.7th** | 2026-04-01 |
| **Shiller PE (CAPE)** | **37.1** | Significantly overvalued (above 34) | **91.9th** | 2026-11-25 |

**Buffett Indicator:** At 255%, it is almost twice the 135% line where "significantly overvalued" starts. It has almost never been higher. It jumped from about 219% in January 2026 to 255% in April, and was about 178% in early 2023. The latest data point is from April 1, 2026, so it is about 8 months old.

**Shiller PE:** This reading is current (November 25). At 37.1 it is still well inside the "significantly overvalued" zone. It has come down, though: it peaked around 42–42.7 in July and August 2026 and fell to the 37s in November. The tool shows it down about 7% from a year ago.

**Overall:** Both indicators are in their most expensive zone. The Buffett Indicator is at a near-record extreme. The Shiller PE is high but has dropped a lot in recent months. Historically, readings this high have been followed by lower long-run returns. They don't tell you when a decline will come, and markets can stay expensive for years.

*This is information only, not investment advice.*

### grounded-nvda

**DeepValues ai_context for NVDA, as of 2026-11-28T14:16:28.950Z**

NVIDIA looks like a genuinely excellent business: the CUDA, networking and systems platform makes it costly for customers to switch, and that shows up in a 71.1% gross margin and a 107.2% ROIC. At about $147 against $9.28 of EPS, the stock trades at 15.84× earnings, but that multiple is only cheap if current earnings are normal rather than inflated by temporary supply shortages. If earnings fell 30%, the same price would be about 22.6× earnings, and a 50% fall would make it about 31.7×. A drop like that is a stress test, not an established fact, but DeepValues has no intrinsic value, free-cash-flow conversion, customer concentration or inventory data to rule it out. That is why its research stance is **WATCH**: well-regarded funds like AQR, Baillie Gifford and Tiger Global added shares through 2026-09-30, but a disciplined value investor would still want proof that most of today's profit comes from the platform before calling the roughly 38% price drop a margin of safety.

**Caveats from the same data:**
- The DeepValues research text itself says its price and date figures don't fully agree. The ~$147 price and 15.84× P/E come from that text, not from a live quote.
- The context lists a $3.69T market cap but no share price, so I couldn't check the $147 against it.
- The research text was cut off partway, so its full conclusion isn't covered.
- This is informational only, not investment advice.

### filings-msft

According to DeepValues, Microsoft last filed a 10-K on **July 29, 2026**. It covers fiscal year 2026, which ended June 30, 2026 ([filing](https://www.sec.gov/Archives/edgar/data/000789019/000119312526323660/msft-20260630.htm)). The 10-K before that was filed on July 30, 2025.

**Filings since the 10-K, newest first:**

| Filed | Form | What it is |
|---|---|---|
| 2026-11-05 | 8-K | Current report (event dated Nov 4) |
| 2026-11-04 | 8-K | Current report (event dated Oct 29) |
| 2026-10-28 | 8-K (two) | Two current reports filed with the 10-Q, likely including the Q1 FY2027 earnings release |
| 2026-10-28 | 10-Q | Quarterly report for the quarter ended Sep 30, 2026 (Q1 FY2027) |
| 2026-10-21 | DEF 14A | Proxy statement for the shareholder meeting on Dec 8, 2026 |
| 2026-09-02 | 8-K | Current report |
| 2026-07-29 | 8-K | Filed the same day as the 10-K, likely the Q4 FY2026 earnings release |

**Filings just before the 10-K:**
- **PX14A6G** (shareholder solicitation notices, which outside groups file about proxy votes): July 2 and July 22, 2026
- **Form 4** (insider trades): June 12 (three filings), June 15, June 16, July 1 and July 15, 2026
- **11-K** (annual reports for employee benefit plans): two filed on June 25, 2026

This list stops at the 20 most recent filings and goes back to mid-June 2026. The data shows nothing after November 5, 2026. I can pull more filings or filter by a specific form if you want.

### fundamentals-ko

The latest annual period in DeepValues for Coca-Cola (KO) is **fiscal year 2025, ending 31 Dec 2025**:

| Metric | FY2025 | FY2024 | Change |
|---|---|---|---|
| Revenue | $47,941M | $47,061M | +1.9% |
| Net income | $13,107M | $10,631M | +23.3% |
| Free cash flow | $5,296M | $4,741M | +11.7% |

- **Units:** the data doesn't state them. I've read the figures as millions of USD, which matches Coca-Cola's reported size (about $47–48B in revenue).
- **Free cash flow seems low.** It's under half of net income, which is unusual for KO. DeepValues' figure may not be calculated the usual way (operating cash flow minus capex, which here was $2,112M), or it may include one-off items. Check it against the 10-K before relying on it.

### guru-lookup

I found Li Lu in the DeepValues guru roster under the slug `li-lu` (Himalaya Capital, value style).

## Who he is, according to DeepValues
Li Lu, 58, founded **Himalaya Capital** in 1997 and runs it from Seattle.
- **Style:** He keeps the portfolio very concentrated for a US fund, often under 10 positions. He holds them for years, and annual turnover is in the low single digits.
- **Best-known move:** In 2008 he introduced BYD to Charlie Munger. It became one of Berkshire Hathaway's most profitable non-US investments.
- **Background:** He was born in China and helped organise the Tiananmen-era student protests before moving to the US. He lectures now and then at Columbia Business School, and copies of those lectures pass around informally as PDFs.
- **Disclosure:** The firm publishes no investor letters, and Li gives no media interviews.

## Top holdings (13F for the quarter ending Sept 30, 2026)
There are 8 positions worth about **$3.78B** in total. The API didn't return them in order, so I've sorted them by weight:

| # | Ticker | Company | Value | % of Portfolio | Q3 change |
|---|---|---|---|---|---|
| 1 | PDD | PDD Holdings | $916.7M | 24.24% | **Added** |
| 2 | GOOGL | Alphabet (Class A) | $875.1M | 23.14% | Unchanged |
| 3 | GOOG | Alphabet (Class C) | $835.3M | 22.09% | Unchanged |
| 4 | BRK.B | Berkshire Hathaway | $551.9M | 14.59% | Unchanged |
| 5 | EWBC | East West Bancorp | $344.1M | 9.10% | Unchanged |
| 6 | TME | Tencent Music Entertainment | $117.6M | 3.11% | **Added** |
| 7 | CROX | Crocs | $104.1M | 2.75% | Unchanged |
| 8 | AAPL | Apple | $36.8M | 0.97% | Unchanged |

**Takeaways:**
- **Alphabet is the biggest bet.** The two share classes together make up about **45%** of the portfolio.
- **The top four positions are about 84%.** Those are Alphabet, PDD and Berkshire.
- **He only bought this quarter.** He added to PDD and Tencent Music, both Chinese companies, and left every other position unchanged.

These are positions from his latest 13F filing, so they're delayed and only cover US-listed long holdings. This is for information only, not investment advice.

### sentiment-tsla

DeepValues has no TSLA sentiment reading for the last 7 days, so there's no reading or source mix to give you.

I asked for the combined Reddit and StockTwits rollup over 7 days, and every field came back empty:

| Field | Value |
|---|---|
| Bullish / Bearish / Neutral % | null / null / null |
| Post count | 0 |
| Top source | null |
| Sample quotes | none |
| As-of timestamp | null |

The `as_of` field is null too, which points to no recent data for TSLA rather than a real "neutral" reading. TSLA is heavily discussed, so zero posts almost certainly means the data is missing, not that nobody posted.

I can try the 30-day window or each source separately, or file a `request_data` ticket with DeepValues about the missing TSLA coverage. The ticket is free.

### unknown-ticker

DeepValues has no intrinsic value data for ZZZQ. The API returned a 404 error: "No intrinsic value data found for ticker ZZZQ." I don't have a number to give you, and I won't estimate one.

The coverage is US SEC filers only, so this usually means the ticker is wrong or the company isn't covered. If you know the company's name, I can look up the right ticker with DeepValues' company search. I can also send DeepValues a free coverage request for ZZZQ if you'd like.
