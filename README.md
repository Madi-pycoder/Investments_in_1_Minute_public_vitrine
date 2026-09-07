# Investments in 1 Minute

> A Telegram-based financial decision platform that evolved from a beginner investment bot into a goal-aware portfolio intelligence and automated investment planning system.

[![Python](https://img.shields.io/badge/Python-3.x-blue)](https://www.python.org/)
[![Telegram](https://img.shields.io/badge/Interface-Telegram-2CA5E0)](https://telegram.org/)

**Investments in 1 Minute** is an independent engineering project focused on financial analytics, quantitative portfolio modeling, goal-based planning, Shariah-compliant investing and decision automation.

The project started as a simple Telegram bot for beginners in the CIS.

It gradually became a multi-engine financial system.

The interesting part is not the number of features. It is the engineering process behind them: unreliable external data, slow portfolio calculations, inconsistent financial inputs, probabilistic goal modeling, state persistence, production deployment, validation, testing and failure recovery all forced the architecture to evolve.

---

## Why This Project Exists

Many beginner investors face the same problem:

they can find financial information, but turning that information into a coherent decision is much harder.

A portfolio may have:

* acceptable individual assets but poor diversification;
* reasonable returns but excessive concentration;
* a target that is mathematically unrealistic;
* investments that conflict with the user's constraints;
* enough capital but an unsuitable risk profile.

The project therefore moved beyond asset-level analysis.

The system increasingly asks:

> **What should this investor do next, given their portfolio, goals, risk and available information?**

---

## From Analytics to Decisions

The project evolved through several architectural stages:

```text
Telegram Bot
      │
      ▼
Portfolio Tracking
      │
      ▼
Market Analytics
      │
      ▼
Risk & Simulation
      │
      ▼
Goal-Based Investing
      │
      ▼
Portfolio Optimization
      │
      ▼
RoboAdvisor
      │
      ▼
Financial Brain
      │
      ▼
Production-Oriented Financial Platform
```

Each stage appeared because the previous abstraction stopped being sufficient.

Portfolio tracking created the need for analytics.

Analytics created the need for risk modeling.

Risk modeling exposed the difference between portfolio quality and goal feasibility.

Goal analysis created the need for optimization.

Optimization created the need for an orchestration layer.

Recommendations eventually had to become executable actions.

---

## What the System Does

### Portfolio Intelligence

The platform analyzes portfolio state including:

* portfolio value;
* positions;
* allocation;
* diversification;
* concentration;
* volatility;
* risk metrics;
* performance;
* compliance exposure.

The portfolio layer became the central state from which other decision systems operate.

### Risk & Quantitative Analysis

The project includes quantitative risk analysis such as:

* annualized volatility;
* maximum drawdown;
* beta;
* Sharpe ratio;
* concentration analysis;
* HHI-based diversification analysis;
* Monte Carlo simulation;
* Value at Risk;
* Expected Shortfall / CVaR;
* historical stress scenarios.

Monte Carlo simulations model correlated asset returns and are used by both portfolio analysis and goal planning.

### Goal-Based Investing

The Goal Engine changes the question from:

> “How is my portfolio performing?”

to:

> “How likely am I to reach the outcome I care about?”

Goals can be evaluated using:

* time horizon;
* portfolio risk;
* current capital;
* contribution schedule;
* expected outcomes;
* probability of success.

The system can also compare scenarios such as changing contributions, time horizon or portfolio risk.

### Automated Investment Planning

Auto-Invest converts portfolio and goal analysis into an actionable investment plan:

```text
User budget
    ↓
Financial goals
    ↓
Required contribution
    ↓
Risk & portfolio state
    ↓
Optimization
    ↓
Target allocation
    ↓
Monthly investment plan
```

The system was deliberately moved away from abstract percentages toward concrete investment actions.

### Shariah Screening

The platform includes Shariah-oriented screening for individual assets, ETFs and portfolios.

The system addresses both:

* business activity;
* financial screening.

ETF screening is more complicated because an ETF must be evaluated through its underlying holdings rather than treated as a single company.

The project successfully processed 501 VOO holdings in one documented development run, with 406 classified as compliant and 95 as non-compliant. This is a development result, not a universal or permanent classification claim.

### Market Regime

A benchmark-based market regime layer uses market history to classify conditions such as:

* bull;
* bear;
* crisis;
* sideways;
* unknown.

The signal can influence portfolio and Auto-Invest behavior while retaining a safe fallback when sufficient market data is unavailable.

### Financial Brain

The Financial Brain sits above individual analytical modules.

It combines information from:

* goals;
* risk;
* portfolio structure;
* market context;
* Auto-Invest;
* nudges;
* portfolio issues.

The goal is to turn separate analytical outputs into prioritized next actions.

---

## Architecture

At a high level, the system can be understood as several cooperating layers:

```mermaid
flowchart TD
    U[Telegram User]

    U --> P[Presentation / Telegram Interface]

    P --> A[Application & Workflow Layer]

    A --> D[Decision & Orchestration Layer]

    D --> G[Goal Engine]
    D --> R[Risk Engine]
    D --> O[Portfolio Optimization]
    D --> AI[Financial Brain]
    D --> M[Market Regime]

    A --> PRT[Portfolio Domain]
    A --> S[Shariah Screening]

    M --> MD[Market Data Layer]
    R --> MD
    G --> MD
    O --> MD
    S --> MD

    MD --> C[Cache / Persistent Market Data]
    C --> DB[(PostgreSQL)]

    MD --> EXT[External Market Data Providers]

    A --> FSM[Persistent User State]
    FSM --> REDIS[(Redis)]

    W[Background Market Worker] --> MD
    W --> DB
```

The diagram intentionally describes responsibilities rather than exposing proprietary implementation.

The production system uses PostgreSQL, Redis, a Telegram bot and an independent market-data worker as separate infrastructure services.

---

## Decision Pipeline

The core architectural direction can be summarized as:

```text
User State
    ↓
Portfolio State
    ↓
Market Data
    ↓
Risk Analysis
    ↓
Financial Goals
    ↓
Market Context
    ↓
Optimization
    ↓
Decision Layer
    ↓
Recommendation
    ↓
Investment Action
```

This is the main difference between the current system and its original form.

The platform no longer treats analytics as the final product output.

Analytics become inputs to a decision process.

---

## Engineering Challenges

### 1. External Market Data Reliability

**Problem**

External financial data was inconsistent.

Yahoo Finance responses could be incomplete, malformed, unavailable or limited. ETF holdings presented additional problems, including incomplete holdings responses and provider-specific failures.

**Engineering response**

The system evolved toward:

* validation;
* batching;
* caching;
* retries;
* fallback sources;
* ETF proxy data;
* degraded-but-usable behavior.

The principle became:

> External APIs are dependencies, not guarantees.

The market-data architecture was later separated into a background worker and persistent PostgreSQL storage so user requests could reuse synchronized data rather than repeatedly hitting external providers.

---

### 2. Financial Data Correctness

Financial calculations are unusually sensitive to malformed input.

The project encountered:

* inconsistent pandas structures;
* missing histories;
* scalar values where time series were expected;
* incomplete financial data;
* inconsistent currencies.

The response was to move validation closer to the data boundary and normalize inputs before they reached risk or screening logic.

A dedicated currency-normalization layer was introduced for international issuers so financial ratios could be calculated using normalized economic values rather than assuming all source data shared one currency.

---

### 3. Portfolio Performance

At one stage, portfolio analysis could take around two minutes.

The optimization work introduced:

* market-data caching;
* asynchronous execution;
* parallel computation;
* reduced duplicate calculations;
* optimized Monte Carlo processing;
* reuse of expensive decision-layer results.

Documented development measurements improved:

```text
Portfolio Overview
~120s → ~17s

Portfolio Diagnosis
~120s+ → ~20s
```

Later optimization reduced:

```text
Portfolio Diagnosis
~20s → ~8s

Auto-Invest
~25s → ~7–8s
```

These figures are development measurements from the engineering history, not independent production benchmarks.

---

### 4. Goal Simulation

The first goal implementation exposed a deeper problem: probability models can produce technically valid-looking but misleading results if contribution timing and edge cases are modeled incorrectly.

The system therefore had to address:

* discrete contribution timing;
* unrealistic 0% outcomes;
* incorrect probability deltas;
* scenario comparison;
* goal classification;
* different goal characteristics.

The result was a goal-aware probability architecture rather than one generalized calculation for every objective.

---

### 5. State Persistence

The original FSM stored user state in application memory.

That meant a restart could erase:

* active conversations;
* multi-step workflows;
* portfolio flows;
* analysis sessions.

The system moved FSM storage to Redis.

This decoupled conversational state from an individual application process and created a foundation for multiple bot instances sharing the same state layer.

---

### 6. Production Infrastructure

The system eventually outgrew a developer workstation.

Production infrastructure was containerized around:

* Telegram Bot;
* PostgreSQL;
* Redis;
* Market Worker.

Docker networking removed host-specific service assumptions, while Alembic provides version-controlled database migrations.

The production environment was later rebuilt on a dedicated VPS after an infrastructure-level networking problem was isolated to the original server's network rather than the application itself. The investigation covered Docker networking, routing, DNS, TCP, TLS, HTTP and network diagnostics before replacing the VPS.

---

### 7. Type Safety and Contracts

As the number of subsystems grew, loosely structured dictionaries became increasingly difficult to reason about.

A centralized Pydantic domain layer was introduced for:

* user profiles;
* portfolios;
* transactions;
* goals;
* market data;
* risk metrics;
* Shariah compliance;
* portfolio analysis;
* analytics;
* referrals;
* reviews.

A domain-specific exception hierarchy was also introduced.

The architectural goal was straightforward:

> Make invalid state harder to propagate between modules.

---

## Performance & Reliability

Performance work was not limited to faster algorithms.

Several major improvements came from **eliminating repeated work**:

```text
External API
     ↓
Persistent Market Data
     ↓
Shared Calculations
     ↓
Cached Decision Results
     ↓
User-facing Analysis
```

The architecture progressively separated:

* high-frequency market prices;
* historical data;
* low-frequency fundamentals;
* cached state;
* persistent market information.

The documented market update strategy eventually differentiated prices from fundamentals, with prices refreshed more frequently and company fundamentals updated less often.

---

## Testing & Continuous Integration

The project moved from manual validation toward automated quality assurance.

The documented testing infrastructure includes:

* unit tests;
* integration tests;
* database tests;
* risk-engine tests;
* market-data tests;
* Shariah tests;
* portfolio workflow tests.

The test environment uses isolated in-memory SQLite databases and reusable fixtures for market data, portfolios, users, Redis, Yahoo Finance and analytics events.

A CI pipeline was also introduced to validate:

* dependency installation;
* environment configuration;
* container startup;
* database initialization;
* imports;
* syntax;
* critical infrastructure components.

A documented coverage target is **60–70%+**. This is a target/engineering standard, not a claim that the repository currently achieves that percentage everywhere.

---

## Technology Stack

| Layer              | Technology                        | Role                                     |
| ------------------ | --------------------------------- | ---------------------------------------- |
| Application        | Python                            | Core platform                            |
| Telegram interface | Aiogram                           | Bot interaction and workflows            |
| Async runtime      | asyncio                           | Concurrent I/O and background processing |
| ORM                | SQLAlchemy                        | Database access                          |
| Database           | PostgreSQL                        | Persistent application and market data   |
| Cache / state      | Redis                             | Caching and FSM persistence              |
| Migrations         | Alembic                           | Version-controlled schema evolution      |
| Analytics          | NumPy / Pandas                    | Financial and statistical computation    |
| Market data        | Yahoo Finance / related fallbacks | External financial data                  |
| Validation         | Pydantic                          | Domain contracts and input validation    |
| Infrastructure     | Docker / Docker Compose           | Reproducible deployment                  |
| Testing            | pytest                            | Automated quality assurance              |

---

## Selected Engineering Milestones

| Stage                     | Problem                                         | Engineering outcome                                              |
| ------------------------- | ----------------------------------------------- | ---------------------------------------------------------------- |
| Initial Telegram bot      | High entry barrier for beginners                | Telegram-first product                                           |
| Architecture split        | Growing single-file codebase                    | Separated handlers, market, portfolio, trading and account flows |
| Database evolution        | Schema drift                                    | Migration-based database lifecycle                               |
| Market data               | Unreliable external responses                   | Validation, caching, batching and fallbacks                      |
| ETF screening             | Holdings limitations                            | Batch processing and fallback architecture                       |
| Risk engine               | Portfolio uncertainty                           | Quantitative risk and simulation                                 |
| Goal engine               | Metrics did not represent outcomes              | Probability-based goal planning                                  |
| RoboAdvisor               | Fragmented decision logic                       | Centralized orchestration                                        |
| Production state          | FSM lost on restart                             | Redis-backed state                                               |
| Production infrastructure | Local deployment dependency                     | Dockerized VPS architecture                                      |
| Type safety               | Unstructured module contracts                   | Pydantic domain models                                           |
| Quality assurance         | Manual validation                               | pytest + CI                                                      |
| Localization              | Translated state leaked across layers           | Runtime presentation-layer localization                          |
| Repository separation     | Production code conflicted with public showcase | Private production + public engineering repositories             |

---

## Public vs Private

The public repository is intentionally **not a mirror of the production source code**.

### Public Engineering Showcase

The public repository communicates:

* product purpose;
* architecture;
* engineering principles;
* selected technical decisions;
* development evolution;
* infrastructure concepts;
* engineering evidence.

### Private Production Repository

The private repository contains:

* production source code;
* internal business logic;
* proprietary investment algorithms;
* portfolio optimization implementation;
* Shariah implementation details;
* production infrastructure;
* deployment configuration;
* internal engineering documentation.

This separation was an explicit architectural decision rather than an accidental limitation.

> **Public engineering does not require publishing proprietary implementation.**

---

## Documentation

The public project is intended to expose the engineering model while keeping implementation details private.

Planned documentation structure:

```text
README.md
ARCHITECTURE.md
CHANGELOG.md
CONTRIBUTING.md
SECURITY.md

docs/
├── architecture/
├── engineering/
├── decisions/
└── development/
```

Private documentation can additionally contain:

```text
docs/
├── architecture/
├── development/
├── deployment/
├── operations/
├── security/
└── decisions/
```

Only files that actually exist should be linked from the final repository.

---

## Engineering Principles

### Validate at system boundaries

External data is treated as untrusted input.

### Reuse expensive work

Caching and shared computation are preferred over repeated calls and recalculation.

### Keep business logic independent from presentation

This became especially important for localization and cache safety.

### Make failure paths explicit

Missing data, unavailable providers and incomplete portfolios are expected states that require controlled behavior.

### Optimize for decisions, not metrics

Metrics are useful when they change what the user can do next.

### Treat infrastructure as part of the system

Database lifecycle, state persistence, workers, containers and deployment are architectural concerns.

---

## Current Position

The project began with a simple idea:

> help a beginner understand an investment.

It now explores a much broader engineering problem:

> **How can portfolio data, quantitative analysis, financial goals, constraints and market context be combined into an actionable investment decision flow?**

That evolution is the main engineering story of Investments in 1 Minute.

---

## Author

Built and maintained independently by **Madi** as a long-running engineering project at the intersection of:

* financial technology;
* quantitative analysis;
* backend engineering;
* investment decision systems;
* ethical investing.

The project is developed as both a product and an engineering case study.

---

## Disclaimer

Investments in 1 Minute is an engineering project for financial analysis and decision-support experimentation.

Its outputs should not be treated as guaranteed investment results or individualized financial advice.

Financial markets are uncertain, and model outputs depend on the quality, availability and assumptions of the underlying data and models.
