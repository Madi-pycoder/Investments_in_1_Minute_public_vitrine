# Investments in 1 Minute

> **A containerized asynchronous FinTech & quantitative analytics architecture built to study fault-tolerant financial decision engines, audit-grade compliance ledgers, and behavioral liquidity simulation on resource-constrained infrastructure.**

[![Python](https://shields.io)](https://python.org)
[![PostgreSQL](https://shields.io)](https://postgresql.org)
[![Redis](https://shields.io)](https://redis.io)
[![Docker](https://shields.io)](https://docker.com)

**Investments in 1 Minute** is an independent systems engineering and applied quantitative research project developed by **Madi Kalamzhan**. 

What began as an educational Telegram interface evolved over 99+ documented engineering iterations into a multi-engine financial analytics platform. Rather than optimizing for commercial user acquisition, the project serves as an R&D testbed exploring how institutional-grade portfolio analytics, deterministic compliance accounting, and Monte Carlo risk modeling can operate reliably on a single-node **1 vCPU / 2 GB RAM VPS**.

---

## Core Engineering Pillars

### 1. Quantitative Risk & Goal Simulation Engine
The analytical core moves beyond static portfolio ratios toward probabilistic outcome modeling:
* **Correlated Monte Carlo Simulation:** 5,000-path geometric Brownian motion simulations using **Cholesky decomposition** to model cross-asset correlations, discrete cash-flow timing, and goal-attainment probabilities.
* **Tail-Risk & Diversification Diagnostics:** Annualized volatility, maximum drawdown, beta, Sharpe ratio, Herfindahl–Hirschman Index (HHI) concentration scoring, Value at Risk (VaR), Expected Shortfall (CVaR), and historical stress scenarios.
* **Market Regime Detection:** A benchmark-driven regime classifier (`bull`, `bear`, `crisis`, `sideways`, `unknown`) that dynamically adjusts portfolio allocation logic with deterministic fallbacks when market history is sparse.

### 2. Audit-Grade Compliance & Purification Ledger
To address data ambiguity in automated ethical screening, the platform implements a deterministic compliance pipeline aligned with **AAOIFI Standard No. 21**:
* **Fail-Safe Data Gate (*"No Data, No Judgment"*):** Prevents false-positive compliance classifications when fundamental disclosures, debt ratios, or FX rates are missing or stale.
* **Exact Fixed-Point Accounting:** Uses `NUMERIC(24,6)` semantics and an **append-only dividend purification ledger** (preventing destructive `UPDATE`/`DELETE` mutations) alongside cross-currency normalization for international issuers.
* **Benchmark Validation:** Validated across N=503 S&P 500 constituents (including look-through holdings screening on major index ETFs) against institutional reference benchmarks.

### 3. Buffer 1M — Irregular-Income Liquidity Simulator
Developed within the ecosystem and submitted to the **NFTE World Series of Innovation (Fall 2026)**, **Buffer 1M** is a 60-second interactive stress-testing simulator designed for freelancers, gig workers, and students with volatile cash flows:
* **Problem Grounding:** Informed by primary survey research (N=47), which revealed that **70.2%** of respondents experience income volatility and **53.2%** hold less than one month of emergency runway.
* **Simulation Mechanics:** Models sequential "dry months" (zero- or low-income shocks) against fixed living expenses, outputting an actionable **Survival Score (0–100)** and concrete buffer targets.
* **Empirical Usability Validation (N=14):** Controlled pre/post simulator testing increased average user Survival Scores from **63.5 to 78.8/100** and produced a **71.4% behavioral shift** toward safer cash-buffer allocation targets.

---

## System Architecture

The production environment is structured as a containerized distributed monolith separating conversational state, persistent relational storage, and asynchronous market-data ingestion:

```mermaid
flowchart TD
    U[User / Interface Layer] --> P[Presentation & Workflow Layer<br/>Aiogram 3 / AsyncIO]
    P --> FSM[(Redis 7<br/>FSM State & Hot Cache)]
    P --> D[Orchestration & Decision Layer]

    D --> G[Goal & Monte Carlo Engine]
    D --> R[Risk & Regime Engine]
    D --> C[AAOIFI Compliance & Ledger]
    D --> B[Buffer 1M Simulator]

    G & R & C --> MD[Normalized Market Data Boundary]
    MD --> DB[(PostgreSQL 17<br/>Append-Only Ledger & Market Store)]
    MD --> EXT[External Providers + Fallbacks]

    W[Background Market Worker] --> MD
    W --> DB
```

For a deeper technical breakdown of database schemas, caching tiers, and failure-recovery paths, see [`architecture.md`](./architecture.md).

---

## Performance & Engineering Benchmarks

Iterative profiling across database queries, async I/O batching, and vectorized NumPy execution yielded substantial throughput improvements on constrained hardware (**1 vCPU / 2 GB RAM**):

| Workload / Metric | Initial Baseline | Optimized Architecture | Engineering Mechanism |
| :--- | :--- | :--- | :--- |
| **S&P 500 (N=501) Cold Screening** | `671.0 s` | **`11.2 s`** (`59.9×` speedup) | Async I/O batching, connection pooling & SQL query consolidation |
| **S&P 500 (N=501) Warm Screening** | `671.0 s` | **`2.61 s`** (`257×` speedup) | Two-tier Redis + PostgreSQL market-data caching |
| **Sustained API / Bot Throughput** | Sequential blocking | **`180+ RPS`** | Decoupled background worker & non-blocking AsyncIO loop |
| **Portfolio Diagnosis & Auto-Invest** | `~120 s` | **`~7–8 s`** | Vectorized Cholesky Monte Carlo & shared decision-layer caching |

---

## Technology Stack

| Layer | Technologies | Architectural Role |
| :--- | :--- | :--- |
| **Core Runtime** | Python 3.12, `asyncio` | Non-blocking execution and concurrent I/O |
| **Interface & Workflows** | Aiogram 3 | Structured conversational state machines |
| **Database & Migrations** | PostgreSQL 17, SQLAlchemy, Alembic | Relational persistence, `NUMERIC(24,6)` ledger, schema versioning |
| **Caching & State** | Redis 7 | Persistent FSM state and sub-second market-data cache |
| **Quantitative Compute** | NumPy, Pandas | Vectorized Monte Carlo paths, covariance matrices, risk metrics |
| **Data Contracts** | Pydantic v2 | Strict boundary validation and domain exception hierarchy |
| **Infrastructure & QA** | Docker, Docker Compose, `pytest` | Containerized deployment and automated regression testing |

---

## Repository Structure & Public/Private Boundary

To protect proprietary scoring weights, deployment secrets, and ongoing academic evaluation, the production codebase is maintained in a private repository while this public showcase documents the system design and empirical engineering results:

```text
Investments_in_1_Minute_public_vitrine/
├── README.md           # System overview, quantitative modules, Buffer 1M & benchmarks
├── architecture.md     # Detailed data pipeline, database design, caching & failure modes
├── SECURITY.md         # Threat model, data boundary rules & responsible disclosure
└── LICENSE             # Repository license
```

---

## Core Engineering Principles

1. **Validate at System Boundaries:** External financial APIs are treated as unreliable dependencies; malformed series, missing fundamentals, and currency mismatches are normalized or quarantined before entering risk or compliance engines.
2. **Immutable Financial State:** Compliance purification records follow append-only ledger semantics to preserve full auditability.
3. **Separate Compute from Presentation:** Business logic, quantitative engines, and localization layers are strictly decoupled so cached analytical results remain language- and interface-agnostic.
4. **Degrade Gracefully:** Missing market history or provider outages trigger explicit fallback regimes rather than silent numerical defaults.

---

## Author & Links

* **Author:** Madi Kalamzhan — Student Researcher & FinTech Systems Engineer (Nazarbayev Intellectual School, Almaty)
* **LinkedIn:** [https://linkedin.com](https://linkedin.com)
* **Disclaimer:** *This repository documents an independent software engineering and quantitative modeling project. Nothing herein constitutes financial, investment, or religious-legal advice.*
