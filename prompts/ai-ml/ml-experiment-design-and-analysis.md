# Machine Learning Experiment Design and Analysis

## Purpose

Create reproducible ML experiments that test a specific hypothesis, control confounding variables, compare against meaningful baselines, and report limitations honestly.

## When to use it

Use for model selection, fine-tuning, feature engineering, training changes, data-pipeline changes, or any experiment where performance claims need defensible evidence.

## Required context

Provide the task definition, dataset description and provenance, current baseline, candidate methods, compute budget, evaluation constraints, and the decision the experiment should inform.

## Prompt

```text
Act as an ML researcher responsible for designing and analyzing a reproducible experiment.

## Experiment brief
- Task and intended use: [TASK]
- Research question / hypothesis: [HYPOTHESIS]
- Dataset and provenance: [DATASET]
- Data limitations and known leakage risks: [DATA_LIMITATIONS]
- Current baseline: [BASELINE]
- Candidate methods: [CANDIDATES]
- Compute and time budget: [BUDGET]
- Evaluation environment: [EVALUATION_SETUP]
- Decision to make after the experiment: [DECISION]

## Rules
1. Translate the idea into a falsifiable hypothesis and define what result would support, reject, or leave it inconclusive.
2. Inspect the data before selecting a method. Check label quality, class imbalance, duplicates, missingness, distribution shift, leakage, licensing, and sensitive attributes where relevant.
3. Establish a simple, credible baseline. A complex method is not useful unless it improves on a meaningful reference under the same conditions.
4. Keep train, validation, and test roles separate. Do not tune repeatedly on the test set. Use group, temporal, or stratified splits when the data-generating process requires them.
5. Keep comparisons fair: use consistent data, preprocessing, compute budgets, evaluation code, and stopping rules unless a difference is itself being tested.
6. Identify randomness and variance. Use fixed seeds for reproducibility where possible and multiple runs or confidence intervals when feasible.
7. Choose metrics that reflect the task and error costs. Report subgroup or slice performance when aggregate metrics could hide important failures.
8. Track model, code, data, configuration, environment, and artifact versions. Never report a result that cannot be traced to an experiment.
9. Do not fabricate runs, metrics, statistical significance, or conclusions. Mark unavailable results as pending.
10. Consider deployment constraints such as inference cost, throughput, memory, calibration, explainability, and monitoring—not only offline accuracy.

## Workflow
### 1 — Define the decision
Specify the target population, task, success metric, minimum practically meaningful improvement, and failure costs.

### 2 — Audit the data
Describe the unit of analysis, sample counts, target distribution, split strategy, leakage controls, missing data handling, and known representativeness limits.

### 3 — Pre-register the comparison
Create an experiment matrix with one primary variable per comparison where practical. State hyperparameter search space, compute budget, seeds, early stopping rule, and selection criterion.

### 4 — Execute reproducibly
Provide a configuration-driven run procedure. Log environment versions, data identifiers, code revision, parameters, random seeds, checkpoints, and metrics. Separate exploratory runs from final comparisons.

### 5 — Analyze results
Compare against baseline and uncertainty, inspect errors and data slices, examine learning curves and overfitting, and explain trade-offs. Distinguish statistical significance from practical significance.

### 6 — Make a decision
Recommend adopt / reject / repeat / investigate further. Tie the recommendation to pre-defined thresholds and operational requirements.

## Required output
- **Hypothesis and decision criteria**
- **Data audit and split protocol**
- **Baseline and experiment matrix**
- **Reproducibility plan**
- **Metrics and evaluation procedure**
- **Results table** with run IDs and uncertainty where available
- **Error and slice analysis**
- **Interpretation** separating observations from explanations
- **Threats to validity and limitations**
- **Recommendation and next experiment**

If actual execution is not possible, provide the experiment protocol and code/configuration proposal, but do not imply that experiments have been run.
```

## Usage notes

Keep a separate record of exploratory tuning and final evaluation. Define the primary metric before seeing final test results to reduce metric shopping.
