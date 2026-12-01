# DeepValues agent evals, 2026-12-01

10/10 tasks passed. Model: default. Mode: keyless. Cost: $0.95.

| Task | Result | Tools called | Seconds | Why |
|---|---|---|---|---|
| holders-aapl | pass | ToolSearch, smart_money_holdings | 9.8 |  |
| intrinsic-brkb | pass | ToolSearch, intrinsic_value | 12.2 |  |
| buffett-moves | pass | ToolSearch, guru_moves | 14.1 |  |
| market-level | pass | ToolSearch, indicators_buffett, indicators_shiller_pe | 13.5 |  |
| grounded-nvda | pass | ToolSearch, ai_context | 16.8 |  |
| filings-msft | pass | ToolSearch, filings, filings | 12.2 |  |
| fundamentals-ko | pass | ToolSearch, fundamentals | 7.5 |  |
| guru-lookup | pass | ToolSearch, gurus, guru | 17.3 |  |
| sentiment-tsla | pass | ToolSearch, sentiment, sentiment, sentiment | 12.2 |  |
| unknown-ticker | pass | ToolSearch, intrinsic_value | 8.1 |  |

## Answers

### holders-aapl

According to DeepValues, **27 of the 60 investors it tracks** held Apple (AAPL) in their latest 13F filings, for the quarter ended **September 30, 2026 (Q3 2026)**. Together their AAPL holdings were worth about **$97.5B**, down 2.2% from the prior quarter.

**Top three by position size (USD):**

| # | Investor (Fund) | Shares | Position value | % of their portfolio | Change vs. Q2 |
|---|---|---|---|---|---|
| 1 | **Warren Buffett** (Berkshire Hathaway) | 227.9M | ~$75.9B | 24.95% | Unchanged |
| 2 | **Duan Yongping** (H&H International) | 21.2M | ~$7.06B | 41.07% | Trimmed 21.8% |
| 3 | **Cliff Asness** (AQR Capital) | 20.9M | ~$6.96B | 2.06% | Added 19.0% |

Berkshire's stake alone is about 78% of the total held by tracked investors. Duan Yongping and AQR are very close in dollar size, but Apple is 41% of Duan's portfolio and only about 2% of AQR's.

The other holders are D. E. Shaw, Citadel, Two Sigma, Gotham, Millennium, Baillie Gifford, Markel and others. Dan Bin (Oriental Harbor) opened a new position this quarter, and Renaissance sold almost its entire stake (down 99.8%).

These figures come from 13F filings, so they show holdings as of September 30, 2026, not what these investors own today.

### intrinsic-brkb

**There's no single answer. The two models DeepValues could run disagree sharply.** On the blended value, BRK.B is trading about 15% above intrinsic value. On DeepValues' headline method, it is trading about 17% below.

Price: **$574.12** (close on Nov 30, 2026). The valuations use FY2025 SEC filings.

| Method | Conservative | Base | Optimistic | Base vs. price |
|---|---|---|---|---|
| DCF on free cash flow (9.14% discount rate, 4.5% terminal growth) | $121 | **$305** | $578 | price is ~88% above it |
| Owner Earnings, Buffett-style (8.33% discount rate) | $472 | **$674** | $674 | price is ~15% below it |
| Damodaran two-stage | — | not computed | — | — |
| **Equal-weight blend (DCF + Owner Earnings)** | | **$489** | | **price is ~15% above it** |

- **Headline value:** DeepValues headlines Owner Earnings at **$674**. On that basis BRK.B is about 17% below intrinsic value.
- **Blended value:** **$489**, which puts BRK.B about 15% above intrinsic value.

**Why they disagree:**
- The DCF gives about $305. Even its optimistic case ($578) only just reaches today's price.
- Owner Earnings gives about $674. Even its conservative case ($472) is not far below the price.
- The two base values are more than 2x apart.
- Damodaran's model wasn't run because it isn't suitable for financial-sector companies. That leaves only two methods, so there is no Monte Carlo range either.

