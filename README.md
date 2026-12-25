<p align="center">
  <img src="assets/branding/aether-github-banner.svg" alt="Aether Quant AI Banner" width="100%" />
</p>

<p align="center">
  <a href="README.fr.md">Version française</a> ·
  <a href="https://sariel398.github.io/aether-quant-ai-showcase/">Live Showcase (GitHub Pages)</a> ·
  <a href="https://github.com/sariel398/aether-quant-ai-showcase/releases/tag/v1.4.0-showcase">Demo Video (MP4 / WEBM)</a> ·
  <a href="docs/architecture.md">Architecture</a>
</p>

# Aether Quant AI — Engineering Showcase

**Aether Quant AI** is a personal local-first quantitative finance, multi-currency portfolio accounting, and financial AI engineering platform built by **Ronan Tayou** (AI & Data Science student at ECE Paris, seeking an internship from **April 5, 2027**).

> **Scope & Transparency:** This public repository is the curated engineering showcase for Aether Quant AI. The private development repository (`sariel398/chatbot-ia-local`) remains private to protect personal SQLite/DuckDB datasets, local voice profiles, and private credentials. All screenshots and walkthroughs below were captured from an isolated demonstration environment with synthetic/non-personal accounts. Aether Quant AI is a personal engineering & research platform, not a commercial brokerage or regulated financial service.

---

## Video Walkthrough

<p align="center">
  <a href="https://github.com/sariel398/aether-quant-ai-showcase/releases/tag/v1.4.0-showcase">
    <img src="assets/screenshots/03_dashboard_dark.png" alt="Watch Aether Quant AI Demo Video" width="880" />
  </a>
</p>

- **Official Platform Demo (MP4, 7.9 MB):** [Download / Watch `aether-quant-ai-demo.mp4`](https://github.com/sariel398/aether-quant-ai-showcase/releases/download/v1.4.0-showcase/aether-quant-ai-demo.mp4)
- **Isolated Web Walkthrough (WEBM, 3.4 MB):** [Download / Watch `aether-quant-ai-walkthrough.webm`](https://github.com/sariel398/aether-quant-ai-showcase/releases/download/v1.4.0-showcase/aether-quant-ai-walkthrough.webm)

---

## Verified Application Screenshots

| Deep Midnight Dashboard | Platinum Light Theme | Aurora Glass Theme |
| :---: | :---: | :---: |
| ![Dashboard Dark](assets/screenshots/03_dashboard_dark.png) | ![Dashboard Light](assets/screenshots/04_dashboard_light.png) | ![Aurora Glass](assets/screenshots/aurora_glass.png) |

| Markets Terminal & Heatmap | Esoptron Financial Copilot | Quantitative Risk Center |
| :---: | :---: | :---: |
| ![Markets Terminal](assets/screenshots/05_markets_terminal.png) | ![Esoptron](assets/screenshots/09_esoptron.png) | ![Risk Center](assets/screenshots/11_risk_center.png) |

| Quant Lab | Sentinel Monitoring | Mobile Responsive (390×844) |
| :---: | :---: | :---: |
| ![Quant Lab](assets/screenshots/10_quant_lab.png) | ![Sentinel](assets/screenshots/12_sentinel.png) | ![Mobile](assets/screenshots/mobile_390.png) |

---

## Core Capabilities

1. **Financial Truth Engine (`Decimal` + Unified FX):** Exact `Decimal` position & historical NAV accounting (`TWR`, `XIRR`, `CAGR`, drawdown, Sharpe), `GBX/GBp -> GBP (× 0.01)` sub-unit scaling, and point-in-time ECB/FX conversion backed by DuckDB (`market_fx_reference_rates` & `market_daily_bars`).
2. **Global Market Intelligence (`1,811` Instruments):** Global Market Pulse (real exchange open/close hours for NYSE/NASDAQ, EURONEXT, LSE, XETRA, TSE, KRX), interactive market heatmap, 3-view multi-asset screener (`Table | Gallery | Heatmap`), and universal `<InstrumentIdentity />` (commercial names, preserved leading zeros such as `005930.KS`, cached logos & alphabetic monogram fallback).
3. **Portfolio Intelligence & Scenario Studio:** Deterministic P&L attribution by position, sector, country, and currency, plus read-only hypothetical shock testing (equity, FX, sector, rate bps, cash flows).
4. **Esoptron Local AI Copilot:** Tool-grounded financial assistant running locally via Apple Silicon MLX & Ollama, supporting structured multi-order basket proposals with explicit human confirmation.
5. **Sentinel & Financial Calendar:** Deterministic threshold/concentration/volatility alerts with provenance and a verified event calendar.
6. **Multi-Platform Ecosystem:** Next.js 16 / TypeScript web console (`9` languages including Arabic RTL) + Swift 6 / SwiftUI native package (`AetherCore`, `AetherDesignSystem`, `AetherMacApp`, `AetherMobile`).

---

## Architecture & Documentation

- [System Architecture & Mermaid Diagrams](docs/architecture.md)
- [Quantitative Methodology](docs/quantitative-methodology.md)
- [AI Architecture (Esoptron & Local Inference)](docs/ai-architecture.md)
- [Data Engineering (DuckDB & SQLite)](docs/data-engineering.md)
- [Engineering Quality & Verification](docs/engineering-quality.md)
- [Security Overview](docs/security-overview.md)
- [Known Limitations](docs/limitations.md)
- [Changelog](CHANGELOG.md) · [Third-Party Notices](THIRD_PARTY_NOTICES.md)

---

## Verified Engineering Metrics (Private Dev Baseline: Commit `41f6c0f`)

| Check / Layer | Verified Result | Notes |
| :--- | :--- | :--- |
| **Backend (`pytest`)** | `1,017` passed, `3` hardware-only deselected | `ruff check .` (0 errors), `mypy src` (`208` files, 0 errors), `pip check` (clean) |
| **Frontend (`Next.js 16`)** | `40` unit tests passed, `tsc` & `eslint` (0 errors) | Production `next build --webpack` verified; `129` OpenAPI paths synced |
| **Apple Native (`Swift 6`)** | `6` tests passed (`AetherCoreTests`) | Local `swift test` verified on macOS ARM64 |
| **Playwright E2E** | `2` specs passed (`p0_auth_flow` + `visual_design_bible`) | Executed on isolated ports `8011`/`3010` with disposable SQLite |
| **GitHub Actions CI (`51343121972`)** | Backend ✅ · Frontend ✅ · Secret Guard ✅ | `Apple Native Package (Swift)` was cancelled on the GitHub macOS runner queue |

---

## Contact

- **Author:** Ronan Tayou — AI & Data Science Student at ECE Paris (Seeking an internship from April 5, 2027)
- **GitHub:** [@sariel398](https://github.com/sariel398)
- **LinkedIn:** [Ronan Tayou](https://www.linkedin.com/in/ronan-tayou-3a7915335/)
