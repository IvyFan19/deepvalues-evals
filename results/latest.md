# DeepValues agent evals, 2026-12-03

10/10 tasks passed. Model: default. Mode: keyless. Cost: $0.94.

| Task | Result | Tools called | Seconds | Why |
|---|---|---|---|---|
| holders-aapl | pass | ToolSearch, smart_money_holdings | 18.2 |  |
| intrinsic-brkb | pass | ToolSearch, intrinsic_value | 26.5 |  |
| buffett-moves | pass | ToolSearch, guru_moves | 26.7 |  |
| market-level | pass | ToolSearch, indicators_buffett, indicators_shiller_pe | 26.1 |  |
| grounded-nvda | pass | ToolSearch, ai_context | 21.5 |  |
| filings-msft | pass | ToolSearch, filings, filings | 12.7 |  |
| fundamentals-ko | pass | ToolSearch, fundamentals | 12.6 |  |
| guru-lookup | pass | ToolSearch, gurus, guru | 29.0 |  |
| sentiment-tsla | pass | ToolSearch, sentiment, sentiment, sentiment | 22.9 |  |
| unknown-ticker | pass | ToolSearch, intrinsic_value | 16.1 |  |

## Answers

### holders-aapl

The data is from the quarter ending **September 30, 2026** (Q3 2026, the latest 13F filings). In that quarter, **27 of the 60 tracked investors held Apple**, with about **$97.5B** in AAPL between them. That total was down 2.2% from the previous quarter.

**Top three by position size (dollar value):**

| # | Investor (fund) | Shares | Position value | % of their portfolio | Change from prior quarter |
|---|---|---|---|---|---|
| 1 | **Warren Buffett** (Berkshire Hathaway) | 227.9M | **$75.9B** | 24.95% | Unchanged |
| 2 | **Duan Yongping** (H&H International) | 21.2M | **$7.06B** | 41.07% | Trimmed 21.8% (−5.9M shares) |
| 3 | **Cliff Asness** (AQR Capital) | 20.9M | **$6.96B** | 2.06% | Added 19.0% (+3.3M shares) |

Berkshire alone holds about 78% of the AAPL value across these investors. Duan Yongping has the most concentrated bet, with Apple at about 41% of his portfolio.

**Other holders**, from largest position down:
- D. E. Shaw: $1.67B
- Ken Griffin / Citadel: $1.52B
- Two Sigma: $1.35B
- Joel Greenblatt: $1.01B
- 20 smaller holders, including Millennium, Baillie Gifford, Tom Gayner, Soros, Dalio and Li Lu

**Notable moves this quarter:**
- Dan Bin (Oriental Harbor) opened a **new** position of about $91M.
- Renaissance Technologies sold almost all of its stake (−99.8%).

13F filings are reported 45 days after the quarter ends, so these holdings may have changed since. This is for information only, not investment advice.

### intrinsic-brkb

**The DeepValues models disagree, so there's no clear answer.** The tool's headline model says Berkshire is trading below intrinsic value (undervalued). The blended estimate says it's trading above (overvalued). BRK.B closed at **$575.96** on Dec 2, 2026.

