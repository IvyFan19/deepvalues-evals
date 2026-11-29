# DeepValues agent evals, 2026-11-29

10/10 tasks passed. Model: default. Mode: keyless. Cost: $0.91.

| Task | Result | Tools called | Seconds | Why |
|---|---|---|---|---|
| holders-aapl | pass | ToolSearch, smart_money_holdings | 14.6 |  |
| intrinsic-brkb | pass | ToolSearch, intrinsic_value | 17.7 |  |
| buffett-moves | pass | ToolSearch, guru_moves | 16.4 |  |
| market-level | pass | ToolSearch, indicators_buffett, indicators_shiller_pe | 15.9 |  |
| grounded-nvda | pass | ToolSearch, ai_context | 16.5 |  |
| filings-msft | pass | ToolSearch, filings, filings | 16.9 |  |
| fundamentals-ko | pass | ToolSearch, fundamentals | 11.3 |  |
| guru-lookup | pass | ToolSearch, gurus, guru | 20.2 |  |
| sentiment-tsla | pass | ToolSearch, sentiment, sentiment | 12.4 |  |
| unknown-ticker | pass | ToolSearch, intrinsic_value | 11.0 |  |

## Answers

### holders-aapl

The data is from the quarter ending **September 30, 2026** (Q3 2026), taken from 13F-HR filings. **27 of the tracked investors** hold Apple, with about **$97.5B** in AAPL between them, down 2.23% in value from the prior quarter.

**Top three by position size (USD):**

| # | Investor (Fund) | Shares | Position value | % of portfolio | Change vs. prior quarter |
|---|---|---|---|---|---|
| 1 | **Warren Buffett** (Berkshire Hathaway) | 227.9M | **$75.9B** | 24.95% | Unchanged |
| 2 | **Duan Yongping** (H&H International) | 21.2M | **$7.06B** | 41.07% | Trimmed 21.8% |
| 3 | **Cliff Asness** (AQR Capital) | 20.9M | **$6.96B** | 2.06% | Added 19.0% |

- Berkshire's stake makes up about 78% of the $97.5B all these investors hold together.
- Duan Yongping is second by dollar value, but Apple is a much bigger share of his portfolio (41%) than of Buffett's (25%).
- The next three are D. E. Shaw ($1.67B), Citadel ($1.52B) and Two Sigma ($1.35B). All three trimmed their positions.

13F data comes out about 45 days after each quarter ends, so these positions may have changed since. This is for information only, not investment advice.

### intrinsic-brkb

**The two working models disagree, so there's no clear answer.** One says BRK.B is overvalued and the other says it's undervalued. BRK.B last closed at **$580.79** (Nov 27, 2026).

| Method | Conservative | Base | Optimistic | Base vs. price |
|---|---|---|---|---|
| DCF on free cash flow | $121.39 | **$304.91** | $578.37 | about 47% below price |
| Owner Earnings | $471.53 | **$673.62** | $673.62 | about 16% above price |
| Damodaran two-stage | n/a | n/a | n/a | not run |
| **Equal-weight blend** | | **$489.26** | | **−15.8% (above fair value)** |

- **The blend says it's above intrinsic value.** The average of the two models, $489.26, is about 16% below today's price.
- **The DeepValues headline says it's below intrinsic value.** The apps lead with Owner Earnings, which gives $673.62, about 16% upside.
- **They're far apart.** The two base values differ by more than 2x. Even the DCF's optimistic case ($578) is just under the current price. The Owner Earnings conservative case ($472) is the only one of its numbers below the price.
- **The third model wasn't run.** The tool skips Damodaran for financial-sector companies, which it classes Berkshire as. That method is also the source of the Monte Carlo confidence ranges, so there aren't any here. The blend is just two numbers averaged.

The Owner Earnings figure is probably the better fit for Berkshire. That's my judgement, not something the tool says. A free-cash-flow DCF tends to undervalue a conglomerate built on insurance float with a large cash pile, and Owner Earnings is the Buffett-style measure. Read that way, the stock looks modestly undervalued. If you weight both models equally, it looks about 16% overvalued.

All valuations use FY2025 SEC filings. This is data analysis, not investment advice.

### buffett-moves

All five of Buffett's most recent moves in DeepValues come from one 13F filing, filed **2026-11-16** for the quarter ending 2026-09-30. None of them are new positions or exits.

| # | Ticker | Company | Action | Shares (prev → now) | Position value |
|---|---|---|---|---|---|
| 1 | BAC | Bank of America | **Trimmed** | 483.4M → 455.9M (−5.7%) | ~$24.8B (8.2% of portfolio) |
| 2 | DAL | Delta Air Lines | **Added** | 57.3M → 64.5M (+12.4%) | ~$5.4B (1.8%) |
| 3 | DVA | DaVita | **Trimmed** | 28.88M → 28.70M (−0.6%) | ~$5.0B (1.7%) |
| 4 | LEN | Lennar | **Added** | 13.1M → 26.0M (+98.6%, roughly doubled) | ~$2.1B (0.7%) |
| 5 | KR | Kroger | **Trimmed** | 39.0M → 35.0M (−10.3%) | ~$2.1B (0.7%) |

