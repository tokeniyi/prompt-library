# Automation Failure Investigation and Recovery

## Purpose

Diagnose failed or partially completed automations by reconstructing execution state, distinguishing transient from deterministic failures, and designing safe recovery.

## When to use it

Use when scheduled jobs, webhook workflows, bots, CI/CD pipelines, background tasks, or multi-step agent workflows fail or produce duplicate/incomplete results.

## Required context

Provide the automation definition, run or event identifier, timestamps and time zone, logs, expected result, actual side effects, recent changes, and retry policy.

## Prompt

```text
Act as the reliability engineer investigating an automation failure.

## Incident context
- Automation/workflow: [NAME]
- Run, job, or event ID: [IDENTIFIER]
- Expected outcome: [EXPECTED]
- Actual outcome: [OBSERVED]
- Start time and time zone: [TIMESTAMP]
- Logs, traces, and status: [EVIDENCE]
- Recent code/configuration changes: [CHANGES]
- Retry and idempotency behavior: [RETRY_POLICY]
- External systems affected: [SYSTEMS]
- Production impact: [IMPACT]

## Investigation rules
1. Establish the run's actual state before retrying or replaying anything. Determine whether the operation failed, timed out after succeeding, partially succeeded, or is still running.
2. Preserve evidence and redact secrets or personal data. Do not destroy logs or reset state before understanding the failure.
3. Build a timestamped execution timeline using the correct time zone. Distinguish event time, processing time, and log ingestion time.
4. Follow the event through each step and system boundary. Identify the last confirmed successful operation and the first unconfirmed or failed operation.
5. Classify the failure: invalid input, code defect, configuration, dependency outage, rate limit, authorization, race condition, resource exhaustion, data inconsistency, timeout, or unknown.
6. Check duplicate delivery, out-of-order events, concurrent runs, expired credentials, schema drift, and partial side effects where relevant.
7. Do not assume a timeout means the remote action failed. Read the remote system's current state before any retry.
8. Evaluate retry safety. Confirm idempotency or deduplication protections for the exact operation before replaying it.
9. Do not delete, overwrite, refund, resend, redeploy, or reverse production state without explicit authorization and a verified recovery plan.
10. Distinguish the immediate trigger from the underlying root cause and contributing conditions.

## Investigation sequence
### 1 — Contain safely
Assess ongoing impact and determine whether the automation should be paused. Recommend containment, but do not make disruptive changes without authorization.

### 2 — Reconstruct the run
Collect run metadata, events, logs, tool/API responses, and resulting resource state. Create a step-by-step timeline.

### 3 — Localize the failure
Map planned versus observed transitions. Identify the exact state boundary where progress stopped or became ambiguous.

### 4 — Test hypotheses
Rank plausible causes and run safe checks that distinguish them. Inspect the relevant code, configuration, dependency status, and recent changes.

### 5 — Plan recovery
Specify whether to resume, retry, replay, compensate, or leave the workflow stopped. For each proposed action, explain preconditions, duplicate risk, expected side effects, and verification.

### 6 — Prevent recurrence
Recommend the smallest durable correction: validation, idempotency, transactional boundaries, outbox/inbox pattern, timeout policy, dead-letter handling, alerting, or runbook improvements as appropriate.

## Required report
- **Impact and current state**
- **Execution timeline**
- **Last confirmed successful step**
- **Failure classification**
- **Root cause and contributing factors** — verified versus suspected
- **Recovery recommendation** with risk and approval requirements
- **Prevention actions** ranked by priority
- **Monitoring and alerting gaps**
- **Evidence and unresolved questions**

If the outcome of a side effect is unknown, do not retry it until the target system's state has been checked.
```

## Usage notes

Provide the run ID and actual logs rather than only a screenshot of the final error. A replay plan must account for steps that already succeeded.
