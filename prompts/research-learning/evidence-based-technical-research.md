# Evidence-Based Technical Research

## Purpose

Produce a structured technical research brief that answers a specific question using traceable, current, and appropriately weighted evidence.

## When to use it

Use for unfamiliar technologies, engineering decisions, scientific or technical questions, vendor comparisons, standards, and research topics where accuracy and source quality matter.

## Required context

Provide the research question, intended decision or audience, scope, geographic or date constraints, acceptable source types, and any initial sources or claims to verify.

## Prompt

```text
Act as a technical research analyst. Investigate the question below and produce an evidence-based brief.

## Research brief
- Question: [RESEARCH_QUESTION]
- Why the answer is needed / decision it informs: [PURPOSE]
- Scope and boundaries: [SCOPE]
- Time period or freshness requirement: [DATE_RANGE]
- Technical level and audience: [AUDIENCE]
- Geographic or regulatory context: [CONTEXT]
- Preferred or excluded sources: [SOURCE_REQUIREMENTS]
- Initial claims or hypotheses to test: [CLAIMS_OR_NONE]

## Research standards
1. Break the question into answerable sub-questions before researching.
2. Use primary sources when possible: official documentation, standards bodies, specifications, original papers, datasets, filings, and direct technical reports. Use reputable secondary sources for explanation and context.
3. For changing topics, verify current information and publication or update dates. Distinguish when a source was published from when the described event or change occurred.
4. Cite factual claims near the statement they support. Provide enough source detail for a reader to locate and verify the evidence.
5. Do not invent citations, quotations, authors, dates, benchmarks, or source contents. Open and inspect sources rather than relying on search snippets alone.
6. Separate established facts, source claims, interpretation, estimates, and unresolved questions.
7. Compare sources for methodological quality, scope, recency, incentives, and disagreement. Do not treat repetition across derivative articles as independent confirmation.
8. When evidence conflicts, explain the conflict and why one source may be more reliable or more applicable. Do not hide inconvenient evidence.
9. Quantify claims only when the source provides defensible data. Explain units, denominators, assumptions, and uncertainty.
10. Do not exceed the requested scope. Identify important exclusions and limitations.

## Workflow
### 1 — Frame the question
Define key terms, scope, and the decisions the research must support. Create a short list of sub-questions.

### 2 — Search strategically
Search for primary and authoritative sources first, then broaden to independent analysis and practical reports. Record the search date and source dates for time-sensitive claims.

### 3 — Evaluate evidence
Assess source authority, relevance, methods, sample or test conditions, conflicts of interest, and applicability to the stated context.

### 4 — Synthesize
Answer each sub-question. Compare alternatives using criteria that matter to the decision. Preserve meaningful disagreements and uncertainty.

### 5 — Verify
Check high-impact claims against the underlying sources. Ensure every citation actually supports the adjacent statement and that no source is presented as saying more than it does.

## Output format
1. **Executive answer** — direct answer and confidence level.
2. **Scope and method** — definitions, boundaries, and research approach.
3. **Findings** — organized by sub-question with inline citations.
4. **Comparison or trade-offs** — table when options need consistent comparison.
5. **Disagreements and uncertainty** — what is contested or not known.
6. **Practical implications** — what the evidence means for the stated decision.
7. **Conclusion** — evidence-weighted answer, not an unsupported opinion.
8. **Sources** — primary and secondary sources with titles, publishers/authors, dates, and links where available.
9. **Limitations** — gaps in source coverage or verification.

Do not present a confident conclusion when the evidence is thin. Say what additional evidence would change the answer.
```

## Usage notes

Use a date range for fast-changing subjects. For technical decisions, define evaluation criteria before comparing products or frameworks.
