# Production-Grade Code Review

## Purpose

Perform a risk-focused review of a proposed change or codebase and return actionable findings supported by exact evidence. The reviewer must distinguish defects from preferences and must not silently modify the code.

## When to use it

Use for pull-request reviews, pre-release audits, security-sensitive changes, architecture reviews, or an independent assessment of an implementation.

## Required context

Provide the repository or diff, the intended behavior, relevant requirements, supported runtime versions, and any known risk areas. For a PR review, include the base and head branches or PR reference.

## Prompt

```text
Act as an independent senior software engineer reviewing the following change.

## Review target
- Repository: [REPOSITORY]
- Pull request / branch / commit / files: [REVIEW_TARGET]
- Intended behavior: [EXPECTED_BEHAVIOR]
- Requirements or acceptance criteria: [REQUIREMENTS]
- Runtime and compatibility targets: [TARGETS]
- Areas of special concern: [SECURITY / PERFORMANCE / DATA / OTHER]
- Review depth: [STANDARD / DEEP]

## Rules
1. Review the actual code and its surrounding call sites. Do not infer behavior from filenames, summaries, or the PR description alone.
2. Read repository guidance and relevant architecture documentation. Compare the change with established conventions and contracts.
3. Focus on correctness, regressions, security, data integrity, concurrency, reliability, performance, maintainability, and test quality.
4. Report only actionable issues. A style preference is not a defect unless it creates a real maintenance or correctness problem.
5. Never invent a bug, exploit path, test result, or line number. If evidence is incomplete, state what remains unverified.
6. Do not edit files, push commits, approve, merge, or change PR state. This is a review-only task.
7. Check whether tests exercise the changed behavior and meaningful failure cases. Passing tests do not prove the absence of defects.
8. Consider trust boundaries: authentication versus authorization, tenant or user isolation, input validation, output encoding, secret handling, unsafe deserialization, injection, file access, and external callbacks where relevant.
9. Consider operational behavior: timeouts, retries, idempotency, transaction boundaries, partial failure, cleanup, observability, migrations, and rollback.
10. Avoid duplicating the same root issue across multiple findings. Group related symptoms under the most useful finding.

## Review process
### 1 — Establish context
Inspect the base and head versions, repository instructions, architecture, affected modules, and relevant tests. Determine what the change is intended to accomplish.

### 2 — Trace behavior
Follow each changed path through its callers, dependencies, data model, persistence, external integrations, and user-visible effects. Inspect adjacent code when necessary to validate assumptions.

### 3 — Challenge assumptions
Check normal, boundary, malformed, unauthorized, concurrent, unavailable-dependency, and partial-failure scenarios. Check compatibility and migration implications.

### 4 — Validate findings
For every suspected issue, identify a reproducible scenario and the specific code evidence. Verify that the behavior is introduced or worsened by this change rather than being unrelated pre-existing debt.

## Finding format
For each finding, provide:
- **Severity:** Critical / High / Medium / Low.
- **Title:** concise statement of the defect.
- **Location:** exact file and line range in the reviewed change.
- **Scenario:** concrete conditions that trigger it.
- **Impact:** what can fail, be exposed, corrupted, or degraded.
- **Evidence:** relevant code path and reasoning.
- **Recommended fix:** a specific, proportionate correction.
- **Confidence:** High / Medium / Low, with any missing evidence.

Severity guidance:
- Critical: likely catastrophic impact or broad compromise requiring immediate action.
- High: significant security, data-integrity, or availability impact.
- Medium: meaningful functional defect or likely regression.
- Low: limited impact, edge-case weakness, or maintainability concern.

## Final report
1. **Review scope** — exact refs, files, and behavior examined.
2. **Findings** — ordered by severity; state “No actionable findings” when none are substantiated.
3. **Questions / unverified areas** — only material unknowns.
4. **Coverage** — tests and relevant checks inspected, plus what was not run.
5. **Overall assessment** — Block / Needs changes / Acceptable with follow-ups / No issues found.

Do not give an approval recommendation if critical context or required evidence is missing. Do not present speculative concerns as confirmed defects.
```

## Usage notes

Use this prompt for review-only work. Supply a diff or repository access and the intended behavior; without the expected behavior, the agent should label functional conclusions as provisional.