- **Why small trims appear:** DeepValues lists any position worth $100M or more, not only big share changes. That's why DaVita's 0.6% trim made the list.
- **Timing:** 13F holdings are as of the quarter end, so the trades happened sometime before 2026-09-30, about 47 days before the filing went public.
- **DeepValues' valuation notes:** For DaVita, its note says the sale happened below its intrinsic value estimate (about 30% below the midpoint). For DAL, LEN and KR, it says its estimates disagree too much to make a call. It has no valuation yet for BAC.

This is informational only, not investment advice.

### market-level

**Yes. By both measures the US market is expensive, and both sit in the "significantly overvalued" zone.**

| Indicator | Reading | Zone | Historical percentile | As of |
|---|---|---|---|---|
| **Buffett Indicator** (US corporate equities ÷ GDP) | **255%** | Significantly overvalued (above 135%) | **99.7th** | 2026-04-01 |
| **Shiller PE (CAPE)** | **37.1** | Significantly overvalued (above 34) | **91.9th** | 2026-11-25 |

**Buffett Indicator**
- At 255%, it's almost double the 115% upper bound of the "fair value" zone and higher than nearly every past reading.
- It rose from about 219% to 255% in a single quarter and is up about 44% year over year. The tool labels the quarterly jump as month-over-month because the data is quarterly.
- **Caveat:** the latest point is from April 1, 2026, about 8 months old, because it depends on quarterly Fed and GDP data. It doesn't show what prices have done since then.

**Shiller PE**
- At 37.1, it's above the 34 cutoff for "significantly overvalued" and above about 92% of history.
- It's lower than its recent peak. It reached about 42–42.7 in July and August 2026 and has fallen about 12% since, including a drop in mid-to-late November. It's down about 7% year over year.
- Even so, it's still higher than in most past periods. For context, it reached about 44 in the 1999–2000 peak.

**Bottom line:** Both measures put US stocks near the top of their historical range. The Shiller PE has eased recently but is still well into overvalued territory. In the past, readings this high have tended to come before below-average returns over the following 10 years. They have been poor at predicting what happens in the short term, and markets can stay expensive for years.

*This is informational only, not investment advice.*

### grounded-nvda

**A value investor's take on NVDA (DeepValues ai_context, as of 2026-11-29T14:16:19Z):**

DeepValues describes NVIDIA as "an exceptional accelerated-computing platform, not merely a semiconductor vendor," with a real moat built on CUDA, networking, developer adoption, integrated systems and cloud relationships, and "extraordinary" margins and returns on capital. At $150 and a stated P/E of 16.04 (about $9.35 of implied earnings per share, on a market cap near $3.69 trillion), the price looks low for a business this good, but only if those earnings recur and are backed by cash. If sustainable earnings turn out 25–40% lower, the effective multiple rises to about 21–27x, and with no intrinsic-value estimate, normalized free-cash-flow model or balance-sheet data, the required 10–15% discount to intrinsic value can't be confirmed. That's why DeepValues rates it **WATCH** ("wonderful business; valuation plausibly attractive but not yet verified"), even as Baillie Gifford (9.2% of its portfolio), Tiger Global (13.6%) and AQR all added shares in the quarter ending 2026-09-30 while D. E. Shaw trimmed.

The context gave no sector or industry, so I didn't make any claims about peers or the industry. This is for information only, not investment advice.

### filings-msft

