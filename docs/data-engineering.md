# Data Engineering — DuckDB & SQLite

- **Analytical Store (DuckDB):** Stores `723,000+` daily OHLCV bars (`market_daily_bars`) and ECB FX reference rates (`market_fx_reference_rates`) across `1,811` global instruments.
- **Transactional Store (SQLite):** Stores isolated user accounts, sessions, portfolios, trades, virtual orders, cash flows, watchlists, and Sentinel alerts.
- **Data Quality & Provenance:** Every market observation preserves provider, observation date, currency/sub-unit, and freshness status (`delayed`, `historical`, `stale`, `unavailable`). Missing fundamentals remain `unavailable` (`—`) and are never zero-filled.
