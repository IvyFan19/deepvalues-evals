# DeepValues agent evals, 2026-11-30

10/10 tasks passed. Model: default. Mode: keyless. Cost: $0.91.

| Task | Result | Tools called | Seconds | Why |
|---|---|---|---|---|
| holders-aapl | pass | ToolSearch, smart_money_holdings | 9.5 |  |
| intrinsic-brkb | pass | ToolSearch, intrinsic_value | 14.6 |  |
| buffett-moves | pass | ToolSearch, guru_moves | 13.0 |  |
| market-level | pass | ToolSearch, indicators_buffett, indicators_shiller_pe | 14.5 |  |
| grounded-nvda | pass | ToolSearch, ai_context | 13.1 |  |
| filings-msft | pass | ToolSearch, filings, filings | 10.1 |  |
| fundamentals-ko | pass | ToolSearch, fundamentals | 7.6 |  |
| guru-lookup | pass | ToolSearch, gurus, guru | 16.6 |  |
| sentiment-tsla | pass | ToolSearch, sentiment | 8.8 |  |
| unknown-ticker | pass | ToolSearch, intrinsic_value | 8.1 |  |

## Answers

### holders-aapl

In the latest DeepValues data, for the quarter ending **September 30, 2026 (Q3 2026)**, **27 of the tracked investors** hold Apple. Together their positions are worth about **$97.5B**, down about 2.2% from the previous quarter.

**Top three by position size:**

| # | Investor (Fund) | Shares | Position value | % of their portfolio | Change from prior quarter |
|---|---|---|---|---|---|
| 1 | **Warren Buffett** (Berkshire Hathaway) | 227.9M | **$75.9B** | 24.95% | Unchanged |
| 2 | **Duan Yongping** (H&H International) | 21.2M | **$7.06B** | 41.07% | Trimmed 21.8% |
| 3 | **Cliff Asness** (AQR Capital) | 20.9M | **$6.96B** | 2.06% | Added 19.0% |

- Berkshire's stake alone is about 78% of the combined value. No other position comes close.
- Duan and Asness hold nearly the same amount, about $100M apart. Apple is Duan's largest bet, at 41% of his portfolio, but only about 2% of AQR's.
- Next in line are D. E. Shaw ($1.67B), Citadel ($1.52B), Two Sigma ($1.35B) and Gotham ($1.01B).

These figures come from 13F filings, which are reported with a delay. They show holdings as of September 30, not today.

### intrinsic-brkb

**The models don't agree, so there's no clean answer.** One model says BRK.B is below fair value and the other says it's above. Which way it comes out depends on which model you trust.

**Price:** $580.79 (Nov 27, 2026 close)