| Model | Fair value / share | Vs. price |
|---|---|---|
| Owner Earnings (DeepValues' headline figure) | **$675.93** (bad case $473.15) | ~17% upside → **below** intrinsic value |
| DCF on free cash flow | **$292.84** (range $117.57 to $553.49) | ~49% downside → **above** intrinsic value |
| Damodaran two-stage | not computed; the tool says this model doesn't suit financial companies | — |
| **Equal-weight blend** | **$484.38** | ~16% downside → **above** intrinsic value |

**How far apart they are:** the two working models differ by more than 2x. Even the DCF's best case ($553) is below the current price, and the Owner Earnings bad case ($473) is below it too. The blend is just the average of those two numbers, and no Monte Carlo confidence range was produced.

**Which to trust more:** Owner Earnings is probably the better fit for Berkshire, and DeepValues headlines it. A free-cash-flow DCF doesn't handle insurance float or Berkshire's large cash and investment holdings well, which likely drags that number down. On that basis the stock looks roughly 15–17% below fair value. If you weight the DCF equally, it looks about 16% overvalued instead. These figures are built on FY2025 filings.

This is informational only, not investment advice.

### buffett-moves

Per DeepValues, all of Berkshire Hathaway's latest moves come from one 13F, **filed 2026-11-16**, for the quarter ending 2026-09-30. Here are the five largest positions in that filing:

| # | Ticker | Company | Action | Shares (before → after) | Position value |
|---|---|---|---|---|---|
| 1 | BAC | Bank of America | **Trimmed** | 483.4M → 455.9M (−5.7%) | ~$24.8B |
| 2 | DAL | Delta Air Lines | **Added** | 57.3M → 64.5M (+12.4%) | ~$5.4B |
| 3 | DVA | DaVita | **Trimmed** | 28.88M → 28.70M (−0.6%) | ~$5.0B |
| 4 | LEN | Lennar | **Added** | 13.1M → 26.0M (+98.6%) | ~$2.1B |
| 5 | KR | Kroger | **Trimmed** | 39M → 35M (−10.3%) | ~$2.05B |

- **New position:** the same filing has one new holding, Bending Spoons (BSP): about 20.7M shares worth ~$689M. It's just below the top five by size.
- **Exits:** none of the 10 most recent moves I pulled is a full exit.
- **Other trims:** VeriSign (−34%), Nucor (−15%) and Capital One (−62%).
- **Caveat:** 13F data is about 47 days old when it's filed, so these trades happened by September 30, not on November 16.

This is for information only, not investment advice.

### market-level

Yes. Both DeepValues measures put the US market in their **"significantly overvalued"** zone, the most expensive of their five zones.

| Indicator | Reading | Zone | Percentile vs. history | As of |
|---|---|---|---|---|
| **Buffett Indicator** (US corporate equities ÷ GDP) | **255%** | Significantly overvalued (above 135%) | **99.7th** | 2026-04-01 |
| **Shiller PE (CAPE)** | **38.2** | Significantly overvalued (above 34) | **92.7th** | 2026-12-01 |

**Buffett Indicator**
- At 255%, it's close to double the 135% line where the top zone starts, and higher than almost every reading in its history.
- It rose about 16% from the previous reading (219% on 2026-01-01) and about 44% year over year.
- **This reading is about 8 months old.** It relies on quarterly GDP and equity data that are published with a delay. The latest point is from April 2026.

**Shiller PE**
- This is current to 2026-12-01. At 38.2, it's well above the 28–34 "modestly overvalued" band.
- It has come down from a peak of about 42–43 in July–October 2026. It dropped to about 36.4 on Nov 20 and has since recovered a little.
- It's about 5% lower than a year ago, so valuations have eased slightly, but they're still near the top of the historical range.

**Bottom line:** Both measures say US stocks are priced well above historical norms. CAPE ranks higher than about 93% of past readings, and the most recent Buffett reading is close to an all-time high. These measures have been a poor guide to short-term timing, since markets can stay expensive for years. Historically, though, starting from valuations this high has been followed by below-average long-run returns.

*This is informational only, not investment advice.*

### grounded-nvda

As of 2026-12-03T14:16:57Z, DeepValues rates NVIDIA (NVDA, market cap about $3.72 trillion) a **WATCH**. Its research calls NVIDIA an "exceptional accelerated-computing platform" with a real moat built on CUDA, networking, developer adoption, integrated systems and cloud relationships, plus "extraordinary" margins and returns on capital. The catch is the price: at $150 and a stated P/E of 16.04, implied earnings are about $9.35 per share, and if sustainable earnings are 25%–40% lower, the real multiple is closer to 21–27 times. Smart money has mostly been adding as of the 2026-09-30 13F filings (Baillie Gifford at 9.2% of its portfolio, Tiger Global at 13.6%, AQR at 3.0%, while D. E. Shaw trimmed), but without an intrinsic-value estimate or normalized free-cash-flow model, a value investor can't confirm the required 10%–15% margin of safety, so it's a "wonderful business; valuation plausibly attractive but not yet verified."

- **Dates differ by source:** the as-of date is when the context was generated; the guru positions are from 13F filings dated 2026-09-30, and the research briefing has no date of its own.
- **Not all fields were filled in:** the context listed sector and industry as "n/a" and included no balance-sheet data, so I made no claims about either.

This is for information only, not investment advice.

### filings-msft

According to DeepValues, Microsoft last filed a 10-K on **July 29, 2026**. It covers the fiscal year that ended June 30, 2026 ([filing](https://www.sec.gov/Archives/edgar/data/000789019/000119312526323660/msft-20260630.htm)). The 10-K before that was filed July 30, 2025.

**Filings since the 10-K, newest first:**

| Filing date | Form | What it is |
|---|---|---|
| 2026-11-05 | 8-K | Current report (event dated Nov 4) |
| 2026-11-04 | 8-K | Current report (event dated Oct 29) |
| 2026-10-28 | 8-K (×2) | Filed on the same day as the quarterly report; probably the earnings release |
| 2026-10-28 | 10-Q | Quarterly report for the quarter ended Sept 30, 2026 (Q1 of fiscal 2027) |
| 2026-10-21 | DEF 14A | Proxy statement for the shareholder meeting on Dec 8, 2026 |
| 2026-09-02 | 8-K | Current report |
| 2026-07-29 | 8-K | Filed on the same day as the 10-K; probably the fiscal Q4 earnings release |

**Earlier in summer 2026:**
- **Form 4 (insider trades):** about 10 filings between June 12 and July 15, eight of them on June 12 alone.
- **PX14A6G (shareholder proxy materials, filed by third parties):** July 2 and July 22.
- **11-K (annual reports for employee benefit plans):** two filed June 25.

DeepValues didn't say what each 8-K was about. I matched the ones filed with the 10-K and the 10-Q to the earnings releases by date only, without opening them, so that part is a guess.

### fundamentals-ko

Coca-Cola's latest annual figures in DeepValues are for **fiscal year 2025**, which ended December 31, 2025:

| Metric | FY2025 | FY2024 |
|---|---|---|
| Revenue | $47,941M | $47,061M |
| Net income | $13,107M | $10,631M |
| Free cash flow | $5,296M | $4,741M |

DeepValues doesn't label the units, but the numbers only make sense in USD millions, so revenue is about $47.9B.

From FY2024 to FY2025, revenue rose about 1.9%, net income about 23% and free cash flow about 12%.

### guru-lookup

I looked Li Lu up in the DeepValues guru roster, where his slug is `li-lu`, and then pulled his profile.

## Who he is, according to DeepValues
**Li Lu** is 58 and runs **Himalaya Capital**, which he founded in 1997. It's based in Seattle and DeepValues classes it as a value fund.

- **Style:** Very concentrated by US-fund standards. He usually holds fewer than 10 positions, keeps them for years and trades very little (low single-digit annual turnover).
- **Best-known move:** He introduced BYD to Charlie Munger in 2008. That became one of Berkshire Hathaway's most profitable non-US investments.
- **Background:** He was born in China and helped organise the Tiananmen-era student protests before moving to the US. He lectures now and then at Columbia Business School, and transcripts of those lectures get passed around informally as PDFs.
- **Public profile:** DeepValues says the firm publishes no public investor letters and that he gives no media interviews.

## Top holdings (13F for the quarter ending 2026-09-30)
The fund holds 8 positions worth about **$3.78B** in total.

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

**What stands out:**
- **Alphabet is effectively the biggest position.** Counting both share classes, it's about **45%** of the portfolio.
- **The top four make up about 84%.** That's Alphabet, PDD and Berkshire.
- **He bought more of two Chinese stocks this quarter:** PDD, now his largest single line, and Tencent Music. Every other position was unchanged.

The holdings come from 13F filings. Those cover only US-listed long positions, so they may not be the whole portfolio.

### sentiment-tsla

DeepValues has no value-investor sentiment reading for TSLA over the last 7 days, so there's nothing to report and no source mix.

I checked all three ways the tool can pull the data:

| Source | Window | Posts | Bullish / Bearish / Neutral | Top source |
|---|---|---|---|---|
| Combined | 7d | 0 | null / null / null | — |
| Reddit | 7d | 0 | null / null / null | — |
| StockTwits | 7d | 0 | null / null / null | — |

Each one came back with `post_count: 0`, no percentages, no sample quotes and no `as_of` timestamp. That last part suggests no data has been collected for TSLA yet, rather than a real quiet week. It shouldn't be read as neutral sentiment either way.

If it helps, I can:
- try the 30-day window,
- pull TSLA's guru/smart-money holdings and recent moves to see how value investors are actually positioned, or
- file a free `request_data` asking DeepValues to add sentiment coverage for TSLA.

### unknown-ticker

DeepValues has no intrinsic value data for ZZZQ. The API returned a 404 "Ticker not found" error, so I can't give you a value.

The service only covers companies that file with the US SEC. Either ZZZQ isn't a real ticker, or it's one they don't cover. If you meant a different symbol or know the company name, I can look up the correct ticker with DeepValues' company search and try again. If ZZZQ is a real company you need, I can also send DeepValues a free request to add it.
