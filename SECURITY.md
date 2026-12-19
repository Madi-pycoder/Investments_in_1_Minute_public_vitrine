# Security Policy & Data Boundary

## Repository Scope

This repository (`Investments_in_1_Minute_public_vitrine`) is an **architectural and engineering showcase**. The production source code, deployment configurations, and runtime infrastructure are maintained in a separate private repository.

No API tokens, database credentials, infrastructure IP addresses, or user records are stored in or committed to this showcase.

---

## System Security Architecture

The underlying **Investments in 1 Minute** platform enforces defense-in-depth principles across data ingestion, persistence, and execution boundaries:

1. **Financial Ledger Immutability:** Dividend purification and compliance records are stored in PostgreSQL using fixed-point `NUMERIC(24,6)` semantics with append-only constraints (`ON DELETE RESTRICT`, no destructive in-place updates) to preserve full audit traceability.
2. **Strict Input & Boundary Validation:** External market feeds, FX rates, and user inputs are validated against strict Pydantic v2 contracts before entering analytical or compliance engines. Unverified or incomplete filings are quarantined under a fail-safe *"No Data, No Judgment"* gate.
3. **Minimal Data Footprint:** Portfolio diagnostics and **Buffer 1M** liquidity simulations process user-supplied structural parameters without requiring brokerage account credentials, custody access, or payment card information.
4. **Infrastructure Isolation:** Production services run inside isolated Docker containers with non-root execution contexts, environment-injected secrets, and rate-limiting middleware at the presentation layer.

---

## Reporting a Vulnerability

Please **do not** report security vulnerabilities or sensitive findings through public GitHub Issues.

If you identify a security concern related to the documentation, exposed artifacts, or the deployed interface, please report it privately via one of the following channels:

* **LinkedIn (Direct Message):** [https://linkedin.com](www.linkedin.com/in/madi-kalamzhan)
* **GitHub Private Vulnerability Reporting:** Use the **Security → Advisories → Report a vulnerability** tab in this repository (if enabled).
* **Email:** `madi.qalamzhan.ft@gmail.com`
* **Telegram (Direct Message):**[Telegram](https://t.me/MadiKalamzhan)

### What to Include
* A clear description of the issue and potential impact.
* Steps to reproduce or relevant references (without including real user data).

Acknowledgment will be provided within **72 hours**, followed by remediation updates once verified.
