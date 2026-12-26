<p align="center">
  <img src="assets/branding/aether-github-banner.svg" alt="Bannière Aether Quant AI" width="100%" />
</p>

<p align="center">
  <a href="README.md">English Version</a> ·
  <a href="https://sariel398.github.io/aether-quant-ai-showcase/">Vitrine interactive (GitHub Pages)</a> ·
  <a href="https://github.com/sariel398/aether-quant-ai-showcase/releases/tag/v1.5.3-showcase">Vidéos officielles (Release v1.5.3)</a> ·
  <a href="docs/architecture.md">Architecture</a>
</p>

# Aether Quant AI — Vitrine d'ingénierie (`V1.5.3`)

**Aether Quant AI** est une plateforme locale d'intelligence financière, de comptabilité multidevise de portefeuille et d'IA quantitative conçue par **Ronan Tayou** (étudiant en IA & Data Science à l'ECE Paris, en recherche de stage à partir du **5 avril 2027**).

> **Périmètre & Transparence :** Ce dépôt public constitue la vitrine technique d'Aether Quant AI. Le dépôt principal (`sariel398/chatbot-ia-local`) demeure privé afin de protéger les bases personnelles SQLite/DuckDB, les profils vocaux locaux et les secrets. L'ensemble des captures et vidéos ci-dessous provient d'un environnement de démonstration isolé (`AETHER_TEST_ISOLATED=1`) avec portefeuilles synthétiques et contrôle OCR de confidentialité.

---

## Aperçu principal & Vidéo officielle (`V1.5.3`)

<p align="center">
  <a href="https://github.com/sariel398/aether-quant-ai-showcase/releases/download/v1.5.3-showcase/AETHER_QUANT_AI_V1.5.3_OFFICIAL_SHOWCASE.mp4">
    <img src="assets/screenshots/desktop/01_global_markets_1920x1080.webp" alt="Aether Quant AI V1.5.3 — Workspace Global Markets" width="920" />
  </a>
</p>

- **Vidéo officielle (1080p H.264, 123s) :** [Regarder / Télécharger `AETHER_QUANT_AI_V1.5.3_OFFICIAL_SHOWCASE.mp4`](https://github.com/sariel398/aether-quant-ai-showcase/releases/download/v1.5.3-showcase/AETHER_QUANT_AI_V1.5.3_OFFICIAL_SHOWCASE.mp4)
- **Teaser recruteur (25s) :** [`AETHER_QUANT_AI_V1.5.3_TEASER.mp4`](https://github.com/sariel398/aether-quant-ai-showcase/releases/download/v1.5.3-showcase/AETHER_QUANT_AI_V1.5.3_TEASER.mp4) · **Démo complète (236s) :** [`AETHER_QUANT_AI_V1.5.3_FULL_DEMO.mp4`](https://github.com/sariel398/aether-quant-ai-showcase/releases/download/v1.5.3-showcase/AETHER_QUANT_AI_V1.5.3_FULL_DEMO.mp4) · **Engineering Deep Dive (150s) :** [`AETHER_QUANT_AI_V1.5.3_ENGINEERING_DEEP_DIVE.mp4`](https://github.com/sariel398/aether-quant-ai-showcase/releases/download/v1.5.3-showcase/AETHER_QUANT_AI_V1.5.3_ENGINEERING_DEEP_DIVE.mp4) · **Démo mobile (36s) :** [`AETHER_QUANT_AI_V1.5.3_MOBILE_DEMO.mp4`](https://github.com/sariel398/aether-quant-ai-showcase/releases/download/v1.5.3-showcase/AETHER_QUANT_AI_V1.5.3_MOBILE_DEMO.mp4)
- **Galerie Web interactive :** [sariel398.github.io/aether-quant-ai-showcase](https://sariel398.github.io/aether-quant-ai-showcase/)

---

## Les six workspaces autonomes

| Global Markets (Référence) | Portfolio Intelligence | Quantitative Research |
| :---: | :---: | :---: |
| ![Global Markets](assets/screenshots/desktop/01_global_markets_1920x1080.webp) | ![Portfolio Intelligence](assets/screenshots/desktop/06_portfolio_intelligence_1920x1080.webp) | ![Quantitative Research](assets/screenshots/desktop/07_quantitative_research_1920x1080.webp) |

| Risk Management | Sentinel Monitoring | Esoptron Research |
| :---: | :---: | :---: |
| ![Risk Management](assets/screenshots/desktop/08_risk_management_1920x1080.webp) | ![Sentinel Monitoring](assets/screenshots/desktop/09_sentinel_monitoring_1920x1080.webp) | ![Esoptron Research](assets/screenshots/desktop/10_esoptron_research_1920x1080.webp) |

| Terminal Marchés | Fiche Instrument (`AAPL`) | Responsive Mobile (`390×844`) |
| :---: | :---: | :---: |
| ![Markets Terminal](assets/screenshots/desktop/11_markets_terminal_1920x1080.webp) | ![Apple Instrument](assets/screenshots/desktop/12_instrument_apple_AAPL_1920x1080.webp) | ![Mobile Dashboard](assets/screenshots/mobile/44_mobile_dashboard_390x844.webp) |

---

## Architecture & Points forts d'ingénierie

1. **Architecture technique :** Backend Python 3.12 + FastAPI (`133` routes OpenAPI, `155` opérations HTTP) protégé par un proxy Next.js 16 / TypeScript strict, normalisation runtime (`normalizeApi.ts`) et isolation par `WidgetErrorBoundary`.
2. **Pipeline financier & API gratuites :** Entrepôt DuckDB (`725 605` barres journalières + `3 895` barres crypto sur `1 811` instruments), enrichi par **Eurostat**, **BCE SDMX** (taux directeurs et de référence non intrajournaliers), **FRED / ALFRED** (millésimes anti-biais), **Banque mondiale**, **SEC EDGAR**, **OpenFIGI** et **Brave Search** avec garde budgétaire à `0 €`.
3. **Comptabilité multidevise `Decimal` :** Grand livre FIFO en centimes entiers dans SQLite, gestion `GBX/GBp`, `JPY`, `KRW`, calcul NAV/TWR/XIRR/CAGR/drawdown sans jamais remplacer une donnée manquante par zéro.
4. **IA locale Apple Silicon (Esoptron) :** Assistant outillé via MLX & Ollama avec traçabilité des sources, passage d'ordres simulés à confirmation humaine explicite et `21` profils vocaux.
5. **Écosystème Apple natif :** Package Swift 6 / SwiftUI (`AetherCore`, `AetherDesignSystem`, `AetherMacApp`, `AetherMobile`) validé par `AetherCoreTests` (`6/6`).

---

## Métriques vérifiées (`26/12/2026`)

| Couche / Contrôle | Résultat vérifié | Détails |
| --- | --- | --- |
| **Volume applicatif** | `124 059` lignes sur `559` fichiers | `211` modules Python, `59` TSX, `53` TS, `11` Swift |
| **Backend (`pytest`)** | `1 035` tests réussis (`-m "not hardware"`) | `ruff` (0 erreur), `mypy` (`215` fichiers, 0 erreur), `pip check` OK |
| **Frontend (`Next.js 16`)** | `44` tests unitaires réussis | `tsc --noEmit` (0 erreur), `eslint` (0 erreur), `next build` OK |
| **Apple Native (`Swift 6`)** | `6` tests réussis (`AetherCoreTests`) | Validé localement et sur runner CI `macos-15` |
| **Endurance 30 min isolée** | `1 800,95 s` · `1 655` cycles · `14 734` req | `0` échec · `9/9` chunks JS HTTP 200 · RSS API `357 → 411 Mo` |
| **GitHub Actions CI (`51957865194`)** | `4/4` jobs `success` | Backend · Frontend · Swift · Secret Guard |

---

## Documentation, Limites & Contact

- [Architecture](docs/architecture.md) · [Méthodologie quantitative](docs/quantitative-methodology.md) · [Architecture IA](docs/ai-architecture.md) · [Data Engineering](docs/data-engineering.md) · [Sécurité](docs/security-overview.md) · [Limites connues](docs/limitations.md) · [Changelog](CHANGELOG.md)
- **Auteur :** Ronan Tayou — Étudiant IA & Data Science à l'ECE Paris (Stage recherché à partir du 5 avril 2027) · [GitHub](https://github.com/sariel398) · [LinkedIn](https://www.linkedin.com/in/ronan-tayou-3a7915335/)
