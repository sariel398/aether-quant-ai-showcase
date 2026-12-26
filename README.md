<p align="center">
  <img src="assets/branding/aether-github-banner.svg" alt="Aether Quant AI Banner" width="100%" />
</p>

<p align="center">
  <a href="README.fr.md">Version française</a> ·
  <a href="https://sariel398.github.io/ronan-tayou-portfolio/">Ronan Tayou Interactive Portfolio</a> ·
  <a href="https://sariel398.github.io/aether-quant-ai-showcase/">Live Showcase (GitHub Pages)</a> ·
  <a href="https://github.com/sariel398/aether-quant-ai-showcase/releases/tag/v1.5.3-showcase">Official Videos (Release v1.5.3)</a> ·
  <a href="docs/architecture.md">Architecture</a>
</p>

# Aether Quant AI — Engineering Showcase (`V1.5.3`)

**Aether Quant AI** is a local-first quantitative finance, multi-currency portfolio accounting, and financial AI engineering platform built by **Ronan Tayou** (AI & Data Science student at ECE Paris, seeking an internship from **April 5, 2027**).

> **Scope & Transparency:** This public repository is the curated engineering showcase for Aether Quant AI. The private development repository (`sariel398/chatbot-ia-local`) remains private to protect personal SQLite/DuckDB datasets, local voice profiles, and credentials. All screenshots and videos below were captured from an isolated demonstration environment (`AETHER_TEST_ISOLATED=1`) with synthetic portfolios (`Global Equity`, `Technology & AI`, `European Markets`, `Multi-Asset Portfolio`, `Quantitative Strategy`, `Defensive Portfolio`) and anonymized metadata verified by OCR.

---

## Featured Product Preview & Official Video (`V1.5.3`)

<p align="center">
  <a href="https://github.com/sariel398/aether-quant-ai-showcase/releases/download/v1.5.3-showcase/AETHER_QUANT_AI_V1.5.3_OFFICIAL_SHOWCASE.mp4">
    <img src="assets/screenshots/desktop/01_global_markets_1920x1080.webp" alt="Aether Quant AI V1.5.3 — Global Markets Workspace" width="920" />
  </a>
</p>

