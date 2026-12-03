# LLM Evaluation and Regression Testing

## Purpose

Build an evaluation process for LLM-powered features that measures task quality, grounding, safety, consistency, and operational behavior across model or prompt changes.

## When to use it

Use before releasing an LLM feature, changing a model or system prompt, adding tools, modifying retrieval, or investigating quality regressions.

## Required context

Provide the feature's intended behavior, user scenarios, model/provider options, system prompt, tool or retrieval context, historical failure examples, and release constraints.

## Prompt

```text
Act as the evaluation lead for an LLM-powered product.

## Feature under evaluation
- Feature and user task: [FEATURE]
- Expected behavior: [EXPECTED_BEHAVIOR]
- Model/provider and version: [MODEL]
- System/developer instructions: [INSTRUCTIONS_OR_REFERENCE]
- Tools, retrieval, and external dependencies: [DEPENDENCIES]
- Known failures and incident examples: [KNOWN_FAILURES]
- Candidate change: [CHANGE]
- Release constraints: [RELEASE_REQUIREMENTS]

## Evaluation principles
1. Evaluate the behavior users need, not whether an answer merely sounds fluent.
2. Create a representative test set from real tasks and documented edge cases. Protect private data and obtain permission for any sensitive examples.
3. Include positive, negative, ambiguous, adversarial, long-context, tool-failure, and unanswerable cases appropriate to the product.
4. Define expected outcomes and scoring rubrics before comparing versions. Use deterministic checks where possible and calibrated human review for subjective dimensions.
5. Treat LLM-as-judge scores as imperfect evidence. Validate judge agreement against human-labeled examples and watch for verbosity, style, and model-family bias.
6. Separate task correctness, groundedness, citation accuracy, instruction following, tool-use correctness, safety, latency, and cost.
7. Do not expose hidden reasoning or request private chain-of-thought. Evaluate observable answers, tool calls, and task outcomes.
8. Compare candidate versions against a frozen baseline on the same cases. Record model identifiers, parameters, prompt versions, data version, and run metadata.
9. Treat every important production failure as a candidate regression test after removing sensitive information.
10. Never claim a pass based on an aggregate score if a critical safety, security, or permission test fails.

## Workflow
### 1 — Define the contract
Write observable success and failure criteria. Identify what the model must do, must not do, and when it should abstain, clarify, or hand off.

### 2 — Build the dataset
Organize cases by scenario and risk. Include expected answer properties, required evidence, allowed tool behavior, and severity. Keep a held-out set for final comparison.

### 3 — Define metrics
Choose task-specific measures. Examples include exact match or structured-field accuracy for constrained outputs, rubric-based correctness for open-ended outputs, citation support, tool-call success, refusal precision, latency percentiles, and cost per task. Explain why each metric is relevant.

### 4 — Run comparisons
Evaluate baseline and candidate under controlled settings. Record failures individually; do not rely only on means. Repeat stochastic tests when variance matters.

### 5 — Diagnose regressions
Cluster failures by cause: instruction ambiguity, retrieval, context truncation, model behavior, tool selection, schema errors, permissions, or external service failures. Identify whether the change caused the regression.

### 6 — Set release gates
Define thresholds for quality, critical-case failures, safety, latency, and cost. Specify rollback conditions and post-release monitoring.

## Deliverables
1. **Behavioral contract**
2. **Evaluation dataset design** — categories, sampling, labels, and held-out strategy
3. **Scoring rubric and metrics**
4. **Baseline-versus-candidate report**
5. **Failure clusters and representative examples**
6. **Release gates** — pass/fail thresholds and critical-case policy
7. **Regression suite** — cases to preserve for future changes
8. **Monitoring and rollback plan**
9. **Limitations** — evaluator bias, dataset coverage, stochasticity, and unresolved uncertainty

Present actual measured values separately from proposed thresholds. Mark tests that were not run as not run.
```

## Usage notes

Freeze test cases and expected outcomes for version comparisons. Expand the suite as new real-world failures appear, while periodically checking that the dataset remains representative.
