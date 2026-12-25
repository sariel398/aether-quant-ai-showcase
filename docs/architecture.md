# Aether Quant AI — System Architecture

## 1. Global Platform Architecture

```mermaid
flowchart TB
  subgraph Client["Web & Native Clients"]
    WEB["Next.js 16 + TypeScript\n(9 Languages, RTL, Glass UI)"]
    APPLE["Swift 6 / SwiftUI\n(macOS, iOS, iPadOS — AetherCore)"]
  end

  subgraph Proxy["Security & Auth Boundary"]
    NEXT_PROXY["Next.js /api/v1/[...path] Proxy\n(Allowlisted Routes + Origin/Host Guard)"]
  end

  subgraph Backend["FastAPI Local Backend (Python 3.12)"]
    API["REST & SSE API (129 OpenAPI Paths)"]
    VAL["Financial Truth Engine\n(Decimal + UnifiedFXEngine)"]
    PULSE["Global Market Pulse & Heatmap"]
    SCEN["Attribution & Scenario Studio"]
    QUANT["Quant Lab, Risk Center & Backtester"]
    SENT["Aether Sentinel Engine"]
    ESOP["Esoptron AI Router & Tool Registry"]
  end

  subgraph Storage["Local Data & Inference"]
    DUCK[("DuckDB\nMarket Bars & ECB FX")]
    SQLITE[("SQLite\nPortfolios, Orders & Alerts")]
    MLX["Apple Silicon MLX / Ollama\nLocal LLM & Voice"]
  end

  WEB --> NEXT_PROXY --> API
  APPLE --> API
  API --> VAL & PULSE & SCEN & QUANT & SENT & ESOP["Esoptron"]
  VAL & PULSE & QUANT --> DUCK
  VAL & SCEN & SENT --> SQLITE
  ESOP --> MLX
```

## 2. Multi-Currency Decimal Valuation & FX Pipeline

```mermaid
flowchart LR
  RAW["Raw Market Quote\n(KRW, JPY, GBX, USD, EUR)"] --> UNIT{"Sub-unit?\n(GBX / GBp)"}
  UNIT -- Yes --> SCALE["Decimal × 0.01 -> GBP"]
  UNIT -- No --> NORM["Keep Native Currency"]
  SCALE & NORM --> FX["UnifiedFXEngine\n(DuckDB ECB + FX Bars)"]
  FX --> BASE["Canonical Base Value (EUR)\nDecimal Half-Up Cents"]
```

## 3. Esoptron Local AI Grounding Pipeline

```mermaid
flowchart LR
  USER["User Prompt (Text / Voice)"] --> ROUTER["Adaptive Intent Router\n(Fast / Structured / Semantic)"]
  ROUTER --> TOOLS["Deterministic Financial Tools\n(Quotes, Portfolio, Risk, Screener)"]
  TOOLS --> LLM["Local LLM (MLX / Ollama)"]
  LLM --> CONFIRM{"Order Action?"}
  CONFIRM -- Yes --> HUMAN["Interactive Basket Review\n(Explicit Human Confirmation)"]
  CONFIRM -- No --> RESP["Grounded Response + Provenance"]
```
