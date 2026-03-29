# Portfolio Impact Aggregation — Methodology

## Step 1 — Match Holdings to Impact Matrix
For each portfolio allocation:
  IF equity: match on gics_sub_industry
  IF fixed_income: match on sub_type + region/sector
  IF commodity: match commodity-specific row
  IF no match: score=0, confidence=L, flag as unmapped

## Step 2 — Score to Return Conversion (midpoints)
+3 → +20%   +2 → +10%   +1 → +3%   0 → 0%
−1 → −3%    −2 → −10%   −3 → −20%
Confidence interval: min (−3 scale stop) to max (+3 scale stop)

## Step 3 — Position-Level P&L
position_pnl_usd_mn = aum_usd_mn × return_estimate
position_pnl_bps = return_estimate × weight_pct × 100

## Step 4 — Portfolio Aggregation
total_pnl_usd_mn = sum(position_pnl_usd_mn)
total_pnl_bps = total_pnl_usd_mn / total_aum_usd_mn × 10000

## Step 5 — Segments
By asset class, by direction (+/-), by confidence tier (H/M/L)
Top-5 concentrations: sort by abs(position_pnl_usd_mn) DESC
Scenario matrix: run S1–S4 in single pass

## Key Principle
All arithmetic is deterministic server-side math.
The agent writes narrative; the server computes the numbers.
Never ask the agent to compute bps or USD figures directly.