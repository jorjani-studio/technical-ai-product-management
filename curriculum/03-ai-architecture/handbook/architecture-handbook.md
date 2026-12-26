# Technical AI Product Management: Architecture Handbook

## Architecture layers

- **Presentation:** Next.js browser UI.
- **Application/API:** Next.js server Route Handlers or other authorized backend endpoints.
- **Processing:** TypeScript services, Python workers, or Python API services if justified.
- **Data:** PostgreSQL for structured records, pgvector for embeddings, object storage for original documents.
- **AI:** Embedding and LLM providers, with evaluation and review gates.

## API decision

REST is a **preferred starting point**, not a final architecture choice. GraphQL is an alternative for complex connected data. JSON is a serialization format used with both. Authorization is enforced server-side regardless of API style.

## Document processing acceptance checklist

- Record document revision, page, section and requirement identifier.
- Preserve tables, cross-references, exceptions and headings.
- Detect incomplete OCR and extraction.
- Compare TypeScript and Python processing on representative documents.
- Measure completeness, source correctness, runtime and correction effort.

## Retrieval and RAG checklist

- Apply project-scoped permissions to both keyword and vector retrieval.
- Measure candidate recall and retrieval misses.
- Treat semantic similarity as a candidate, not an equivalent obligation.
- Verify source citations and critical quantities.
- Distinguish no match found from a confirmed gap.

## Operations checklist

Use durable job state, bounded retries, idempotency, failure classification, monitoring and human review. Observe p50/p95 latency, queue time, error rates, token costs, extraction completeness and reviewer time.

## Architecture Decision Record template

**Status:** Proposed / Accepted / Superseded  
**Context:** Problem and constraints  
**Alternatives:** Considered options  
**Evaluation:** Evidence and acceptance criteria  
**Decision:** Selected option and authority  
**Consequences:** Risks, costs, dependencies and follow-up

## Current project position

Three backend alternatives remain open: Next.js only, Next.js with Python worker, Next.js with FastAPI. No final decision has been made. See the proposed ADR. Human approval is required for consequential requirements conclusions.
