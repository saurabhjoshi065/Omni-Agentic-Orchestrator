# v1 Requirements — Omni-Agentic-Orchestrator

## 🎯 v1 Requirements

### Authentication & Sessions
- [ ] **AUTH-01**: User can create account with email/password.
- [ ] **AUTH-03**: Secure session management.

### Financial Auditing Core
- [ ] **AUDIT-01**: 100% population testing (instead of sampling).
- [ ] **AUDIT-02**: Automated three-way matching.
- [ ] **AUDIT-03**: Threshold-based alerting with window functions.

### Security & Guardrails
- [ ] **SEC-01**: Keyword-based SQL Injection Guard.
- [ ] **SEC-02**: Read-only database connector wrapper.

### Multi-Agent Orchestration
- [ ] **AGENT-01**: @ledger-auditor persona (deep SQL analysis).
- [ ] **AGENT-02**: @integrity-sentinel persona (cross-db synchronization).
- [ ] **AGENT-03**: @ops-investigator persona (system health).

---

## 🚀 v2 Requirements (Deferred)
- **AUTH-02**: Email verification.
- **AUTH-04**: Magic link login.
- **AUTH-05**: OAuth (Google, GitHub).
- **AUDIT-04**: Recursive revenue leakage analysis (CTE-based).
- **AUDIT-05**: Cross-platform sync-drift detection (SQL vs. JSON).
- **SEC-03**: Tokenizer-aware advanced SQL guard.

## 🚫 Out of Scope
- **Production Stores** — PostgreSQL, MongoDB, etc. are excluded to ensure a zero-configuration, 100% data-safe demonstration.
- **Narrative Markdown Reports** — `generate_compliance_summary` will focus on structured JSON for agent-to-agent consumption.

---
*Last updated: 13 March 2026 after project initialization*
