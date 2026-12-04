# DeepValues agent evals, 2026-12-04

10/10 tasks passed. Model: default. Mode: keyless. Cost: $0.84.

| Task | Result | Tools called | Seconds | Why |
|---|---|---|---|---|
| holders-aapl | pass | ToolSearch, smart_money_holdings | 9.2 |  |
| intrinsic-brkb | pass | ToolSearch, intrinsic_value | 12.8 |  |
| buffett-moves | pass | ToolSearch, guru_moves | 11.7 |  |
| market-level | pass | ToolSearch, indicators_buffett, indicators_shiller_pe | 12.5 |  |
| grounded-nvda | pass | ToolSearch, ai_context | 12.9 |  |
| filings-msft | pass | ToolSearch, filings, filings | 10.6 |  |
| fundamentals-ko | pass | ToolSearch, fundamentals | 7.3 |  |
| guru-lookup | pass | ToolSearch, gurus, guru | 14.8 |  |
| sentiment-tsla | pass | ToolSearch, sentiment | 8.1 |  |
| unknown-ticker | pass | ToolSearch, intrinsic_value | 7.7 |  |

## Answers

### holders-aapl

The data is from the **quarter ending September 30, 2026 (Q3 2026)**, the latest 13F quarter available. In that quarter, 27 of the 60 investors DeepValues tracks held AAPL, worth about **$97.5B** combined.

**Top three by position size (USD value):**

| # | Investor (Fund) | Shares | Position value | % of their portfolio | Change from prior quarter |
|---|---|---|---|---|---|
| 1 | **Warren Buffett** (Berkshire Hathaway) | 227.9M | ~$75.9B | 24.95% | Unchanged |
| 2 | **Duan Yongping** (H&H International) | 21.2M | ~$7.06B | 41.07% | Trimmed 21.8% |
| 3 | **Cliff Asness** (AQR Capital) | 20.9M | ~$6.96B | 2.06% | Added 19.0% |

D. E. Shaw (~$1.67B), Ken Griffin's Citadel (~$1.52B) and Two Sigma (~$1.35B) come next. Most holders trimmed their positions this quarter. Dan Bin (Oriental Harbor) was the only new buyer, and Jim Simons' Renaissance sold almost all of its stake (down 99.8%).

13F filings come out up to 45 days after the quarter ends, so these holdings may have changed since then.

### intrinsic-brkb

**The models disagree, so there's no clean answer.** It depends on which model you trust: one says BRK.B is about 15% undervalued and the other says it's about 50% overvalued.

BRK.B was **$574.46** at the 3 Dec 2026 close.

| Method | Fair value (base) | Range (conservative to optimistic) | vs. price |
|---|---|---|---|
| **Owner Earnings** (the value DeepValues headlines) | **$663.43** | $464.40 – $663.43 | **~15% below value** (+15.5% upside) |
| DCF on free cash flow | $284.43 | $114.90 – $536.14 | ~50% above value |
| Damodaran two-stage | — | — | Not computed: it doesn't apply to financial-sector companies |
| **Equal-weight blend** (OE + DCF) | **$473.93** | — | **~17.5% above value** (−17.5%) |

**How far apart they are:**
- The Owner Earnings value is 2.3× the DCF value.
- DeepValues only says "too uncertain to call" when the methods are more than 3× apart, so this still counts as a valid call. But it's a wide gap.
- Even the DCF's optimistic case ($536) is below today's price. Owner Earnings' conservative case ($464) is close to the blend.

**Which one to lean on:** For Berkshire I'd weight Owner Earnings more heavily.
- A DCF on reported free cash flow tends to undervalue Berkshire. Its insurance float, capital-heavy subsidiaries (BNSF, Berkshire Hathaway Energy) and large investment portfolio don't show up well in FCF.
- Owner Earnings was designed for businesses like this. It also leads the DeepValues apps for that reason.
- One thing to note: neither model explicitly values Berkshire's big cash pile and stock portfolio. That is the usual sum-of-the-parts or book-value check for this company.

**Bottom line:** On the headline Owner Earnings model, BRK.B trades about 15% **below** intrinsic value. The blend puts it about 17.5% **above**. The models don't agree, and the result depends on how much weight you give the FCF-based DCF.

Valuations are based on FY2025 SEC filings. This is data, not investment advice.

### buffett-moves

DeepValues lists these five moves as Berkshire Hathaway's most recent. All come from the 13F filed **2026-11-16**, which covers the quarter ended 2026-09-30:

| # | Ticker | Company | Action | Shares (prior → now) | Position value |
|---|---|---|---|---|---|
| 1 | BAC | Bank of America | **Trimmed** | 483.4M → 455.9M (−5.7%) | ~$24.8B (8.2% of portfolio) |
| 2 | DAL | Delta Air Lines | **Added** | 57.3M → 64.5M (+12.4%) | ~$5.4B (1.8%) |
| 3 | DVA | DaVita | **Trimmed** | 28.88M → 28.70M (−0.6%) | ~$5.0B (1.7%) |
| 4 | LEN | Lennar | **Added** | 13.1M → 26.0M (roughly doubled) | ~$2.1B (0.7%) |
| 5 | KR | Kroger | **Trimmed** | 39.0M → 35.0M (−10.3%) | ~$2.05B (0.7%) |

