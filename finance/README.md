# Finance — Trading and Investing Context

**Purpose:** Portable working context for AI assistance on Vivek's trading and investing (Claude project "Finance"). Kept separate from work/SRE context (repo root) and other projects (`business/`).
**Last updated:** 2026-12-08
**Repo is public:** no account ids, credentials or contract notes here. Trade P&L is included with Vivek's OK (25 Nov 2026).

## Files

- `trades.md` — live trade log summary and open positions/plans, by strategy.
- `sepa-learnings.md` — SEPA / VCP live tally and entry checks learned from live trades.
- `research.md` — indicator and strategy research findings (what was tested, what failed).
- `stock-models.md` — fundamental company models and valuation calls (ITC from 27 Nov 2026).
- Full journal (source of truth): Obsidian vault `sivavek/Trading Journal.md`; stock-check verdicts in `03 Resources/Trading Brain/Wiki/journal/stock-calls.md`.
- Holdings reviews (routine trim/exit/hold/add check of the Zerodha account): reports in Google Drive `Claude Reports/Finance/Holdings reviews/YYYY-MM-DD Holdings review`. Holdings, quantities and P&L stay out of this public repo. Method: Kite holdings for qty/avg/price; trend from NSE bhavcopy (50/200-day and its 1-month slope, RSI 14, distance from 52-week high, 6-month return vs Nifty); reuse the last stock-check fundamental score when no new quarter has been reported; give every holding an exit level and, where relevant, an add trigger.
- Research code and backtests: repo `sivavek/backtest-cci` (its `CLAUDE.md` is the full record).

## Strategies in use

| Strategy | Type | Status |
|---|---|---|
| MLV-10 family (Calm Leaders momentum) | Monthly NSE momentum in the low-vol half, 10 holdings | Paper trading in backtest-cci (MLV-10, 10J, 10G). No real money: MLV-10R was planned for real money but never bought, and was removed on 8 Dec 2026 |
| SEPA / VCP (Minervini) | Discretionary swing, cash only, ₹5 lakh | Mechanical backtest failed; trading manually from a playbook. Screens: Chartink Screen 1 trend template, Screener.in Screen 2 fundamentals, Chartink Screen 3 tightness |
| Inside CPR | Intraday, Camarilla H4/L4 breakout on 5-min, stop H3/L3, target H5/L5 | Risk ₹500/trade, max 2 trades a day; fixed rules for the next 30 trades |
| Hilega Milega (NK) blast | Bought stock options, target 2x premium | Backtest lost 11.1% of premium per trade after costs, 31.5% winners; live trades tracked to compare |
| Long-term | NIFTYBEES, GOLDBEES (hedge), SGB, GS2033 | Hold |

Planned: automated intraday bot on Dhan (₹1 lakh), plan to be reviewed before building.

## Automation

- Mac app (`backtest-cci/src/webapp.py`) runs the paper portfolios weekdays 7:30 pm IST and pushes `paper/` to GitHub; the GitHub copy is what cloud tasks read.
- Claude scheduled task "MLV-10 paper portfolio morning update" (8 Dec 2026): weekdays 7:45 am IST, push notification, reads `paper/*/STATUS.md` on `main` and flags stale data.
- 8 Dec 2026: the Mac's push had failed since 26 Nov (non-fast-forward after PRs merged on GitHub). Fixed the same day by merging origin/main into the Mac's main locally (PR #6 closed as superseded). Check `logs/webapp_job.log` for "push failed" if updates go stale.

## Working rules

- Rules generate trades; every claim needs backtest evidence. Free data only.
- Use the unbiased NSE bhavcopy data (backtest-cci `DATASET=pit`).
- Stock checks use the stock-check skill (scorecard v1 + 200-day trend rule).
- Journal every trade the same day with entry, stop, target, R:R, outcome and a short review.
