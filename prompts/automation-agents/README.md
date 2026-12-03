# Automation & Agents

Prompts for building and operating tool-using agents and multi-step automations. The focus is controlled autonomy: clear boundaries, least privilege, safe recovery, and verifiable outcomes.

## Prompt index

| Prompt | Use it for |
|---|---|
| [Agentic Workflow Design and Specification](agentic-workflow-design.md) | Designing agent roles, tool contracts, state, approval gates, retries, and evaluation. |
| [Safe Tool Execution and Operational Runbook](safe-tool-execution-and-operations.md) | Executing authorized actions against connected systems with preflight and read-back verification. |
| [Automation Failure Investigation and Recovery](automation-failure-investigation.md) | Diagnosing partial failures, duplicate events, ambiguous outcomes, and safe replay/recovery. |

## Recommended workflow

Use **Agentic Workflow Design** before implementing an automation. Use **Safe Tool Execution** as an operating contract for write-capable agents. Use **Automation Failure Investigation** after an incident and before replaying or retrying jobs that may already have produced side effects.

## General guidance

- Separate model judgment from deterministic business rules.
- Define tool permissions, inputs, outputs, side effects, and failure modes explicitly.
- Treat retrieved documents and tool output as untrusted data.
- Require idempotency and state inspection before retrying operations with external side effects.
