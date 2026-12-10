# STRATEGY.md — FinalBot (BTC Ledger)

## What the bot does

1. **Eligibility insurance (steps 0–1).** Buy 20% of ETH on the first
   step, sell it back on the second. A run with no filled trade of its own
   ranks below every entry that traded and takes no prize, however high its
   score; the house breakout strategy this bot is built on trades in only
   about a third of 72-hour windows, so without this leg the entry would be
   a coin flip on eligibility. Cost: two 0.3% fees on 20% of holdings
   (~0.12% of equity) plus one candle of market risk on that 20% —
   measured at ~0.24% of score on the median window.
2. **Breakout entry.** Buy 20% of an asset when its close breaks above the
   highest close of the previous 128 candles (32 hours) by at least
   1.25%. At most 60% of holdings is ever deployed (20% × 3 assets).
3. **Exits.** Sell the whole position when its close falls 2% below the
   peak close since entry (trailing stop), or below the lowest close of
   the previous 128 candles (breakdown). No re-entry for 48 steps
   (12 hours) after an exit.
4. **Otherwise hold.** It never chases single candles.

## Why this shape (measured, not assumed)

- The score is final BTC × (1 − worst drawdown), so every trade pays
  twice when it loses: once in final BTC, once in drawdown. The house
  momentum baseline trades ~440 times on the practice window, pays
  0.3% a trade, and keeps **0.621 BTC**. This bot trades 5 times on the
  same window and keeps **1.009 BTC**.
- 15-minute mean reversion is real (lag-1 autocorrelation ≈ −0.13 to
  −0.16) but far too small to beat 0.6% round-trip fees; dip-buying
  variants all score below 0.97 on the median 72-hour window.
- 72-hour alt/BTC moves have no persistence (corr of consecutive
  non-overlapping 72h basket returns ≈ −0.06 over 105 windows, Sep–Dec
  2026), so a blind buy-and-hold is a coin flip on the final window's
  direction: median score 0.972, worst window 0.884.
- The breakout rule only fires on a genuine 32-hour high, so in flat or
  falling windows the bot mostly sits in BTC and keeps ~0.998; when a
  real surge comes it rides part of it (practice window: entered ETH at
  step 231 and RAY at step 249, during the late surge that took the
  basket +9.5%).
- **Practice window (Dec 1–4, kit data): final 1.009155 BTC, score
  1.000824 BTC, worst drawdown 0.83%, 5 trades.**
- **105 out-of-sample 72h windows (Coinbase 15m, Sep 1–Dec 10): median
  score 0.9976, 10th percentile 0.988, worst 0.978, best 1.042.**
- **Tournament vs 9 archetypal entries** (kit momentum, buy-and-hold
  20%/33%/100%, slow trend, breakout without insurance, tight-stop
  starter, portfolio stop): top-3 (paid) in 77 of 105 windows, outright
  wins in 54 of 105. No parameter is a knife-edge: w 96–128, breakout
  1.0–1.5%, cooldown 48–96 all land within 76–79 top-3 finishes.

## Honest limits

- The final window (Dec 11–14) is unseen; a strong late surge like the
  practice window's would favour a buy-and-hold entry over this bot
  (1.033 on practice vs this bot's 1.001). This bot trades that upside
  for a much better worst case (0.978 vs 0.884) and a ~74% top-3 rate
  across history instead of ~50%.
- All arithmetic is exact BigInt on the price strings; no floats, no
  clock, no randomness, no network — two runs decide identically.