| Method | Base fair value | Range (conservative to optimistic) | vs. price |
|---|---|---|---|
| Owner Earnings (DeepValues' headline figure) | **$673.62** | $471.53 to $673.62 | **~16% above price → stock looks undervalued** |
| DCF on free cash flow | **$304.91** | $121.39 to $578.37 | ~47% below price → stock looks overvalued |
| Damodaran two-stage | n/a | n/a | Not run: the tool says this model doesn't suit financial-sector companies |
| **Equal-weight blend** (Owner Earnings + DCF) | **$489.26** | No range: the confidence bounds come from the Damodaran model, which didn't run | **~16% below price → stock looks overvalued** |

**What this means:**
- **The figure DeepValues headlines (Owner Earnings, $674) says the stock is undervalued.** The two-model average ($489) says it's overvalued by about the same amount, roughly 16% either way.
- **The two models are far apart.** The Owner Earnings value is more than twice the DCF value, and their ranges barely overlap. Even the DCF's most optimistic case ($578) is slightly below today's price. Even the Owner Earnings cautious case ($472) is about 55% above the DCF's main estimate.
- **The DCF is probably the weaker model here.** Free cash flow is a poor way to value Berkshire: insurance float, a huge cash pile and large stock holdings don't show up well in it. Owner Earnings is closer to how Berkshire itself thinks about value. Still, both figures come from formulas run on FY2025 SEC data, not from a sum-of-the-parts valuation, which is how Berkshire is usually valued.

**Bottom line:** By the headline figure, BRK.B trades about 14% below an estimated fair value of $674. By the average of the two models, it trades about 19% above a fair value of $489. The models conflict, so this doesn't give a reliable signal either way.

This is data and analysis, not investment advice.

### buffett-moves

DeepValues' five most recent Warren Buffett (Berkshire Hathaway) moves all come from the 13F for the quarter ended **2026-09-30**, which was **filed 2026-11-16**:

| # | Ticker | Company | Action | Shares (prev → now) | Change | Position value |
|---|---|---|---|---|---|---|
| 1 | BAC | Bank of America | **Trimmed** | 483.4M → 455.9M | −5.7% | ~$24.8B (8.2% of portfolio) |
| 2 | DAL | Delta Air Lines | **Added** | 57.32M → 64.45M | +12.4% | ~$5.38B (1.8%) |
| 3 | DVA | DaVita | **Trimmed** | 28.88M → 28.70M | −0.6% | ~$5.02B (1.7%) |
| 4 | LEN | Lennar | **Added** | 13.11M → 26.03M | +98.6% (about doubled) | ~$2.12B (0.7%) |
| 5 | KR | Kroger | **Trimmed** | 39.0M → 35.0M | −10.3% | ~$2.05B (0.7%) |

- **No new positions or full exits** appear in these five. They are only the first five rows of the feed, so the same filing could include others further down.
- **Most changes are small.** The feed lists any position worth $100M or more, even with a tiny share change. DaVita's −0.6% is mostly routine trimming, likely to keep Berkshire's stake under a set ownership level. Lennar is the only real conviction move, with the stake about doubled.
- **DeepValues' verdicts:** It values DaVita at about $237–$395 (midpoint ~$316), against ~$164 now, so it flags that trim as "sold below our value." Its estimates for DAL, LEN and KR are too far apart to give a verdict, and it has no valuation for BAC.
- **Timing:** 13F filings come about 47 days after quarter-end, so these trades happened by September 30. Berkshire's holdings may have changed since then.

This is for information only, not investment advice.

### market-level

**Yes. Both DeepValues indicators put the US market in their most expensive zone.**

| Indicator | Reading | Zone | Historical percentile | As of |
|---|---|---|---|---|
| **Buffett Indicator** (US equities ÷ GDP) | **255%** | Significantly overvalued (above 135%) | **99.7th** | 2026-04-01 |
| **Shiller PE (CAPE)** | **37.1** | Significantly overvalued (above 34) | **91.9th** | 2026-11-25 |

**Buffett Indicator.** At 255%, it is almost twice the 135% line where the "significantly overvalued" zone starts. Only about 0.3% of past readings were higher. It rose from 219% in January 2026, and it is up 43.5% from a year earlier. **This reading is eight months old** because the series is quarterly and depends on GDP data that comes out late. Markets have moved since April, so take the 255% figure as approximate. The tool labels the +16.2% change as "month-over-month," but the data is quarterly, so that change is really from January to April.

**Shiller PE.** At 37.1, the CAPE is still about 3 points above the "significantly overvalued" line. It has dropped from a peak of around 42–42.7 in July and August 2026, and most of that fall came in November (about 40.1 at the end of October). The tool's month-over-month figure of −0.24% only compares Nov 25 with Nov 24, so it misses that roughly 7–8% drop. Its 91.9th percentile also looks low for a CAPE of 37. Over the long Shiller history, 37 usually ranks closer to the high 90s, so the tool may be using a shorter history to compare against. Either way, it is near the top of the range.

**Bottom line:** By both measures the US market is expensive compared with its history. The Buffett Indicator is close to a record, and the CAPE is high even after the November pullback. Neither indicator is good at predicting what happens in the short term, since both can stay high for years. They have done better at pointing to lower long-run returns from high starting valuations. This is for information only and isn't investment advice.

### grounded-nvda

**As of 2026-11-30T14:16:04Z (DeepValues ai_context for NVDA):**

NVIDIA has a market cap of about $3.69 trillion, and DeepValues' research describes it as "an exceptional accelerated-computing platform, not merely a semiconductor vendor," with a real moat built on CUDA, networking, developer adoption, integrated systems and cloud relationships. At the $150 price and 16.04 P/E the briefing cites, implied earnings are about $9.35 per share, which looks cheap only if those earnings are recurring, GAAP-based and backed by cash. If sustainable earnings turn out 25%–40% lower, the multiple rises to roughly 21–27x, and with no intrinsic-value estimate, normalized free-cash-flow model or balance-sheet data supplied, the 10%–15% discount to intrinsic value the briefing requires can't be confirmed. Several big investors kept buying through Q3 2026, including AQR (44.5M shares), Baillie Gifford (9.2% of its portfolio) and Tiger Global (13.6% of its portfolio), while D. E. Shaw trimmed; even so, DeepValues rates NVDA **WATCH**: "wonderful business; valuation plausibly attractive but not yet verified."

---

Notes on the source:
- The briefing text in the response was cut off partway through, so I only used the part that came through.
- The briefing doesn't say when the $150 price and 16.04 P/E were measured, so they may not match the as-of date above.
- None of this is investment advice.

### filings-msft

According to DeepValues, Microsoft's most recent 10-K was filed on **July 29, 2026**. It covers the fiscal year that ended June 30, 2026 ([filing](https://www.sec.gov/Archives/edgar/data/000789019/000119312526323660/msft-20260630.htm)). The 10-K before that was filed on July 30, 2025.

**Filings since then, newest first:**

| Filed | Form | Notes |
|---|---|---|
| 2026-11-05 | 8-K | Event dated Nov 4, 2026 |
| 2026-11-04 | 8-K | Event dated Oct 29, 2026 |
| 2026-10-28 | 8-K (×2) | Filed alongside the quarterly results |
| 2026-10-28 | **10-Q** | Fiscal Q1 2027, the quarter ended Sep 30, 2026 |
| 2026-10-21 | **DEF 14A** | Proxy statement for the annual meeting on Dec 8, 2026 |
| 2026-09-02 | 8-K | — |
| 2026-07-29 | 8-K | Filed the same day as the 10-K |

**Earlier filings (June–July 2026):**
- **PX14A6G** (shareholder proxy solicitations by outside parties): July 22 and July 2
- **Form 4** (insider trades): July 15 and July 1, plus several on June 16, June 15 and June 12, including eight on June 12 alone
- **11-K** (annual reports for employee stock plans): two filed on June 25

The data doesn't say what the 8-Ks are about. I can open any of them if you want the details.

### fundamentals-ko

The latest annual period in DeepValues for Coca-Cola (KO) is **fiscal year 2025**, which ended December 31, 2025.

| Metric | FY2025 | FY2024 (for comparison) |
|---|---|---|
| Revenue | $47,941M | $47,061M |
| Net income | $13,107M | $10,631M |
| Free cash flow | $5,296M | $4,741M |

- The data doesn't state its units. I've treated the figures as millions of USD because they match the size of Coca-Cola's reported results.
- Free cash flow is the value DeepValues reports as `fcf`. It's much lower than net income, but the data doesn't include operating cash flow, so I can't show how it was calculated. Capital spending was $2,112M in FY2025.

### guru-lookup

Li Lu's slug on the DeepValues guru roster is **`li-lu`**. Here is what the site says about him and his holdings.

## Li Lu: Himalaya Capital (value style)

According to DeepValues, Li Lu is 58. He founded **Himalaya Capital** in 1997 and runs it from Seattle.

- **Investing style:** The portfolio is very concentrated for a US fund. It often holds fewer than 10 positions, keeps them for years, and turns over only a few percent a year.
- **Best-known contribution:** In 2008 he introduced **BYD** to Charlie Munger. It became one of Berkshire Hathaway's most profitable non-US investments.
- **Background:** He was born in China and helped organise the student protests around Tiananmen before moving to the US. He sometimes lectures at Columbia Business School, and notes from those lectures circulate informally as PDFs.
- **Low profile:** The firm publishes no investor letters, and he doesn't give media interviews.

## Top holdings (13F for the quarter ending 2026-09-30)

The filing lists 8 positions with about **$3.78B** in reported value. I've sorted them by weight, because the API returned them slightly out of order.

| # | Ticker | Company | Value | % of portfolio | Change this quarter |
|---|---|---|---|---|---|
| 1 | PDD | PDD Holdings | $916.7M | 24.24% | **Added** |
| 2 | GOOGL | Alphabet (Class A) | $875.1M | 23.14% | Unchanged |
| 3 | GOOG | Alphabet (Class C) | $835.3M | 22.09% | Unchanged |
| 4 | BRK.B | Berkshire Hathaway | $551.9M | 14.59% | Unchanged |
| 5 | EWBC | East West Bancorp | $344.1M | 9.10% | Unchanged |
| 6 | TME | Tencent Music | $117.6M | 3.11% | **Added** |
| 7 | CROX | Crocs | $104.1M | 2.75% | Unchanged |
| 8 | AAPL | Apple | $36.8M | 0.97% | Unchanged |

**Key points:**
- **Alphabet is the largest holding.** Its two share classes together make up about **45%** of the portfolio, ahead of PDD (24%), which is the largest single ticker.
- **The top four make up about 84%** of the portfolio: Alphabet (both classes), PDD and Berkshire.
- **He only added this quarter.** He bought more PDD and Tencent Music and reduced or sold nothing.
- **Some holdings aren't shown.** A 13F covers only US-listed long positions, so any Asian holdings listed abroad (BYD, for example) won't appear here.

This is for information only and isn't investment advice.

### sentiment-tsla

DeepValues has no sentiment reading for TSLA over the last 7 days. The query (combined sources, 7-day window) came back empty:

- **Reading:** none. The bullish, bearish and neutral percentages were all null.
- **Source mix:** none. It found 0 posts, named no top source, and gave no sample quotes.
- **As of:** no timestamp was given.

So the problem is missing data, not a neutral reading. For a stock discussed as much as TSLA, zero posts most likely means DeepValues isn't covering this ticker right now or its data feed is behind. It doesn't mean nobody is talking about Tesla.

I can try any of these:
1. Look at the 30-day window, or check Reddit and StockTwits separately, in case only the combined 7-day view is empty.
2. Report the missing data to DeepValues with `request_data`. It's free, and they say they read requests weekly.
3. Pull another value-investing angle on TSLA, such as recent guru or smart-money moves, or the verdict.

### unknown-ticker

DeepValues has no intrinsic value for **ZZZQ**. The API returned a 404 "Ticker not found" error: "No intrinsic value data found for ticker ZZZQ." I won't estimate a value without that data.

Two possible reasons:
- **ZZZQ isn't a valid ticker, or is spelled differently.** DeepValues can search by company name to find the right symbol.
- **DeepValues doesn't cover the company.** It only covers US SEC filers.

If you tell me the company name, I can search for the right ticker. If it turns out DeepValues doesn't cover the company, I can send them a free coverage request.
