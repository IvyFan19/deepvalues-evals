# DeepValues agent evals, 2026-12-02

10/10 tasks passed. Model: default. Mode: keyless. Cost: $0.83.

| Task | Result | Tools called | Seconds | Why |
|---|---|---|---|---|
| holders-aapl | pass | ToolSearch, smart_money_holdings | 10.3 |  |
| intrinsic-brkb | pass | ToolSearch, intrinsic_value | 12.7 |  |
| buffett-moves | pass | ToolSearch, guru_moves | 10.7 |  |
| market-level | pass | ToolSearch, indicators_buffett, indicators_shiller_pe | 15.3 |  |
| grounded-nvda | pass | ToolSearch, ai_context | 13.0 |  |
| filings-msft | pass | ToolSearch, filings, filings | 12.7 |  |
| fundamentals-ko | pass | ToolSearch, fundamentals | 7.4 |  |
| guru-lookup | pass | ToolSearch, gurus, guru | 15.7 |  |
| sentiment-tsla | pass | ToolSearch, sentiment | 8.2 |  |
| unknown-ticker | pass | ToolSearch, intrinsic_value | 7.0 |  |

## Answers

### holders-aapl

The DeepValues data is from the 13F quarter ending **September 30, 2026 (Q3 2026)**, the latest one available. **27 of the 60 tracked investors** held Apple in that quarter, with about **$97.5B** in AAPL combined. That combined value fell about 2.2% from the prior quarter.

**Top three by position size (USD value):**

| # | Investor (Fund) | Shares | Position value | % of their portfolio | Change from prior quarter |
|---|---|---|---|---|---|
| 1 | Warren Buffett (Berkshire Hathaway) | 227.9M | ~$75.9B | 24.95% | Unchanged |
| 2 | Duan Yongping (H&H International) | 21.2M | ~$7.06B | 41.07% | Trimmed by 21.8% |
| 3 | Cliff Asness (AQR Capital) | 20.9M | ~$6.96B | 2.06% | Added 19.0% |

- **Berkshire's stake is about 78% of all the AAPL value** held by the tracked investors.
- **Duan Yongping has AAPL as 41% of his portfolio**, the highest share of any holder, even after trimming.
- **Other holders:**
  - **Large positions:** D. E. Shaw (~$1.67B), Citadel (~$1.52B), Two Sigma (~$1.35B) and Gotham (~$1.01B).
  - **Notable changes:** Dan Bin (Oriental Harbor) opened a new position. Renaissance sold almost all of its stake (down 99.8%).

13F filings come out up to 45 days after the quarter ends, so these holdings may have changed since. This is for information only, not investment advice.

### intrinsic-brkb

The models disagree, so there's no single answer. Whether BRK.B looks cheap or expensive depends on which model you use. The price used is **$573.72** (Dec 1, 2026 close).