None of these five is a new position or a full exit. I asked only for the top 5, so other moves in the same filing may not be shown here.

- **DaVita:** the cut is under 1%. It shows up because the feed includes any position worth $100M or more, not only large share changes. It's probably share sales Berkshire has agreed to make to keep its stake below a set ownership level, though the feed doesn't say that.
- **Valuations:** DeepValues' own estimates are only usable for DaVita, which it values at about $241–$402 per share (midpoint $321) against a recent price of about $163. Its estimates for Delta, Lennar and Kroger vary too widely to give a verdict, and it has no valuation for Bank of America.
- **Timing:** 13F filings come out with a lag. These trades happened sometime before 2026-09-30 and were made public 47 days after the quarter ended.

This is for information only, not investment advice.

### market-level

Yes. By both DeepValues measures, the US stock market is expensive, near the top of its historical range.

| Indicator | Current reading | Zone | Historical percentile | As of |
|---|---|---|---|---|
| **Buffett Indicator** (US corporate equities ÷ GDP) | **255%** | Significantly overvalued (above 135%) | **99.7th** | 2026-04-01 |
| **Shiller PE (CAPE)** | **38.1** | Significantly overvalued (above 34) | **92.6th** | 2026-12-02 |

**Buffett Indicator:** At 255%, it is almost twice the 135% level where the "significantly overvalued" zone starts. It has been higher in only about 0.3% of past readings. It was up about 43.5% from a year earlier and had climbed from about 153% in mid-2022. This reading is eight months old, because the series is quarterly and depends on GDP data. It doesn't show anything that happened after April.

**Shiller PE:** At 38.1, it is above the 34 level where the "significantly overvalued" zone starts. It is down from its 2026 peak of about 42–43 in July and August. Most of that drop came in mid-to-late November, when it touched 36.4 on Nov 20. It is down about 4.5% over the past year. Even after the pullback, it sits in roughly the top 7–8% of its history.

Both indicators show stocks priced well above long-run norms. Historically, starting from levels like these has tended to mean lower returns over the following 10 years, but neither indicator is a good tool for timing the market over shorter periods. The recent pullback has made stocks somewhat less expensive, but they are still well into overvalued territory.

*This is for information only, not investment advice.*

### grounded-nvda

**NVIDIA (NVDA), per DeepValues ai_context as of 2026-12-04T14:15:57Z:** DeepValues calls NVIDIA "an exceptional accelerated-computing platform, not merely a semiconductor vendor." It says CUDA, networking, developer adoption, integrated systems and cloud relationships give the company a real moat, and that its margins and returns on capital are "extraordinary." At about $150 a share and a stated 16.04 P/E, implied earnings are around $9.35 a share, which looks cheap for a business this good. But if sustainable earnings turn out 25–40% lower, the effective multiple rises to about 21–27x, and with no intrinsic-value estimate, normalized free-cash-flow model or balance-sheet evidence, the required 10–15% discount to intrinsic value can't be confirmed. Smart money is mostly buying: Q3 2026 13F filings show additions from AQR, Baillie Gifford (9.2% of its portfolio), Millennium and Tiger Global (13.6%), with D. E. Shaw trimming. Even so, DeepValues rates the stock **WATCH**, summing it up as a "wonderful business; valuation plausibly attractive but not yet verified."

---

**Notes on the data:**
- The research briefing in the response was cut off partway through, so I only used the part that came back.
- The briefing doesn't say where the $150 price and 16.04 P/E come from or what date they're from. The reported market cap (about $3.69T) roughly fits a price near $150.
- The sector and industry fields came back as "n/a."
- This is for information only, not investment advice.

### filings-msft

According to DeepValues, Microsoft's most recent 10-K was filed on **July 29, 2026**, covering the fiscal year that ended June 30, 2026 ([filing](https://www.sec.gov/Archives/edgar/data/000789019/000119312526323660/msft-20260630.htm)). The 10-K before that was filed July 30, 2025.

**Other filings since that 10-K (newest first):**

| Filed | Form | Notes |
|---|---|---|
| 2026-11-05 | 8-K | Event dated Nov 4 |
| 2026-11-04 | 8-K | Event dated Oct 29 |
| 2026-10-28 | 8-K | Two 8-Ks filed that day, likely including the Q1 FY27 earnings release |
| 2026-10-28 | 10-Q | Quarter ended Sep 30, 2026 (Q1 FY27) |
| 2026-10-21 | DEF 14A | Proxy statement for the annual shareholder meeting on Dec 8, 2026 |
| 2026-09-02 | 8-K | |
| 2026-07-29 | 8-K | Filed the same day as the 10-K, likely the Q4 FY26 earnings release |

