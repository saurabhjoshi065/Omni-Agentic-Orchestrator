# Roadmap — Omni-Agentic-Orchestrator

## Phase 1: Foundation (Data & Schema)
*Focus: Establishing the data source, financial precision, and project structure.*

### v1 Requirements
- **CORE-01**: Initialize project structure and ESM configuration.
- **DATA-01**: Build `MockFactory.js` to generate 10,000+ transaction rows with realistic anomalies.
- **SQL-01**: Implement Advanced SQL schema with indexes and constraints.
- **AUDIT-01**: 100% population testing (data readiness).

### Success Criteria
- [ ] **Data Volume**: `MockFactory.js` successfully generates 10,000+ rows of anomalous transaction data in < 2 seconds.
- [ ] **Schema Integrity**: Database schema passes all CHECK constraint and Foreign Key validation tests.
- [ ] **Math Precision**: Financial calculations across generated data demonstrate zero "ghost gaps" (using `decimal.js`).

---

## Phase 2: Infrastructure (Connectivity & Security)
*Focus: Building the secure bridge between agents and the data layer.*

### v1 Requirements
- **CONN-01**: Build `UnifiedConnector.js` for parallel SQLite and JSON lookups.
- **SEC-01**: Implement production-grade Security Guard layer (keyword-based).
- **SEC-02**: Read-only database connector wrapper.
- **AUTH-01**: User can create account with email/password.
- **AUTH-03**: Secure session management.
- **MCP-01**: Define MCP tool schemas for personas.

### Success Criteria
- [ ] **Secure Execution**: Any attempt to execute `DROP`, `DELETE`, or `UPDATE` via the tool layer is blocked by the Security Guard.
- [ ] **Parallel Retrieval**: `UnifiedConnector.js` retrieves and merges SQL and JSON data with < 100ms overhead.
- [ ] **Session Security**: Authentication flow issues cryptographically secure tokens and maintains state across restarts.

---

## Phase 3: Intelligence (Audit Tools & Personas)
*Focus: Implementing the high-signal auditing tools and agent personas.*

### v1 Requirements
- **MCP-02**: Implement MCP tool handlers using Window Functions and CTEs.
- **TOOL-01**: Create `get_account_snapshot` (cross-platform data).
- **TOOL-02**: Create `analyze_revenue_leakage` (recursive CTEs).
- **TOOL-03**: Create `generate_compliance_summary` (structured JSON).
- **AUDIT-02**: Automated three-way matching.
- **AUDIT-03**: Threshold-based alerting with window functions.
- **AGENT-01**: @ledger-auditor persona (deep SQL analysis).
- **AGENT-02**: @integrity-sentinel persona (cross-db synchronization).
- **AGENT-03**: @ops-investigator persona (system health).
- **DOC-01**: Complete "Architect's README".
- **DOC-02**: Add a `setup.sh` for easy installation.

### Success Criteria
- [ ] **Anomaly Detection**: `@ledger-auditor` correctly identifies 100% of injected anomalies using Window Functions.
- [ ] **Leakage Tracing**: `@ops-investigator` traces a chain of 5+ failed transaction dependencies using recursive CTEs.
- [ ] **Sync Verification**: `@integrity-sentinel` flags 100% of intentionally induced sync-drifts between SQL and JSON stores.
- [ ] **Zero-Config Setup**: New users can go from `git clone` to a running MCP server in < 60 seconds using `setup.sh`.