| Method | Fair value (base) | Range (conservative → optimistic) | vs. price |
|---|---|---|---|
| Owner Earnings (DeepValues' headline figure) | **$675.93** | $473.15 → $675.93 | **~18% above the price (undervalued)** |
| DCF on free cash flow | **$292.84** | $117.57 → $553.49 | **~49% below the price (overvalued)** |
| Damodaran two-stage | n/a | — | Not run because it doesn't fit financial companies |
| **Equal-weight blend** | **$484.38** | — | **~16% below the price (overvalued)** |

**They don't agree, and the gap is large.** The two working models are about $383 per share apart. Even the DCF's most optimistic case ($553) is below the current price. The Owner Earnings conservative case ($473) is also below the price, so it shows the stock as undervalued only at its base value.

**How I'd read it:**
- **Owner Earnings** is the figure DeepValues puts first, and it's Buffett's own way of valuing a business. On this model, BRK.B trades about 15% below its value of roughly $676. One oddity: its optimistic case equals its base case, so it gives no upside range.
- **The DCF probably undervalues Berkshire.** A free-cash-flow DCF doesn't capture insurance float or the large investment portfolio. That's also why the Damodaran model was skipped, and it pulls the blend down to $484.
- There's no Monte Carlo range here, because that comes from the Damodaran model, which didn't run.

**Bottom line:** On DeepValues' headline Owner Earnings model, BRK.B trades **below** intrinsic value (about $676 against $574). On the blended figure it trades **above** it (about $484). The methods split clearly, so treat any single fair value with caution.

*This is data and analysis, not investment advice.*

### buffett-moves

DeepValues shows these five moves in Berkshire Hathaway's latest 13F filing. The filing covers the quarter ended Sept 30, 2026 and was **filed on 2026-11-16**.

| # | Ticker | Company | Action | Shares (prev → now) | Position value | % of portfolio |
|---|---|---|---|---|---|---|
| 1 | BAC | Bank of America | **Trimmed** | 483.4M → 455.9M (−5.7%) | ~$24.8B | 8.2% |
| 2 | DAL | Delta Air Lines | **Added** | 57.3M → 64.5M (+12.4%) | ~$5.4B | 1.8% |
| 3 | DVA | DaVita | **Trimmed** | 28.88M → 28.70M (−0.6%) | ~$5.0B | 1.7% |
| 4 | LEN | Lennar | **Added** | 13.1M → 26.0M (about doubled) | ~$2.1B | 0.7% |
| 5 | KR | Kroger | **Trimmed** | 39.0M → 35.0M (−10.3%) | ~$2.05B | 0.7% |

- **No new positions or exits** were among these five, which are the largest moves by position size.
- DeepValues counts a move as "material" if the share count changed by 25% or more, or if the position is worth $100M or more. That's why small trims like DaVita's still appear.
- On DaVita, DeepValues says "They sold below our value." Its estimated value range is about $238–$397 per share, against a current price of about $160. For BAC it has no valuation yet. For DAL, LEN and KR its estimates disagree too much to give a verdict.
- 13F filings come out up to 45 days after the quarter ends (this one was 47 days after), so these trades were made by Sept 30 at the latest.

This is for information only and isn't investment advice.

### market-level

**Yes. Both DeepValues indicators put the US market in their "significantly overvalued" zone, the most expensive of the five zones.**

| Indicator | Reading | Zone | Percentile vs. history | Data as of |
|---|---|---|---|---|
| **Buffett Indicator** (US corporate equities ÷ GDP) | **255%** | Significantly overvalued (above 135%) | **99.7th** | 2026‑04‑01 |
| **Shiller PE (CAPE)** | **37.96** | Significantly overvalued (above 34) | **92.6th** | 2026‑11‑30 |

**Buffett Indicator**
- At 255%, it's almost twice the 135% line where the top zone starts, and about 2.2× the top of the "fair value" band (115%).
- It's the highest reading in the 5-year history the tool returned. It's above the late-2021 peak of about 219%, and up from about 197% in early 2025.
- It rose roughly 16% from the previous reading (219% in January 2026) and about 44% year over year. The tool labels that 16% as month-over-month, but the data is quarterly, so it's really a quarter-over-quarter change.

**Shiller PE**
- At about 38, it's well above the 34 line for the top zone.
- It has come down from a peak of about 42–42.7 in July–August 2026. Most of the drop happened in November, from about 40 to the 36–38 range.
- Even after that pullback, it's about where it was at the late-2021 peak (38.3).

**What to keep in mind:**
- **The Buffett reading is 8 months old.** Its latest data point is April 1, 2026, because GDP and Fed equity data come out with a lag. The CAPE has fallen about 5% since its summer highs, so the Buffett Indicator is probably somewhat lower today. It would still be far above 135%.
- **Some of the CAPE data looks noisy.** DeepValues computes the series itself, and a few readings at the start of a month dip sharply and then bounce back (for example, 40.27 on September 1 between readings of about 42). The overall level and trend are still clear.
- **These measure valuation, not timing.** High readings have historically meant lower long-run returns over the following decade. They don't predict what the market will do in the near term, and markets can stay expensive for years.

This is informational only, not investment advice.

### grounded-nvda

**NVIDIA (NVDA): a value investor's take** *(DeepValues ai_context, as of 2026-12-02T14:16 UTC)*

DeepValues calls NVIDIA "an exceptional accelerated-computing platform, not merely a semiconductor vendor." It says CUDA, networking, developer adoption, integrated systems and cloud relationships give it a real moat, and that its reported margins and returns on capital are "extraordinary." At the stated $150 price and 16.04 P/E, implied earnings are about $9.35 per share, which looks cheap only if those earnings are recurring, GAAP-based, backed by cash and reasonably normalized; if sustainable earnings are 25–40% lower, the effective multiple rises to about 21–27x. The context includes no intrinsic-value estimate, normalized free-cash-flow model or balance-sheet data, so the 10–15% discount to intrinsic value that DeepValues requires can't be shown, which is why its stance is **WATCH**. Big investors are still buying: Baillie Gifford raised its stake to 9.2% of its portfolio and Tiger Global's position is 13.6% as of 2026-09-30, while D. E. Shaw trimmed. DeepValues' verdict sums it up: "Wonderful business; valuation plausibly attractive but not yet verified."

*Data caveat:* The $150 price and 16.04 P/E don't obviously fit the $3.84T market cap in the same data, so check the current price and EPS before relying on that valuation. This is for information only, not investment advice.

### filings-msft

According to DeepValues, Microsoft's most recent 10-K was **filed on July 29, 2026**. It covers the fiscal year ended June 30, 2026 ([document](https://www.sec.gov/Archives/edgar/data/000789019/000119312526323660/msft-20260630.htm)). The one before that was filed on July 30, 2025.

**Microsoft's 20 most recent filings, newest first:**

| Filing date | Form | Notes |
|---|---|---|
| 2026-11-05 | 8-K | Event date Nov 4, 2026 |
| 2026-11-04 | 8-K | Event date Oct 29, 2026 |
| 2026-10-28 | 8-K (×2) | Same-day 8-Ks; one is likely the Q1 FY27 earnings release |
| 2026-10-28 | 10-Q | Quarter ended Sep 30, 2026 |
| 2026-10-21 | DEF 14A | Proxy for the annual meeting on Dec 8, 2026 |
| 2026-09-02 | 8-K | |
| 2026-07-29 | 10-K | FY2026 annual report |
| 2026-07-29 | 8-K | Filed the same day as the 10-K; likely the FY26 Q4 earnings release |
| 2026-07-22 | PX14A6G | Shareholder proxy solicitation |
| 2026-07-15 | Form 4 | Insider transaction |
| 2026-07-02 | PX14A6G | Shareholder proxy solicitation |
| 2026-07-01 | Form 4 | |
| 2026-06-25 | 11-K (×2) | Employee benefit plan annual reports |
| 2026-06-12 to 06-16 | Form 4 (×5) | Insider transactions |

**Summary:** Since the 10-K, Microsoft has filed one 10-Q, one proxy statement and five 8-Ks. The proxy is for the annual shareholder meeting on December 8, 2026, six days from now. The newest filing is an 8-K from November 5, 2026.

This list stops at the 20 most recent filings, so older filings aren't shown.

### fundamentals-ko

DeepValues' latest annual figures for Coca-Cola (KO) are for **fiscal year 2025**, which ended December 31, 2025:

| Metric | FY2025 | FY2024 |
|---|---|---|
| Revenue | **$47,941M** | $47,061M |
| Net income | **$13,107M** | $10,631M |
| Free cash flow | **$5,296M** | $4,741M |

- The response gives no units. I've assumed millions of USD because the revenue figure matches the size of KO's reported revenue.
- Net income ($13.1B) is much larger than free cash flow ($5.3B) in both years.

### guru-lookup

I found Li Lu in the DeepValues guru roster under the slug **`li-lu`**, then pulled his profile.

## Who Li Lu is, per DeepValues
- **Fund:** Himalaya Capital, which he founded in 1997 and runs from Seattle. DeepValues classifies his style as **value**.
- **Approach:** The portfolio is very concentrated for a US fund. It usually has fewer than 10 positions, holds them for years and trades very little each year.
- **Best-known move:** He introduced BYD to Charlie Munger in 2008. That became one of Berkshire Hathaway's most profitable non-US investments.
- **Background:** He was born in China and helped organize the Tiananmen-era student protests before moving to the US. He sometimes lectures at Columbia Business School, and those lectures circulate informally as PDFs.
- DeepValues says the firm publishes no public investor letters and that Li gives no media interviews. That's their wording; he has spoken in public at times, so treat it as a rough summary.

## Top holdings (13F filing for the quarter ended Sept 30, 2026)
The filing lists 8 positions totaling about **$3.78B**.

| # | Ticker | Company | Value | % of portfolio | Change in Q3 |
|---|---|---|---|---|---|
| 1 | PDD | PDD Holdings | $917M | 24.2% | **Added** |
| 2 | GOOGL | Alphabet (Class A) | $875M | 23.1% | Unchanged |
| 3 | GOOG | Alphabet (Class C) | $835M | 22.1% | Unchanged |
| 4 | BRK.B | Berkshire Hathaway | $552M | 14.6% | Unchanged |
| 5 | EWBC | East West Bancorp | $344M | 9.1% | Unchanged |
| 6 | TME | Tencent Music | $118M | 3.1% | **Added** |
| 7 | CROX | Crocs | $104M | 2.8% | Unchanged |
| 8 | AAPL | Apple | $37M | 1.0% | Unchanged |

**Key points:**
- **Alphabet is the largest position overall.** The two share classes together are about **45%** of the portfolio, worth roughly $1.71B.
- **PDD is the largest single line** at about 24%, and he added to it this quarter. He also added to Tencent Music.
- **The top four** (PDD, both Alphabet classes and Berkshire) make up about 84% of the portfolio.
- **Not in the filing:** A 13F only covers US-listed securities, so Himalaya's non-US holdings, such as any BYD shares listed in Hong Kong, don't appear here.

*This is for information only, not investment advice.*

### sentiment-tsla

DeepValues has no sentiment reading for TSLA over the last 7 days. The combined (Reddit + StockTwits) 7-day query came back empty:

- **Reading:** none. The bullish, bearish and neutral percentages are all null.
- **Source mix:** 0 posts, with no top subreddit or source listed and no sample quotes.
- **As-of date:** none.

That isn't a neutral reading. DeepValues simply has no value-investor posts about TSLA in that window. It may filter out general retail or meme chatter, or its feed for this ticker may not be filled in. Either way, I can't give a sentiment figure from this source for the period you asked about.

I can check the 30-day window or each source separately, or file a `request_data` asking DeepValues to cover TSLA sentiment (that's free).

### unknown-ticker

DeepValues has no intrinsic value data for ZZZQ. The API returned a 404 ("No intrinsic value data found for ticker ZZZQ"), so I don't have a value to give you and haven't estimated one.

DeepValues only covers companies that file with the US SEC, so either ZZZQ isn't a valid ticker or DeepValues doesn't cover it. If you meant a different symbol, give me the company name and I can look up the right ticker with DeepValues' company search. I can also send DeepValues a free request to add ZZZQ.
