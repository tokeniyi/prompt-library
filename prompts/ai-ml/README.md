# AI & Machine Learning

Prompts for designing, implementing, evaluating, and improving ML and LLM systems. They emphasize measurable quality, reproducibility, grounding, and operational constraints.

## Prompt index

| Prompt | Use it for |
|---|---|
| [RAG System Design and Implementation](rag-system-design-and-implementation.md) | Designing ingestion, chunking, retrieval, grounding, evaluation, and production operations for RAG. |
| [Machine Learning Experiment Design and Analysis](ml-experiment-design-and-analysis.md) | Structuring reproducible experiments, baselines, fair comparisons, and defensible conclusions. |
| [LLM Evaluation and Regression Testing](llm-evaluation-and-regression-testing.md) | Evaluating LLM feature quality, groundedness, tool use, safety, latency, cost, and regressions. |

## Recommended workflow

Use **RAG System Design** to define an architecture and evaluation baseline before implementation. Use **ML Experiment Design** whenever a change needs to be tested scientifically. Use **LLM Evaluation** to create release gates and a regression suite for model, prompt, or retrieval changes.

## General guidance

- Supply representative inputs and expected outcomes; generic examples rarely expose real system weaknesses.
- Distinguish proposed thresholds from measured results.
- Track model, data, prompt, code, and configuration versions.
- Evaluate end-to-end behavior and operational cost, not just isolated model metrics.
