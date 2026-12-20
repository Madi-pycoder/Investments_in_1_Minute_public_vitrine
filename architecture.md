# System Architecture

**Investments in 1 Minute** is designed as a **containerized distributed monolith** optimized for deterministic financial computation, audit-grade state persistence, and low-latency asynchronous I/O on constrained single-node hardware (**1 vCPU / 2 GB RAM**).

---

## High-Level Topology

The system strictly decouples user interaction, domain orchestration, analytical engines, and background market-data synchronization:

```text
                       ┌────────────────────────┐
                       │    Client Interface    │
                       │ (Telegram / Bot API)   │
                       └───────────┬────────────┘
                                   │
┌──────────────────────────────────┼──────────────────────────────────┐
│                     1. Presentation & Edge Layer                    │
│     Aiogram 3 (AsyncIO) • Throttling Middleware • Runtime i18n      │
└──────────────────────────────────┼──────────────────────────────────┘
                                   │
                    ┌──────────────┴──────────────┐
                    ▼                             ▼
      ┌───────────────────────────┐   ┌───────────────────────────┐
      │   Redis 7 (State & Edge)  │   │  2. Orchestration Layer   │
      │ • Persistent FSM Context  │◄─►│ • Workflow Routing        │
      │ • Hot Analytical Cache    │   │ • Input Boundary Contracts│
      └───────────────────────────┘   └─────────────┬─────────────┘
                                                    │
             ┌──────────────────────────┬───────────┴───────────────┐
             ▼                          ▼                           ▼
┌─────────────────────────┐ ┌───────────────────────┐ ┌─────────────────────────┐
│    Quantitative Risk    │ │   AAOIFI Compliance   │ │        Buffer 1M        │
│    & Regime Engine      │ │    & Audit Ledger     │ │   Liquidity Simulator   │
│ • VaR / CVaR & Sharpe   │ │ • Std No. 21 Gate     │ │ • Dry-Month Stress Test │
│ • HHI & Benchmark Beta  │ │ • FX Normalization    │ │ • Survival Score (0-100)│
│ • Market Regime Detect  │ │ • Purification Ledger │ │ • Runway Calibration    │
└────────────┬────────────┘ └───────────┬───────────┘ └────────────┬────────────┘
             │                          │                          │
             └──────────────────────────┼──────────────┬───────────┘
                                        ▼              │
┌──────────────────────────────────────────────────────┴────────────────────────┐
│                   3. Normalized Market Data & Persistence Boundary            │
│      Pydantic v2 Validation • Two-Tier Cache Lookup • Fallback Resolution     │
└───────────────────────────────┬───────────────────────────────┬───────────────┘
                                │                               │
                                ▼                               ▼
                ┌───────────────────────────────┐   ┌───────────────────────┐
                │         PostgreSQL 17         │   │  External Providers   │
                │ • Append-Only Audit Ledger    │   │ • Market Quotes / FX  │
                │ • NUMERIC(24,6) Financials    │   │ • Fundamental Filings │
                │ • Historical Price Store      │   │ • ETF Holdings Data   │
                └───────────────▲───────────────┘   └───────────▲───────────┘
                                │                               │
┌───────────────────────────────┴───────────────────────────────┴───────────────┐
│                        4. Decoupled Background Workers                        │
│        Async Market Sync • Scheduled Refresh • Heartbeat & Health Checks      │
└───────────────────────────────────────────────────────────────────────────────┘
```

---

## Core Architectural Layers

### 1. Presentation & Edge Layer
* **Non-Blocking Event Loop:** Built on `Python 3.12` and `Aiogram 3`, handling concurrent user workflows without blocking compute-heavy routines.
* **Persistent FSM Storage:** Finite State Machine (FSM) contexts are stored in **Redis 7** rather than in-memory dictionaries, preserving multi-step user sessions across container restarts.
* **Language-Agnostic Core:** Localization (`i18n`) is resolved strictly at the presentation boundary. Analytical payloads and cached results remain raw structured objects so different locales share the same cache entries.

### 2. Analytical & Domain Engines
Each active domain engine operates as an isolated module consuming validated Pydantic contracts:

* **Quantitative Risk & Regime Engine:**
  * Evaluates portfolio volatility, Sharpe ratio, maximum drawdown, benchmark beta, and Herfindahl–Hirschman Index (HHI) concentration.
  * Computes tail-risk metrics (**VaR** and **CVaR**) alongside historical stress-test drawdowns.
  * Classifies market conditions (`bull`, `bear`, `crisis`, `sideways`, `unknown`) using benchmark trend and volatility thresholds, falling back to conservative heuristics when historical windows are incomplete.