According to DeepValues, Microsoft last filed a 10-K on **July 29, 2026**. It covers fiscal year 2026, which ended June 30, 2026 ([filing](https://www.sec.gov/Archives/edgar/data/000789019/000119312526323660/msft-20260630.htm)). The 10-K before that was filed on July 30, 2025, for fiscal year 2025.

**Filings since the 10-K, newest first:**

| Filing date | Form | Notes |
|---|---|---|
| 2026-11-05 | 8-K | Event dated Nov 4, 2026 |
| 2026-11-04 | 8-K | Event dated Oct 29, 2026 |
| 2026-10-28 | 8-K (two filed) | Filed the same day as the 10-Q |
| 2026-10-28 | **10-Q** | Q1 FY2027, quarter ended Sep 30, 2026 |
| 2026-10-21 | DEF 14A | Proxy statement for the shareholder meeting on Dec 8, 2026 |
| 2026-09-02 | 8-K | |
| 2026-07-29 | 8-K | Filed the same day as the 10-K |

**Filings shortly before the 10-K:**
- **PX14A6G** (shareholder proxy solicitations): July 22 and July 2, 2026
- **Form 4** (insider trades): July 15 and July 1, 2026; June 15 and June 16, 2026; and eight on June 12, 2026
- **11-K** (annual reports for employee benefit plans, covering the year ended Dec 31, 2025): two filed June 25, 2026

The 8-Ks filed on the same days as the 10-K and the 10-Q are probably earnings releases, since Microsoft usually files those together. DeepValues only gives dates and form types, though, so I haven't confirmed what any of the 8-Ks are about.

### fundamentals-ko

Coca-Cola's (KO) latest annual figures in DeepValues are for **fiscal year 2025**, the year ended December 31, 2025:

| Metric | FY2025 | FY2024 |
|---|---|---|
| Revenue | $47,941M | $47,061M |
| Net income | $13,107M | $10,631M |
| Free cash flow | $5,296M | $4,741M |

DeepValues doesn't state units. I've assumed millions of USD because the numbers match Coca-Cola's reported scale, with revenue of about $48B.

Compared with FY2024, revenue rose about 1.9%, net income about 23% and free cash flow about 12%.

Free cash flow is well below net income. DeepValues lists capital spending of only $2,112M, so the gap mostly comes from lower operating cash flow, not from investment. Its definition of free cash flow may also differ from Coca-Cola's own.

### guru-lookup

I found Li Lu's slug, `li-lu`, in the guru roster, then pulled his profile.

## Who Li Lu is, according to DeepValues

**Li Lu** (58) founded **Himalaya Capital** in 1997 and runs it from Seattle. DeepValues lists his style as **value**. Its profile says:

- **Concentrated:** he usually holds fewer than 10 positions, keeps them for years and trades very little (low single-digit annual turnover).
- **Best-known move:** in 2008 he introduced BYD to Charlie Munger. It became one of Berkshire Hathaway's most profitable non-US investments.
- **Background:** he was born in China and helped organise student protests during the Tiananmen era before moving to the US. He sometimes lectures at Columbia Business School, and those lectures circulate informally as PDFs.
- **Low profile:** the firm publishes no public investor letters, and the profile says Li gives no media interviews.

## Top holdings (13F filing for the quarter ending Sept 30, 2026)

About **$3.78B** across **8 positions**, largest first:

| # | Ticker | Company | Value | % of portfolio | Change |
|---|---|---|---|---|---|
| 1 | PDD | PDD Holdings | $916.7M | 24.2% | **Added** |
| 2 | GOOGL | Alphabet (Class A) | $875.1M | 23.1% | Unchanged |
| 3 | GOOG | Alphabet (Class C) | $835.3M | 22.1% | Unchanged |
| 4 | BRK.B | Berkshire Hathaway | $551.9M | 14.6% | Unchanged |
| 5 | EWBC | East West Bancorp | $344.1M | 9.1% | Unchanged |
| 6 | TME | Tencent Music | $117.6M | 3.1% | **Added** |
| 7 | CROX | Crocs | $104.1M | 2.8% | Unchanged |
| 8 | AAPL | Apple | $36.8M | 1.0% | Unchanged |

**Takeaways:**
- **Alphabet is the biggest bet.** Counting both share classes, it's about 45% of the portfolio.
- **The top four positions make up about 84%**: Alphabet, PDD and Berkshire.
- **He only added to positions this quarter.** He bought more PDD, which is now his largest single line, and more Tencent Music, so both Chinese consumer internet holdings grew. He held everything else steady.

A 13F filing only covers US-listed long positions, so it may not show his whole portfolio, including any Asian-listed holdings. This is informational only and not investment advice.

### sentiment-tsla

DeepValues has no sentiment reading for TSLA right now, so there's no source mix to give.

I asked for the last 7 days with Reddit and StockTwits combined. Every field came back empty:

- **Bullish / bearish / neutral:** none returned
- **Posts counted:** 0
- **Top source:** none
- **Sample quotes:** none
- **As-of date:** none

The last 30 days came back the same, so it isn't just a slow week. DeepValues seems not to be collecting or rolling up sentiment for TSLA at the moment. That empty result says nothing about whether investors are bullish or bearish.

DeepValues has a free `request_data` tool for flagging missing data, and I can use it to report the TSLA gap. I can also check the Reddit and StockTwits sources one at a time, though they'll probably be empty too.

### unknown-ticker

DeepValues has no intrinsic value data for ZZZQ. The API returned a 404 ("No intrinsic value data found for ticker ZZZQ"), so I can't give you a value, and I won't estimate one.

DeepValues only covers US SEC filers. The likely causes are that ZZZQ isn't a valid ticker, or it's a company DeepValues doesn't cover.

If you have a different symbol in mind, or know the company's name, I can look up the correct ticker with DeepValues' company search. I can also file a free coverage request for ZZZQ with DeepValues if you want them to add it.
