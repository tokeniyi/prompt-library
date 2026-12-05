# Software Development

Prompts for working reliably in existing software projects. They are designed for coding agents and reviewers that need to understand the repository before changing it.

## Prompt index

| Prompt | Use it for |
|---|---|
| [Repository-Aware Feature Implementation](repo-aware-feature-implementation.md) | Inspecting an existing codebase, planning a feature, implementing it, and verifying acceptance criteria. |
| [Production-Grade Code Review](production-grade-code-review.md) | Evidence-based, review-only analysis of correctness, security, reliability, performance, and maintainability. |
| [Root-Cause Debugging and Regression Isolation](root-cause-debugging.md) | Reproducing bugs, testing hypotheses, establishing root cause, and preventing regressions. |
| [Dependency Stabilization Before Feature Work](dependency-stabilization-before-feature-work.md) | Understanding dependency findings, researching compatible fixes, stabilizing dependencies, running completed verification, and opening a review PR. |

## Recommended workflow

For a new feature, start with **Repository-Aware Feature Implementation**. When dependencies are blocking progress, use **Dependency Stabilization Before Feature Work** first. Once implementation is ready, use **Production-Grade Code Review** as an independent review. When behavior is already failing and the cause is unclear, use **Root-Cause Debugging** before making speculative changes.

## General guidance

- Give the agent repository access and point it to the relevant issue, requirements, or acceptance criteria.
- Ask it to inspect the current branch, working tree, instructions, and existing implementation before editing.
- Keep implementation, review-only, dependency remediation, and debugging tasks distinct.
- Require exact verification commands and observed results. A written claim that tests passed is not evidence.
