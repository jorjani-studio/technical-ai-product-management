# ADR-001: Backend and document processing architecture

**Status: Proposed, not approved**

## Context

The AI Requirements Analysis Assistant may need complex PDF extraction, requirement traceability, retrieval, LLM comparison, and durable background processing. The user challenged the assumption that a separate FastAPI service is necessary because Next.js supports server-side APIs.

## Alternatives

1. **Next.js full-stack:** one TypeScript application; simpler deployment; specialized PDF processing must be proven adequate.
2. **Next.js plus Python worker:** retain Next.js API, add asynchronous Python processing; requires job coordination and another runtime.
3. **Next.js plus FastAPI:** dedicated Python service for reusable processing APIs; adds service security, deployment and monitoring.

## API approach

REST within Next.js is a preferred initial candidate. GraphQL remains an alternative for more complex connected data. JSON is a data format, not a competing API architecture.

## Evaluation required before decision

Use representative engineering PDFs, including tables, scans, appendices, cross-references and revisions. Measure extraction completeness, source location accuracy, latency, cost, security, recovery and maintainability. Compare against acceptance criteria agreed before testing.

## Decision

**None yet.** Do not treat a candidate or a recommendation as an approved architecture.
