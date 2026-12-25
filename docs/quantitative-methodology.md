# Quantitative Methodology

- **Exact Portfolio Accounting (`Decimal`):** All position valuations, sub-unit conversions (`GBX`/`GBp` -> `GBP × 0.01`), and point-in-time ECB/FX conversions use Python `Decimal` (`ROUND_HALF_UP` to integer cents) rather than binary floating point.
- **Time-Weighted & Money-Weighted Returns:** Historical series compute daily NAV from chronological trades, cash flows, and DuckDB `market_daily_bars.close_price`, producing `TWR`, `XIRR/MWR`, `CAGR`, maximum drawdown, annualized volatility, Sharpe, and Sortino ratios.
- **Risk Center & Scenario Studio:** Historical & parametric VaR/CVaR, covariance-based risk contributions, bounded seeded Monte Carlo GBM paths, and read-only hypothetical shocks (equity, FX, sector, rate bps, cash flows).
- **Anti-Look-Ahead Backtesting:** Event-driven backtester enforces `close[t] -> open[t+1]` execution with explicit fee and slippage modeling.