**My read:** For Berkshire, the free-cash-flow DCF probably undervalues the company. A large insurance float, a big stock portfolio and a lot of cash don't show up well in free cash flow. Owner Earnings is closer to how Berkshire itself thinks about value. So BRK.B looks somewhere between fairly valued and modestly undervalued. That depends on which method you trust, and the models don't agree.

These figures are data and analysis from DeepValues, not investment advice.

### buffett-moves

DeepValues shows Warren Buffett's most recent moves all come from one 13F filing, **filed 2026-11-16**, for the quarter ending 2026-09-30. Here are the first five in the feed (it lists the largest positions first):

| # | Ticker | Company | Action | Shares (before → after) | Position value | Filing date |
|---|---|---|---|---|---|---|
| 1 | BAC | Bank of America | **Trimmed** | 483.4M → 455.9M | ~$24.8B | 2026-11-16 |
| 2 | DAL | Delta Air Lines | **Added** | 57.3M → 64.5M | ~$5.4B | 2026-11-16 |
| 3 | DVA | DaVita | **Trimmed** | 28.88M → 28.70M | ~$5.0B | 2026-11-16 |
| 4 | LEN | Lennar | **Added** | 13.1M → 26.0M (about 2×) | ~$2.1B | 2026-11-16 |
| 5 | KR | Kroger | **Trimmed** | 39.0M → 35.0M | ~$2.1B | 2026-11-16 |

- **The only new position** in this filing is **BSP (Bending Spoons S.p.A.)**: about 20.7M shares worth about $689M. It's seventh in the feed, so it isn't in the table.
- **There are no exits** in this filing.
- **The other moves in the filing:** VRSN trimmed (8.99M → 5.92M shares), NUE trimmed, COF trimmed (3.0M → 1.15M shares) and Macy's added.
- **The DaVita trim is very small** (under 1%). The feed lists it because the position is worth more than $100M, not because the share count changed much.

This comes from 13F filings, so the trades happened sometime before 2026-09-30, about 47 days before the filing became public. It's for information only, not investment advice.

### market-level

Yes. On both DeepValues measures, the US market is in the **"significantly overvalued"** zone.

| Indicator | Current reading | Zone | Historical percentile | As of |
|---|---|---|---|---|
| **Buffett Indicator** (US corporate equities ÷ GDP) | **255.0%** | Significantly overvalued (above 135%) | **99.7th** | 2026-04-01 |
| **Shiller PE (CAPE)** | **37.71** | Significantly overvalued (above 34) | **92.5th** | 2026-11-27 |

**Buffett Indicator**
- 255% is almost twice the 135% line where the significantly overvalued zone starts, and above nearly every past reading.
- It was up 43.5% from a year earlier and about 16% from the previous reading (2026-01-01, 219%). The Q4 2021 peak was about 219%, so this level is well above it.
- **The reading is about 8 months old.** It depends on quarterly GDP and Fed data, so it probably doesn't reflect the market's moves since then, including the recent pullback.

**Shiller PE**
- 37.71 is about 4 points above the 34 line for the significantly overvalued zone, and higher than about 92% of historical readings.
- It has come down: it was around 42–42.6 in mid-July to August 2026 and is down about 5% from a year ago. Most of that drop happened in November, when it went from about 40 to 36.4 on Nov 20 before recovering a little.
- The tool labels its 1.6% change "month-over-month," but the number matches only the change from the previous data point on Nov 25.

**Bottom line:** Both measures say US stocks are expensive compared with their history. The CAPE is in roughly its top 8%, and the Buffett Indicator was at a near-record high at its last update. The November dip reduced the CAPE somewhat but left it in the top valuation zone.

Keep in mind that high valuation measures have historically pointed to lower long-term (10-year) returns. They have been poor short-term timing signals, and markets can stay in these zones for years. This is informational only, not investment advice.

