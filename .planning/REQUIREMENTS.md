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

## 📈 v1 Traceability Matrix

| Requirement ID | Description | Roadmap Phase |
|----------------|-------------|---------------|
| **CORE-01** | Initialize project structure and ESM configuration. | Phase 1: Foundation |
| **DATA-01** | Build `MockFactory.js` for anomaly-injected data. | Phase 1: Foundation |
| **SQL-01** | Advanced SQL schema with indexes and constraints. | Phase 1: Foundation |
| **AUDIT-01** | 100% population testing capability. | Phase 1: Foundation |
| **CONN-01** | `UnifiedConnector.js` for parallel SQLite/JSON lookups. | Phase 2: Infrastructure |
| **SEC-01** | Keyword-based SQL Injection Guard. | Phase 2: Infrastructure |
| **SEC-02** | Read-only database connector wrapper. | Phase 2: Infrastructure |
| **AUTH-01** | User can create account with email/password. | Phase 2: Infrastructure |
| **AUTH-03** | Secure session management. | Phase 2: Infrastructure |
| **MCP-01** | Define MCP tool schemas for personas. | Phase 2: Infrastructure |
| **MCP-02** | Implement MCP tool handlers (Window Functions/CTEs). | Phase 3: Intelligence |
| **TOOL-01** | `get_account_snapshot` (cross-platform). | Phase 3: Intelligence |
| **TOOL-02** | `analyze_revenue_leakage` (recursive CTEs). | Phase 3: Intelligence |
| **TOOL-03** | `generate_compliance_summary` (structured JSON). | Phase 3: Intelligence |
| **AUDIT-02** | Automated three-way matching. | Phase 3: Intelligence |
| **AUDIT-03** | Threshold-based alerting with window functions. | Phase 3: Intelligence |
| **AGENT-01** | @ledger-auditor persona (deep SQL analysis). | Phase 3: Intelligence |
| **AGENT-02** | @integrity-sentinel persona (cross-db sync). | Phase 3: Intelligence |
| **AGENT-03** | @ops-investigator persona (system health). | Phase 3: Intelligence |
| **DOC-01** | Complete "Architect's README". | Phase 3: Intelligence |
| **DOC-02** | Add a `setup.sh` for easy installation. | Phase 3: Intelligence |

---
*Last updated: 13 March 2026 after roadmap creation*
