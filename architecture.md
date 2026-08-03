# System Architecture

The platform follows a layered asynchronous architecture.

```text
                        Telegram

                           │

                    Telegram Bot

                           │

         ┌─────────────────┼─────────────────┐
         │                 │                 │
         │                 │                 │
   Localization      Middleware        Notifications
         │                 │                 │
         └─────────────────┼─────────────────┘
                           │

                    Business Layer

 ┌─────────────┬──────────────┬──────────────┬──────────────┐
 │             │              │              │              │
Analytics   Portfolio      Goals       Gamification   Referrals
 │             │              │              │              │
 ├─────────────┼──────────────┼──────────────┤
 │             │              │
Risk      Shariah      Robo Advisor
 │             │              │
 └─────────────┴──────────────┘
               │
        Market Data Service
               │
      ┌────────┴────────┐
      │                 │
 PostgreSQL         Redis Cache
      │                 │
      └────────┬────────┘
               │
      Background Workers
               │
     Market Sync • Scheduler
               │
      Health Monitoring
```

---

## Architecture Principles

The system was designed around several engineering principles:

- Fully asynchronous execution
- Modular business logic
- Runtime localization
- Production-first infrastructure
- Background workers
- Caching-first strategy
- Health monitoring
- Docker deployment
- Fault isolation

---

## Main Components

### Telegram Layer

Handles user interaction, routing, keyboards and conversation flow.

---

### Business Layer

Contains the platform logic:

- investment analytics

- portfolio management

- financial goals

- robo advisor

- Shariah screening

- risk management

- referrals

- gamification

---

### Market Services

Responsible for:

- market synchronization

- historical prices

- cached financial data

- external API integration

---

### Infrastructure

The production environment consists of

- Docker

- PostgreSQL

- Redis

- Scheduler

- Market Worker

- Heartbeat Monitoring

- Health Checks

---

## Design Philosophy

Business logic is completely separated from infrastructure.

Background workers continuously synchronize market data while user requests are served from PostgreSQL and Redis.

This allows the Telegram bot to remain lightweight, scalable and responsive even under production workloads.
