## Spartan Gold Pro

I'm building an automated gold (XAUUSD) trading bot in MetaTrader 5 and testing it step by step. The code is private for now.

### Progress so far

Every result below is a **backtest** (a simulation), starting from $3,000. None of it is real-money trading.

| Stage | Period tested | Result | Largest drop | Trades |
|---|---|---|---|---|
| First five-year test | Dec 2021 to Feb 2023* | **-96.9%** | 96.9% | 819 |
| Round 13 | Dec 2021 to Dec 2026 | **+591%** | 31.6% | 998 |
| Round 34, higher risk | Dec 2021 to Dec 2026 | **+9,974%** | 21.7% | 1,339 |
| Current bot, about 1% risk | Dec 2021 to Dec 2026 | **+901%** | 14.2% | 1,488 |
| Current bot, latest six months | Jul to Dec 24, 2026 | **+10.1%** | 10.0% | 206 |

*The account was nearly empty by February 2023, so it stopped trading.

**How to read these numbers**
- The +9,974% came from compounding at about 2% risk per trade, and about 91% of the dollars came in 2026. The same version **lost 47%** on older prices (June 2018 to December 2021).
- The current bot also lost 23% on those older prices. Its rules were chosen on 2021 to 2026, so those years make it look better than it may be.
- After extra trading costs, the latest six months come to +5.0%. That's too few trades to rule out luck.

### Working today
- The current bot is running on a demo account
- Automated backtests on real tick data, with order delays included
- A simulator that checks the bot against funded-account rules
- A news reader and trade-recording tools

**Next:** build a demo track record before any real money.

*Not financial advice. Backtests don't predict future results.*
