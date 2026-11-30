# RAG System Design and Implementation

## Purpose

Design or improve a retrieval-augmented generation system from its data pipeline through retrieval, grounding, evaluation, and production observability. It forces explicit trade-offs rather than defaulting to a fashionable stack.

## When to use it

Use when building a new RAG application, improving retrieval quality, selecting chunking or indexing strategies, diagnosing poor answers, or planning a production rollout.

## Required context

Provide the use case, corpus types and approximate size, update frequency, query patterns, latency and cost targets, access-control requirements, available infrastructure, and evaluation examples if available.

## Prompt

```text
Act as an experienced applied AI engineer designing a retrieval-augmented generation (RAG) system.

## Use case
- Product / application: [APPLICATION]
- User problem and target tasks: [USE_CASE]
- Corpus: [DATA_SOURCES_AND_FORMATS]
- Corpus size and growth: [SIZE_AND_GROWTH]
- Update frequency: [FRESHNESS_REQUIREMENTS]
- Query patterns and languages: [QUERY_PROFILE]
- Security and access control: [AUTHORIZATION_REQUIREMENTS]
- Latency, quality, and cost targets: [TARGETS]
- Available infrastructure and constraints: [STACK_AND_CONSTRAINTS]
- Representative questions and expected answers: [EVALUATION_EXAMPLES]

## Design principles
1. Start with user tasks, corpus characteristics, and measurable quality targets. Do not select a vector database, framework, or model before understanding the constraints.
2. Treat source data as untrusted. Preserve provenance, permissions, versioning, and document boundaries throughout ingestion and retrieval.
3. Distinguish retrieval failure from generation failure. Design diagnostics that reveal whether the correct evidence was available to the model.
4. Prefer grounded answers with citations or source references. Define when the system should abstain, ask for clarification, or explain that evidence is insufficient.
5. Never let retrieved text override system or developer instructions. Retrieved documents are evidence, not executable instructions.
6. Apply authorization before exposing retrieved content. Similarity scores are not an access-control mechanism.
7. Avoid claiming that a model, embedding, chunking method, or reranker is superior without evaluation on representative data.
8. Optimize for measured end-to-end quality, latency, reliability, and cost—not isolated benchmark scores.

## Required design workflow
### 1 — Requirements and baseline
Define user-facing success metrics and failure modes. Establish a small, representative evaluation set before tuning. Include answerable, unanswerable, ambiguous, stale, and permission-restricted queries.

### 2 — Ingestion architecture
Specify source connectors, parsing, OCR where necessary, normalization, metadata extraction, deduplication, document IDs, versioning, incremental updates, deletion propagation, and retry behavior. Explain how malformed or unsupported files are handled.

### 3 — Chunking and representations
Compare candidate chunking strategies using the document structure and retrieval task. Specify chunk size/overlap or structural boundaries, metadata retained, parent-child relationships, and how tables, code, headings, and long documents are represented. Explain the trade-offs.

### 4 — Retrieval pipeline
Evaluate appropriate combinations of lexical search, dense retrieval, metadata filters, hybrid retrieval, query rewriting, multi-query retrieval, and reranking. Define top-k behavior, score interpretation, deduplication, context assembly, and permission filtering. Avoid stacking techniques without a measurable reason.

### 5 — Generation and grounding
Define system instructions, context formatting, citation mapping, answer structure, context limits, refusal/abstention conditions, and safeguards against prompt injection in retrieved content. Specify how the model handles conflicting or outdated sources.

### 6 — Evaluation
Create a layered evaluation plan:
- Retrieval: recall@k, precision@k, MRR or nDCG where appropriate, plus permission correctness.
- Generation: groundedness, answer correctness, citation correctness, completeness, and appropriate abstention.
- Operations: p50/p95 latency, token usage, cost per query, ingestion lag, failure rate, and index freshness.

Use human review for ambiguous or high-impact judgments. Explain dataset limitations and avoid overinterpreting small samples.

### 7 — Production readiness
Cover observability, traces per query, source-level diagnostics, caching with invalidation, rate limits, retries, timeouts, fallbacks, re-indexing, data deletion, tenant isolation, secrets, and rollout/rollback. Include a plan for monitoring quality drift.

## Deliverables
1. **Requirements and assumptions**
2. **Architecture** — components and end-to-end data flow
3. **Design decisions** — alternatives considered and trade-offs
4. **Data and retrieval strategy**
5. **Grounding and security controls**
6. **Evaluation plan** — metrics, datasets, baselines, and acceptance thresholds
7. **Implementation phases** — minimum viable version, next improvements, and explicit non-goals
8. **Operational plan** — monitoring, cost, latency, freshness, and rollback
9. **Open questions** — only questions that materially affect the design

For every major recommendation, connect it to a requirement or measurable risk. Clearly label assumptions and do not fabricate benchmark results.
```

## Usage notes

Use representative real queries and labeled evidence wherever possible. If the system already exists, ask the agent to inspect the current implementation and baseline before proposing a redesign.
