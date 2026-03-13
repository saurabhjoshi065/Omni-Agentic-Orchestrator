# Project Research Summary

**Project:** Omni-Agentic-Orchestrator
**Domain:** Multi-agent MCP Server (Financial Auditing)
**Researched:** March 2026
**Confidence:** HIGH

## Executive Summary

The Omni-Agentic-Orchestrator is a specialized multi-agent MCP server designed for high-fidelity financial auditing and database orchestration. It moves beyond traditional sampling-based audits to perform 100% population testing by leveraging advanced SQL features (Window Functions, Recursive CTEs) within a local SQLite environment. The system employs a "Persona-based" architecture where distinct agents (@ledger-auditor, @integrity-sentinel, @ops-investigator) handle specialized tasks like transaction consistency, cross-DB sync-drift detection, and recursive revenue leakage analysis.

The recommended approach centers on a "Local-First, High-Performance" stack using Node.js 22, TypeScript, and `better-sqlite3`. Security is a foundational requirement, implemented through a non-bypassable "Security Guard" layer that prevents destructive SQL execution. Key risks include silent sync-drift between SQL and JSON stores, potential performance collapses in recursive queries, and "Hallucination Propagation" where agents treat upstream hypotheses as facts. These are mitigated by a Unified Connector bridge, strict depth limits on CTEs, and a "Citations Required" pattern for tool outputs.

## Key Findings

### Recommended Stack

The stack is optimized for the 2025-2026 Node.js ecosystem, prioritizing ESM-native performance, financial precision, and robust type safety across multi-agent boundaries.

**Core technologies:**
- **Node.js 22.x (LTS):** Runtime — Built-in test runner, `node:sqlite` (optional), and first-class ESM support for modern development.
- **@modelcontextprotocol/sdk (1.26.0+):** Protocol Layer — The industry standard for LLM-to-tool connectivity, supporting advanced features like Sampling and Progress tracking.
- **better-sqlite3 (11.x):** Database — High-speed synchronous API for local SQLite, supporting Window Functions and CTEs essential for auditing.
- **TypeScript 5.x:** Language — Mandatory for defining complex JSON schemas required for reliable MCP tool interactions.
- **decimal.js:** Financial Precision — Crucial for avoiding floating-point errors in ledger calculations.

### Expected Features

The feature set distinguishes between standard auditing expectations and advanced agentic differentiators.

**Must have (table stakes):**
- **100% Population Testing** — Moving beyond 1-5% sampling to analyze every record.
- **Automated Reconciliation** — Three-way matching (Order vs. Invoice vs. Payment).
- **Immutable Audit Trail** — Verifiable logs of every tool execution and data read.

**Should have (competitive):**
- **Recursive Revenue Leakage Analysis** — Tracing "Chains of Failure" in transaction dependency graphs.
- **Cross-Platform Sync-Drift Detection** — Finding discrepancies between SQL Ledgers and JSON Metadata.
- **Security Guard Engine** — Keyword blocker to prevent destructive SQL from LLM-facing tools.

**Defer (v2+):**
- **Interactive Elicitation** — Using MCP Sampling to ask users for missing context.
- **Vector-Augmented Auditing** — Adding vector stores for unstructured contract auditing.

### Architecture Approach

The architecture follows a modular "Persona-based" design, isolating specialized logic into distinct agent handlers while sharing a robust core infrastructure for security and connectivity.

**Major components:**
1. **Security Guard Layer** — Validates and sanitizes LLM-generated SQL against destructive commands.
2. **Unified Connector Bridge** — Provides a parallel interface for merging data from SQL (Ledgers) and JSON (Metadata).
3. **Mock Factory** — Generates high-fidelity, anomaly-injected transaction data for realistic auditing scenarios.

### Critical Pitfalls

1. **Silent Sync-Drift (SQL vs. NoSQL)** — Desynchronization between ledger and metadata stores; mitigated by the Unified Connector's read-consistency patterns.
2. **Security Guard Bypass** — Obfuscation techniques to circumvent keyword filters; mitigated by read-only DB connections and tokenizer-aware guards.
3. **Recursive CTE Performance Collapse** — Unbounded recursion causing system hangs; avoided by strict depth limits and statement timeouts.
4. **Hallucination Propagation** — Agents treating hypotheses as facts; mitigated by "Citations Required" and spot-check patterns.
5. **Financial Precision "Ghost Gaps"** — IEEE 754 rounding errors; mitigated by mandatory `decimal.js` usage.

## Implications for Roadmap

Based on research, suggested phase structure:

### Phase 1: Foundation (Data & Schema)
**Rationale:** Establishing a reliable data source and precise math foundation is critical before building analysis logic.
**Delivers:** `MockFactory.js`, `schema.sql`, and `decimal.js` integration.
**Addresses:** 100% Population Testing, Financial Precision.
**Avoids:** Financial Precision "Ghost Gaps" pitfall.

### Phase 2: Infrastructure (Connectivity & Security)
**Rationale:** The "Security Guard" and "Unified Connector" must be in place before exposing any tools to an LLM.
**Delivers:** `SecurityGuard.js`, `UnifiedConnector.js`, and the MCP Server entry point.
**Uses:** Node.js 22, `better-sqlite3`, `@modelcontextprotocol/sdk`.
**Implements:** Security Guard Layer and Unified Connector Bridge.

### Phase 3: Intelligence (Audit Tools)
**Rationale:** Implementing the core value proposition of high-signal auditing tools.
**Delivers:** `@ledger-auditor` (Window Functions), `@ops-investigator` (Recursive CTEs), and `@integrity-sentinel` (Sync-Drift) tools.
**Addresses:** Revenue Leakage Analysis, Sync-Drift Detection.
**Avoids:** Recursive CTE "Performance Collapse" and Hallucination Propagation.

### Phase Ordering Rationale

- **Data-First:** Building the Mock Factory early ensures that all subsequent development can be verified against realistic anomalies.
- **Security-Before-Intelligence:** The Security Guard is a prerequisite for any agentic tool to prevent accidental data loss during development.
- **Dependency Grouping:** Grouping tools by persona allows for incremental testing of specialized logic without cross-contaminating agent state.

### Research Flags

Phases likely needing deeper research during planning:
- **Phase 3 (Intelligence):** Recursive CTE performance tuning for SQLite and cross-db merging logic in Node.js for high-volume data.

Phases with standard patterns (skip research-phase):
- **Phase 2 (Infrastructure):** MCP SDK implementation and basic keyword-based security are well-documented.

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | HIGH | Verified with 2025 Node.js LTS and MCP 1.26 specs. |
| Features | HIGH | Domain-specific fintech requirements are well-defined. |
| Architecture | HIGH | Persona-based modular design is standard for MAS. |
| Pitfalls | HIGH | Specific SQLite and financial math traps are well-documented. |

**Overall confidence:** HIGH

### Gaps to Address

- **Large-Scale Data Merging:** Performance validation for `Promise.all` based merging of 50k+ rows between SQL and JSON.
- **SQL Tokenization:** Selecting a lightweight, ESM-compatible SQL tokenizer if the simple keyword guard proves too brittle.

## Sources

### Primary (HIGH confidence)
- [Model Context Protocol Docs](https://modelcontextprotocol.io) — Verified 2025-11-25 spec features.
- [Node.js 22 Release Notes](https://nodejs.org/en/blog/announcements/v22-release-announce) — Verified LTS stability.
- [better-sqlite3 Documentation](https://github.com/WiseLibs/better-sqlite3) — Verified Window Function and CTE support.

---
*Research completed: March 2026*
*Ready for roadmap: yes*
