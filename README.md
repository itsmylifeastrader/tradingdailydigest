# Trading Daily Digest

Automated daily pre-market analysis reports for MAG7 stocks + market internals.

Generated every weekday at **6:15 AM PST** by Claude Code.

## Reports Include
- **MAG7 Stocks**: NVDA, AAPL, MSFT, GOOGL, AMZN, META, TSLA
- **Market ETFs**: SPY, QQQ, IWM
- **Market Internals**: SPX, NDX, VIX, Oil (WTI), DXY
- **Indicators**: SMA 200, EMA 50/21, RSI, MACD, Bollinger Bands, Pivot Points
- **Volume Spike Analysis**: vs 20-day average, spike classification
- **Fibonacci Retracement**: 60-day swing levels
- **News**: Pre-market headlines per symbol
- **Master Dashboard**: MAG7 scorecard + VIX gauge + breadth summary

## File Structure
```
YYYY-MM-DD_HHMM_SYMBOL.html     — Individual stock report
YYYY-MM-DD_market-dashboard.html — Master dashboard
```

## Setup
- Remote agent: Anthropic Cloud (runs even when Mac is off) — web data via Yahoo Finance
- Local agent: Mac launchd at 6:15 AM — full TradingView chart analysis with screenshots