**Before the 10-K (June–July 2026):**
- **PX14A6G** (shareholder proxy solicitation notices): July 22 and July 2
- **Form 4** (insider transactions): July 15, July 1, June 16, June 15, and three on June 12
- **11-K** (employee benefit plan annual reports): two on June 25

This list is the 20 most recent filings DeepValues returned. I didn't open the 8-Ks, so what each one is about (beyond the likely earnings releases) isn't confirmed. Notably, the list has no Form 4s after July 15. That may just be how the data source covers insider filings, not proof that none were made. EDGAR would confirm it.

### fundamentals-ko

Coca-Cola's (KO) latest annual figures in DeepValues are for **fiscal year 2025**, the year ended December 31, 2025:

| Metric | FY2025 | FY2024 |
|---|---|---|
| Revenue | $47,941M | $47,061M |
| Net income | $13,107M | $10,631M |
| Free cash flow | $5,296M | $4,741M |

DeepValues doesn't state the units. I've read the figures as millions of USD because that matches the size of Coca-Cola's reported results.

Revenue grew about 1.9% from FY2024. Net income rose about 23% and free cash flow about 12%. Capital expenditure for FY2025 was $2,112M.

### guru-lookup

I found Li Lu in the DeepValues guru roster under the slug `li-lu` (Himalaya Capital, value style), then pulled his profile.

## Who Li Lu is, according to DeepValues
Li Lu founded **Himalaya Capital** in 1997 and runs it from Seattle. DeepValues highlights these points:
- **Very concentrated portfolio:** often fewer than 10 positions, held for years, with very little trading each year.
- **Best-known move:** he introduced **BYD to Charlie Munger in 2008**. It became one of Berkshire Hathaway's most profitable investments outside the US.
- **Background:** he was born in China and helped organize the Tiananmen-era student protests before moving to the US.
- He lectures at Columbia Business School now and then, and his lectures circulate informally as PDFs.
- The profile says the firm publishes no public investor letters and that Li gives no media interviews.

Two parts of that bio look off. It gives his age as 58, but he is usually reported as born in 1966, which would make him about 60 now. And "no media interviews" seems too strong, since he has given public talks and some interviews over the years.

## Top holdings (13F filing for the quarter ended Sept 30, 2026)
The 13F is the quarterly report US fund managers file listing their US stock holdings. It shows about **$3.78B across 8 positions**:

| # | Ticker | Company | Value | % of portfolio | Change vs. prior quarter |
|---|---|---|---|---|---|
| 1 | PDD | PDD Holdings | $916.7M | 24.2% | **Added** |
| 2 | GOOGL | Alphabet (Class A) | $875.1M | 23.1% | Unchanged |
| 3 | GOOG | Alphabet (Class C) | $835.3M | 22.1% | Unchanged |
| 4 | BRK.B | Berkshire Hathaway | $551.9M | 14.6% | Unchanged |
| 5 | EWBC | East West Bancorp | $344.1M | 9.1% | Unchanged |
| 6 | TME | Tencent Music | $117.6M | 3.1% | **Added** |
| 7 | CROX | Crocs | $104.1M | 2.8% | Unchanged |
| 8 | AAPL | Apple | $36.8M | 1.0% | Unchanged |

- **Alphabet is the biggest bet:** the two share classes together are about **45%** of the portfolio.
- **PDD is the largest single line** at about 24%, and he added to it this quarter. He also added to Tencent Music.
- The top four lines (PDD, both Alphabet classes and Berkshire) make up about 84% of the portfolio.
- A 13F only covers US-listed holdings. It leaves out Himalaya's non-US positions, such as its historical BYD stake on the Hong Kong exchange.

This is for information only, not investment advice.

### sentiment-tsla

DeepValues has **no sentiment reading for TSLA over the last 7 days**. The query (combined sources, 7-day window) came back empty:

- **Bullish / bearish / neutral:** null / null / null
- **Posts counted:** 0
- **Top source:** none
- **Sample quotes:** none
- **As-of timestamp:** null

So there's no source mix to report. The combined feed pulls from Reddit and StockTwits, and it found no posts in this window. A blank as-of timestamp usually means the dataset hasn't been filled for this ticker, not that value investors were neutral. A real neutral reading would come back as a percentage based on posts.

I can try the 30-day window or check Reddit and StockTwits separately. I can also file a free `request_data` asking DeepValues to add TSLA sentiment coverage.

### unknown-ticker

DeepValues has no intrinsic value data for ZZZQ. The API returned a 404 ("No intrinsic value data found for ticker ZZZQ"), so I can't give you a figure.

The most likely reasons are that ZZZQ isn't a real or active ticker, or that DeepValues doesn't cover it (it only covers companies that file with the US SEC).

If you meant a different company, tell me its name and I'll look up the correct ticker. If ZZZQ is a real company you need, I can also send DeepValues a free coverage request.
