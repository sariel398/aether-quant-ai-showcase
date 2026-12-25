<p align="center">
  <img src="assets/branding/aether-github-banner.svg" alt="Bannière Aether Quant AI" width="100%" />
</p>

<p align="center">
  <a href="README.md">English version</a> ·
  <a href="https://sariel398.github.io/aether-quant-ai-showcase/">Vitrine GitHub Pages</a> ·
  <a href="https://github.com/sariel398/aether-quant-ai-showcase/releases/tag/v1.4.0-showcase">Vidéo de démonstration</a> ·
  <a href="docs/architecture.md">Architecture</a>
</p>

# Aether Quant AI — Vitrine d'ingénierie

**Aether Quant AI** est une plateforme personnelle *local-first* de finance quantitative, de comptabilité de portefeuille multidevise et d'intelligence artificielle financière développée par **Ronan Tayou** (étudiant en IA & Data Science à l'ECE Paris, en recherche de stage à partir du **5 avril 2027**).

> **Périmètre & Transparence :** Ce dépôt public constitue la vitrine d'ingénierie d'Aether Quant AI. Le dépôt de développement (`sariel398/chatbot-ia-local`) reste privé afin de protéger les bases personnelles SQLite/DuckDB, les profils vocaux locaux et les configurations privées. Toutes les captures et vidéos ont été réalisées sur un environnement de démonstration isolé avec des comptes non personnels.

---

## Vidéo de démonstration

- **Démonstration officielle (MP4, 7,9 Mo) :** [Télécharger / Voir `aether-quant-ai-demo.mp4`](https://github.com/sariel398/aether-quant-ai-showcase/releases/download/v1.4.0-showcase/aether-quant-ai-demo.mp4)
- **Parcours web isolé (WEBM, 3,4 Mo) :** [Télécharger / Voir `aether-quant-ai-walkthrough.webm`](https://github.com/sariel398/aether-quant-ai-showcase/releases/download/v1.4.0-showcase/aether-quant-ai-walkthrough.webm)

---

## Fonctionnalités principales

1. **Moteur de vérité financière (`Decimal` + FX unifié) :** Valorisation exacte en `Decimal`, `TWR`, `XIRR`, `CAGR`, drawdown, Sharpe, mise à l'échelle `GBX/GBp -> GBP (× 0,01)` et conversion de change historique BCE/FX via DuckDB.
2. **Intelligence de marché mondiale (`1 811` instruments) :** Global Market Pulse (horaires réels d'ouverture/fermeture des bourses), heatmap interactive, screener 3 vues (`Tableau | Galerie | Heatmap`) et composant `<InstrumentIdentity />`.
3. **Portfolio Intelligence & Scenario Studio :** Attribution P&L déterministe par position/secteur/pays/devise et stress tests hypothétiques en lecture seule.
4. **Esoptron Copilot IA local :** Assistant financier connecté à des outils déterministes via Apple Silicon MLX et Ollama, avec confirmation explicite avant tout ordre virtuel.
5. **Sentinel & Calendrier financier :** Alertes configurables avec provenance et calendrier des événements vérifiés.
6. **Écosystème multiplateforme :** Web Next.js 16 / TypeScript (`9` langues dont arabe RTL) et package natif Swift 6 / SwiftUI (`AetherCore`, `AetherDesignSystem`, `AetherMacApp`, `AetherMobile`).

---

## Métriques d'ingénierie vérifiées (Baseline privée `41f6c0f`)

- **Backend Python 3.12 :** `1 017` tests réussis (`3` tests matériels désélectionnés), `ruff check .` (0 erreur), `mypy src` (`208` fichiers, 0 erreur), `pip check` (clean).
- **Frontend Next.js 16 / TypeScript :** `40` tests unitaires réussis, `tsc` & `eslint` (0 erreur), `129` chemins OpenAPI synchronisés.
- **Apple Native (Swift 6) :** `6` tests `AetherCoreTests` réussis en local sur macOS ARM64.
- **Playwright E2E :** `2` scénarios complets réussis sur ports isolés `8011`/`3010`.
- **GitHub Actions CI (`51343121972`) :** Backend ✅, Frontend ✅, Secret Guard ✅ (`Apple Native Package (Swift)` annulé dans la file macOS GitHub).

---

## Contact

- **Auteur :** Ronan Tayou — Étudiant IA & Data Science à l'ECE Paris (Stage recherché à partir du 5 avril 2027)
- **GitHub :** [@sariel398](https://github.com/sariel398)
- **LinkedIn :** [Ronan Tayou](https://www.linkedin.com/in/ronan-tayou-3a7915335/)