- **Official Showcase Video (1080p H.264, 123s):** [Watch / Download `AETHER_QUANT_AI_V1.5.3_OFFICIAL_SHOWCASE.mp4`](https://github.com/sariel398/aether-quant-ai-showcase/releases/download/v1.5.3-showcase/AETHER_QUANT_AI_V1.5.3_OFFICIAL_SHOWCASE.mp4)
- **Recruiter Teaser (1080p, 25s):** [`AETHER_QUANT_AI_V1.5.3_TEASER.mp4`](https://github.com/sariel398/aether-quant-ai-showcase/releases/download/v1.5.3-showcase/AETHER_QUANT_AI_V1.5.3_TEASER.mp4) · **Full Demo (236s):** [`AETHER_QUANT_AI_V1.5.3_FULL_DEMO.mp4`](https://github.com/sariel398/aether-quant-ai-showcase/releases/download/v1.5.3-showcase/AETHER_QUANT_AI_V1.5.3_FULL_DEMO.mp4) · **Engineering Deep Dive (150s):** [`AETHER_QUANT_AI_V1.5.3_ENGINEERING_DEEP_DIVE.mp4`](https://github.com/sariel398/aether-quant-ai-showcase/releases/download/v1.5.3-showcase/AETHER_QUANT_AI_V1.5.3_ENGINEERING_DEEP_DIVE.mp4) · **Mobile Demo (36s):** [`AETHER_QUANT_AI_V1.5.3_MOBILE_DEMO.mp4`](https://github.com/sariel398/aether-quant-ai-showcase/releases/download/v1.5.3-showcase/AETHER_QUANT_AI_V1.5.3_MOBILE_DEMO.mp4)
- **Interactive Web Gallery:** [sariel398.github.io/aether-quant-ai-showcase](https://sariel398.github.io/aether-quant-ai-showcase/)

---

## Six Autonomous Workspaces

| Global Markets (Reference) | Portfolio Intelligence | Quantitative Research |
| :---: | :---: | :---: |
| ![Global Markets](assets/screenshots/desktop/01_global_markets_1920x1080.webp) | ![Portfolio Intelligence](assets/screenshots/desktop/06_portfolio_intelligence_1920x1080.webp) | ![Quantitative Research](assets/screenshots/desktop/07_quantitative_research_1920x1080.webp) |

| Risk Management | Sentinel Monitoring | Esoptron Research |
| :---: | :---: | :---: |
| ![Risk Management](assets/screenshots/desktop/08_risk_management_1920x1080.webp) | ![Sentinel Monitoring](assets/screenshots/desktop/09_sentinel_monitoring_1920x1080.webp) | ![Esoptron Research](assets/screenshots/desktop/10_esoptron_research_1920x1080.webp) |

| Markets Terminal | Instrument Intelligence (`AAPL`) | Mobile Responsive (`390×844`) |
| :---: | :---: | :---: |
| ![Markets Terminal](assets/screenshots/desktop/11_markets_terminal_1920x1080.webp) | ![Apple Instrument](assets/screenshots/desktop/12_instrument_apple_AAPL_1920x1080.webp) | ![Mobile Dashboard](assets/screenshots/mobile/44_mobile_dashboard_390x844.webp) |

---

## Architecture & Engineering Highlights

1. **Technical Architecture:** Python 3.12 + FastAPI backend (`133` OpenAPI paths, `155` HTTP operations) behind a strict Next.js 16 / TypeScript proxy (`apps/frontend/app/api/v1/[...path]/route.ts`) enforcing host & origin allowlists, runtime contract normalization (`normalizeApi.ts`), and `WidgetErrorBoundary` isolation.
2. **Financial Data Pipeline & Free Institutional APIs:** DuckDB analytical store (`725,605` `market_daily_bars` + `3,895` `market_crypto_daily_bars` across `1,811` cataloged instruments) integrated with **Eurostat**, **ECB SDMX** (explicit non-intraday reference FX & policy rates), **FRED / ALFRED** (point-in-time vintage support), **World Bank**, **SEC EDGAR**, **OpenFIGI**, and zero-budget guarded **Brave Search**.
3. **Multicurrency `Decimal` Accounting:** Exact integer-cent FIFO ledger in SQLite with `GBX/GBp -> GBP (× 0.01)` scaling, JPY/KRW handling, NAV/TWR/XIRR/CAGR/drawdown metrics, and missing-data preservation (never coercing missing values to zero).
4. **Local Apple Silicon AI (Esoptron):** Tool-grounded assistant running via MLX & Ollama with deterministic quantitative tools, provenance citations, human-in-the-loop basket order proposals, and `21` local voice profiles.
5. **Apple Native Ecosystem:** Swift 6 / SwiftUI multi-target package (`AetherCore`, `AetherDesignSystem`, `AetherMacApp`, `AetherMobile`) validated with `AetherCoreTests` (`6/6` passing).
6. **Security & Privacy:** Private development repository (`chatbot-ia-local`), `Secret & Forbidden File Guard`, metadata-stripped WebP/MP4 exports, and `0`-violation OCR privacy audit.

---

## Verified Engineering Metrics (`2026-12-26`)

| Layer / Check | Verified Result | Notes |
| --- | --- | --- |
| **Codebase Size** | `124,059` LOC across `559` files | `211` Python modules, `59` TSX, `53` TS, `11` Swift |
| **Backend (`pytest`)** | `1,035` passed (`-m "not hardware"`) | `ruff` (0 errors), `mypy` (`215` files, 0 errors), `pip check` OK |
| **Frontend (`Next.js 16`)** | `44` unit tests passed | `tsc --noEmit` (0 errors), `eslint` (0 errors), `next build` OK |
| **Apple Native (`Swift 6`)** | `6` tests passed (`AetherCoreTests`) | Local `swift test` + GitHub `macos-15` CI verified |
| **30-Min Isolated Endurance** | `1,800.95s` · `1,655` cycles · `14,734` req | `0` failures · `9/9` JS chunks HTTP 200 · API RSS `357 → 411 MB` |
| **GitHub Actions CI (`51957865194`)** | `4/4` jobs `success` | Backend · Frontend · Swift · Secret Guard |

---

## Documentation, Limitations & Contact

- [System Architecture](docs/architecture.md) · [Quantitative Methodology](docs/quantitative-methodology.md) · [AI Architecture](docs/ai-architecture.md) · [Data Engineering](docs/data-engineering.md) · [Security Overview](docs/security-overview.md) · [Known Limitations](docs/limitations.md) · [Changelog](CHANGELOG.md)
- **Current Limitations:** Local-first single-node architecture; live intraday quotes depend on market-hours provider sessions; free institutional macro feeds are low-frequency/reference-only (`is_realtime: false`); native macOS/iOS/iPadOS UI targets remain secondary to the web console.
- **Author:** Ronan Tayou — AI & Data Science Student at ECE Paris (Seeking an internship from April 5, 2027) · [GitHub](https://github.com/sariel398) · [LinkedIn](https://www.linkedin.com/in/ronan-tayou-3a7915335/)
