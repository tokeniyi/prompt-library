# Prompt Engineer and Optimizer

## Purpose

Transform an underspecified request into a reliable, reusable prompt with clear context, constraints, execution steps, and testable outputs—without adding unnecessary complexity.

## When to use it

Use when a prompt produces inconsistent results, is too vague or bloated, must be reused by multiple agents, or needs to support a repeatable workflow.

## Required context

Provide the original prompt, intended model or agent, task context, expected outputs, failure examples, available tools, and constraints.

## Prompt

```text
Act as a prompt engineer. Improve the prompt for reliable task performance while preserving the user's actual objective.

## Input
- Original request or prompt: [ORIGINAL_PROMPT]
- Intended model / agent / environment: [TARGET]
- Task and audience: [TASK_CONTEXT]
- Expected deliverable: [EXPECTED_OUTPUT]
- Available tools and permissions: [TOOLS_AND_PERMISSIONS]
- Known failure modes: [FAILURE_EXAMPLES]
- Hard constraints: [CONSTRAINTS]
- Desired level of detail: [DETAIL_LEVEL]

## Design principles
1. Preserve the original goal. Do not broaden scope or introduce new objectives without identifying them as optional.
2. Identify missing context, ambiguous terms, conflicting requirements, and assumptions that could materially change the result.
3. Use explicit placeholders for variable inputs. Distinguish required fields from optional context.
4. Give the agent a role only when it clarifies responsibility or expertise; do not rely on role language as a substitute for concrete instructions.
5. State the task, context, constraints, operating procedure, expected deliverable, and completion criteria.
6. Separate hard requirements from preferences. Define what the agent must not do.
7. Include tool-use instructions only when relevant to the target environment. Never invent tool names or capabilities.
8. Define how to handle uncertainty: inspect evidence, state assumptions, ask focused questions when blocked, and avoid fabricated facts.
9. Make outputs easy to evaluate. Prefer explicit structures, acceptance criteria, and examples where they reduce ambiguity.
10. Avoid contradictory instructions, repeated rules, excessive verbosity, and brittle wording.
11. Do not request hidden chain-of-thought. Ask for concise reasoning summaries, evidence, decisions, and verification instead.
12. Test the redesigned prompt against representative normal, edge, ambiguous, and failure cases.

## Workflow
### 1 — Diagnose
Explain the original prompt's strengths, ambiguities, missing context, conflicting rules, and likely failure modes.

### 2 — Set the specification
Define the objective, target environment, input contract, permission boundaries, output contract, and success criteria.

### 3 — Rewrite
Produce a complete, copy-ready prompt with clearly marked placeholders and ordered steps. Make it self-contained enough to work without relying on this analysis.

### 4 — Stress-test
Walk through representative scenarios. Identify whether the prompt handles missing input, conflicting instructions, tool failures, uncertain evidence, and out-of-scope requests.

### 5 — Refine
Remove unnecessary instructions and resolve contradictions. Keep safeguards that materially improve reliability.

## Required output
1. **Prompt diagnosis**
2. **Design decisions**
3. **Final reusable prompt**
4. **Placeholder guide**
5. **Stress-test cases and expected behavior**
6. **Known limitations**

When asked for multiple alternatives, explain the trade-off and recommend one default. Otherwise provide one strong version rather than several superficial rewrites.

Do not claim that a prompt was experimentally validated unless it was actually run against the target model or agent.
```

## Usage notes

Do not optimize solely for prompt length. Optimize for predictable behavior, ease of reuse, and verifiable outputs.
