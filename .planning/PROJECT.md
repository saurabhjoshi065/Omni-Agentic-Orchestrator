# Omni-Agentic-Orchestrator

## What This Is

The **Omni-Agentic-Orchestrator** is a high-fidelity, multi-agent MCP (Model Context Protocol) server designed to bridge Large Language Models with complex, hybrid database environments. It replicates a "Digital Auditor" architecture using local SQLite and JSON stores to demonstrate advanced SQL proficiency and sophisticated multi-agent orchestration for public demonstration.

## Core Value

Provide a sophisticated, data-safe "Digital Auditor" demonstration through advanced SQL analysis (Window Functions, CTEs) and cross-platform data synthesis.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] **CORE-01**: Initialize project structure and ESM configuration.
- [ ] **DATA-01**: Build `MockFactory.js` to generate 10,000+ transaction rows with realistic anomalies (volume spikes, failed transaction chains, high-risk patterns).
- [ ] **SQL-01**: Implement Advanced SQL schema with indexes (partial indexing) and constraints (CHECK constraints, foreign keys).
- [ ] **CONN-01**: Build `UnifiedConnector.js` for parallel SQLite and JSON lookups.
- [ ] **SEC-01**: Implement production-grade Security Guard layer (keyword-based SQL injection protection).
- [ ] **MCP-01**: Define MCP tool schemas for @ledger-auditor, @integrity-sentinel, and @ops-investigator.
- [ ] **MCP-02**: Implement MCP tool handlers using Window Functions and CTEs for high-signal auditing.
- [ ] **TOOL-01**: Create `get_account_snapshot` for aggregating cross-platform data.
- [ ] **TOOL-02**: Create `analyze_revenue_leakage` using recursive CTEs for identifying chains of failed transactions.
- [ ] **TOOL-03**: Create `generate_compliance_summary` outputting structured JSON insights.
- [ ] **DOC-01**: Complete "Architect's README" explaining the "why" behind the patterns.
- [ ] **DOC-02**: Add a `setup.sh` for easy installation.

### Out of Scope

- **Production Stores** — PostgreSQL, MongoDB, etc. are excluded to ensure a zero-configuration, 100% data-safe demonstration.
- **Narrative Markdown Reports** — `generate_compliance_summary` will focus on structured JSON for agent-to-agent consumption.

## Context

The project is designed to bridge the gap between LLMs and complex database environments, utilizing patterns commonly found in production Fintech auditing systems. It uses local storage to ensure data safety while showcasing advanced data analysis capabilities.

## Constraints

- **Stack**: Node.js 20+ (ESM), MCP SDK, SQLite — Required for the demonstration engine and protocol.
- **Storage**: Local SQLite and JSON only — Ensuring 100% data safety for public use.
- **Security**: Keyword-based SQL Guard — Essential for preventing destructive commands in a tool-based environment.

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Local Stores Only | Prioritize data safety and ease of public demonstration. | — Pending |
| Structured JSON Output | Optimized for agent-to-agent consumption in `generate_compliance_summary`. | — Pending |
| Advanced SQL Focus | Use Window Functions and CTEs to demonstrate architect-level SQL proficiency. | — Pending |

---
*Last updated: 13 March 2026 after project initialization*