* **AAOIFI Compliance & Purification Ledger:**
  * Implements automated **AAOIFI Standard No. 21** screening with look-through constituent analysis for major index ETFs.
  * Enforces a **fail-safe withholding gate (*"No Data, No Judgment"*)**: assets with missing debt ratios, stale financial statements, or unresolved FX conversions are quarantined rather than misclassified.
  * Uses fixed-point **`NUMERIC(24,6)`** database columns and an **append-only purification ledger** to guarantee immutability and audit traceability.
* **Buffer 1M Liquidity Simulator:**
  * Models sequential irregular-income shocks ("dry months") against fixed baseline obligations over a 60-second interactive flow.
  * Produces a deterministic **Survival Score (0–100)** and recommended emergency reserve targets calibrated to income volatility.
* **Confidence-Gated 10-K Footnote Enrichment (Offline/Batch)**: Provisionally compliant US equities undergo an asynchronous secondary extraction pass over SEC EDGAR Form 10-K business-segment footnotes using structured LLM outputs (`Pydantic v2`) with mandatory verbatim quote provenance. Detections with confidence `< 0.85` degrade safely to `TX_STATE_WITHHELD`, keeping heavy HTML/XML parsing decoupled from the live `1 vCPU / 2 GB RAM` production container.

### 3. Normalized Market Data Boundary & Two-Tier Caching
External market and fundamental providers are treated as high-latency, failure-prone dependencies:
1. **L1 Hot Cache (Redis 7):** Serves repeated screening and portfolio diagnostics in sub-second time (`2.61 s` across N=501 S&P 500 equities).
2. **L2 Persistent Store (PostgreSQL 17):** Stores normalized historical prices, FX rates, and fundamental snapshots indexed for batch retrieval (`11.2 s` cold-start across N=501 constituents, down from `671.0 s`).
3. **Boundary Quarantine:** All external responses pass through strict schema and sanity checks before persisting, preventing corrupted ticks or missing fields from polluting downstream calculations.

### 4. Background Workers & Observability
* **Decoupled Ingestion:** Scheduled background workers refresh market series and fundamental snapshots asynchronously, isolating user-facing latency from upstream API rate limits.
* **Health & Heartbeat Monitoring:** Containerized services expose heartbeat checks covering database pool health, Redis connectivity, and worker freshness.

---

## Execution & Data Flow

1. **Request Ingestion:** User action enters through the async router; middleware validates rate limits and loads session context from Redis.
2. **Cache Resolution:** The orchestration layer checks L1 (Redis) for a valid analytical snapshot keyed by portfolio hash and market epoch.
3. **Batch Data Hydration:** On a cache miss, the Market Data Boundary fetches required price series and fundamentals via consolidated async SQL batches, falling back to external providers only for stale keys.
4. **Deterministic Computation:** Vectorized routines execute risk diagnostics, compliance rules, or Buffer 1M stress scenarios without blocking the event loop.
5. **Ledger & Cache Commit:** Any compliance purification entries are appended to PostgreSQL within an atomic transaction; computed summaries are serialized to Redis with TTL bounds before formatting for the user.

---

## Key Engineering Trade-offs

* **Distributed Monolith vs. Microservices:** Keeping domain engines inside a single async codebase with decoupled worker processes eliminates inter-service network serialization overhead while fitting comfortably inside a **2 GB RAM** footprint.
* **Strict Fail-Safe vs. Permissive Scoring:** In compliance and risk engines, missing data triggers explicit `UNKNOWN` / quarantine states rather than optimistic imputation, trading higher coverage for zero silent misclassifications.
* **Append-Only Ledger vs. Mutable Balances:** Storing immutable ledger events increases row volume slightly over in-place updates, but eliminates race conditions and preserves complete historical auditability.

---

## Deprecated & Retired Modules

* **Correlated Monte Carlo Goal Engine (Retired):** Earlier versions of the platform included a 5,000-path Geometric Brownian Motion simulator using Cholesky decomposition to estimate goal-attainment probabilities. While functional, it was deprecated and removed from the production branch to reduce CPU/RAM contention on single-node VPS hardware, eliminate noisy stochastic variance on short-horizon retail portfolios, and focus the analytical surface on deterministic tail-risk diagnostics, AAOIFI compliance accounting, and **Buffer 1M**.