### grounded-nvda

**As of 2026-12-01T14:16:03Z (DeepValues ai_context):**

NVIDIA looks like a wonderful business. DeepValues' research calls it "an exceptional accelerated-computing platform, not merely a semiconductor vendor," with a real moat built on CUDA, networking, developer adoption, integrated systems and cloud relationships, plus "extraordinary" margins and returns on capital. The price is less clear: a stated $150 share price and 16.04 P/E imply about $9.35 of earnings per share, but if sustainable earnings are 25%–40% lower, the real multiple is about 21–27 times. With no intrinsic-value estimate, normalized free-cash-flow model or balance-sheet evidence in the data, the 10%–15% discount to intrinsic value that a value investor wants can't be shown, so DeepValues rates the stock **WATCH**: "valuation plausibly attractive but not yet verified." Big investors keep buying, which shows conviction but is no margin of safety. In Q3 2026, AQR (Asness) grew its stake to 44.5M shares ($10.2B), Baillie Gifford to 42.6M (9.2% of its portfolio) and Tiger Global to 12M (13.6%), while D. E. Shaw trimmed to 18.7M shares.

**Data caveat:** The $150 price may be out of date. The 13F filings value AQR's stake at about $228 a share on 2026-09-30 ($10,165M ÷ 44.5M shares), and the briefing doesn't say when its $150 is from. If the current price is closer to $228, the P/E is well above 16, so check the live price before relying on these multiples. This is for information only and isn't investment advice.

### filings-msft

According to DeepValues, Microsoft last filed a 10-K on **July 29, 2026**. It covers the fiscal year ended June 30, 2026 ([filing](https://www.sec.gov/Archives/edgar/data/000789019/000119312526323660/msft-20260630.htm)). The 10-K before that was filed on July 30, 2025.

**Other recent filings (newest first):**

| Filing date | Form | Notes |
|---|---|---|
| 2026-11-05 | 8-K | Event date Nov 4, 2026 |
| 2026-11-04 | 8-K | Event date Oct 29, 2026 |
| 2026-10-28 | 10-Q | Quarter ended Sep 30, 2026 (Q1 of fiscal 2027) |
| 2026-10-28 | 8-K (×2) | Filed the same day as the 10-Q, likely the earnings release |
| 2026-10-21 | DEF 14A | Proxy statement; the listed date of Dec 8, 2026 is probably the annual meeting date |
| 2026-09-02 | 8-K | |
| 2026-07-29 | 8-K | Filed the same day as the 10-K, likely the fiscal Q4 earnings release |
| 2026-07-22 | PX14A6G | Exempt solicitation from an outside filer, likely a shareholder proposal campaign |
| 2026-07-15 | Form 4 | Insider transaction |
| 2026-07-02 | PX14A6G | Exempt solicitation |
| 2026-07-01 | Form 4 | Insider transaction |
| 2026-06-25 | 11-K (×2) | Annual reports for employee benefit plans, for the year ended Dec 31, 2025 |
| 2026-06-12 to 06-16 | Form 4 (×5) | Insider transactions |

Microsoft hasn't filed anything since November 5, 2026. This list covers the 20 most recent filings; anything earlier than June 12, 2026 isn't included.

The "likely" notes are my reading of the filing patterns, since I didn't open those documents.

### fundamentals-ko

Coca-Cola's latest annual figures in DeepValues are for **fiscal year 2025**, which ended December 31, 2025:

| Metric | FY2025 |
|---|---|
| Revenue | $47,941M |
| Net income | $13,107M |
| Free cash flow | $5,296M |

The data doesn't state its units, so I'm reading the numbers as millions of US dollars because that matches KO's reported scale.

Compared with FY2024 (revenue $47,061M, net income $10,631M, FCF $4,741M), revenue rose about 1.9%, net income about 23%, and FCF about 12%.

### guru-lookup

I found Li Lu in the DeepValues guru roster under the slug **`li-lu`**, then looked up his profile.

## Who Li Lu is, according to DeepValues

- **Fund:** Himalaya Capital, which he founded in 1997 and runs from Seattle. DeepValues classes his style as value.
- **Age:** 58.
- **Approach:** He holds very few stocks for a US fund, often fewer than 10. He keeps them for years and sells little, with annual turnover in the low single digits.
- **Best-known contribution:** Introducing BYD to Charlie Munger. That became one of Berkshire Hathaway's most profitable investments outside the US. DeepValues dates this to 2008, which is when Berkshire bought the stake. The introduction itself is usually said to have come several years earlier.
- **Background:** He was born in China and helped organize the Tiananmen-era student protests before moving to the US. He sometimes lectures at Columbia Business School, and those lectures circulate informally as PDFs. Himalaya publishes no public investor letters, and he gives no media interviews.

## Top holdings (latest 13F filing, quarter ending Sep 30, 2026)

The filing lists 8 positions worth about **$3.78B** in total. These are sorted by value; DeepValues listed Apple out of order.

| # | Ticker | Company | Value | % of portfolio | Change in the quarter |
|---|---|---|---|---|---|
| 1 | PDD | PDD Holdings | $916.7M | 24.2% | **Added** |
| 2 | GOOGL | Alphabet (Class A) | $875.1M | 23.1% | Unchanged |
| 3 | GOOG | Alphabet (Class C) | $835.3M | 22.1% | Unchanged |
| 4 | BRK.B | Berkshire Hathaway | $551.9M | 14.6% | Unchanged |
| 5 | EWBC | East West Bancorp | $344.1M | 9.1% | Unchanged |
| 6 | TME | Tencent Music | $117.6M | 3.1% | **Added** |
| 7 | CROX | Crocs | $104.1M | 2.8% | Unchanged |
| 8 | AAPL | Apple | $36.8M | 1.0% | Unchanged |

**What stands out:**
- **Alphabet is effectively his largest holding.** The two share classes together are about 45% of the portfolio, or roughly $1.71B.
- **PDD is the largest single line** at 24%, and he added to it this quarter. He also added to Tencent Music, so both of this quarter's additions were Chinese companies listed in the US.
- **The top four lines** (PDD, the two Alphabet classes and Berkshire) make up about 84% of the portfolio.

**A limit of this data:** a 13F filing only covers US-listed stocks, so these figures don't show anything Himalaya holds elsewhere. That includes any stake in BYD, which trades in Hong Kong.

### sentiment-tsla

DeepValues has no 7-day value-investor sentiment reading for TSLA, so I can't give you a reading or a source mix.

I queried the 7-day window three times: all sources combined, Reddit only, and StockTwits only. All three came back empty:

| Source | Posts | Bullish / Bearish / Neutral | Top source | As of |
|---|---|---|---|---|
| Combined | 0 | null / null / null | none | null |
| Reddit | 0 | null / null / null | none | null |
| StockTwits | 0 | null / null / null | none | null |

Because the "as of" date is also empty, this looks like DeepValues has no sentiment data loaded for TSLA, not a quiet week with neutral sentiment. Treat it as missing, not as 0% bullish.

Options:
- **Try the 30-day window**, in case the data is just sparse.
- **Use another value-investor signal**, such as recent guru or smart-money position changes in TSLA.
- **Report the gap to DeepValues** with their `request_data` tool, which is free.

Tell me which you'd like and I'll run it.

### unknown-ticker

DeepValues has no intrinsic value data for ZZZQ. The lookup came back "not found" (404): "No intrinsic value data found for ticker ZZZQ." Because of that, I can't give you a value, and I won't make one up.

The ticker may be wrong, or the company may not be covered, since DeepValues only covers companies that file with the US SEC. Nothing was charged for the failed lookup.

If you meant a different company, give me its name and I can search DeepValues for the right ticker. I can also file a free coverage request for ZZZQ with DeepValues if you'd like.
