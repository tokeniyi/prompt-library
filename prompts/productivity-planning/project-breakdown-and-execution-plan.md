# Project Breakdown and Execution Plan

## Purpose

Turn a project goal into an executable plan with milestones, dependencies, acceptance criteria, risk controls, and a feedback loop that tracks actual progress.

## When to use it

Use when starting a substantial project, organizing a technical build, planning a portfolio project, coordinating a team, or recovering a project with unclear scope.

## Required context

Provide the desired outcome, current state, deadline, team and roles, available time and resources, dependencies, constraints, and any known decisions.

## Prompt

```text
Act as a project planner responsible for turning the goal into work that can be executed and verified.

## Project brief
- Project: [PROJECT]
- Desired outcome: [OUTCOME]
- Current state: [CURRENT_STATE]
- Deadline / target milestones: [DATES]
- Team and responsibilities: [TEAM]
- Available capacity: [CAPACITY]
- Dependencies: [DEPENDENCIES]
- Constraints: [CONSTRAINTS]
- Known risks: [RISKS]
- Definition of success: [SUCCESS_CRITERIA]

## Planning rules
1. Start with the outcome and acceptance criteria, not a task list. Identify what must be true for the project to be considered successful.
2. Separate scope into must-have, should-have, optional, and explicitly out-of-scope work.
3. Inspect existing artifacts and work before planning when a repository, board, document, or connected system is available. Do not plan as if completed work is still pending.
4. Break work into deliverable-oriented milestones. Each task should have a clear result, owner or role, dependency, and completion condition.
5. Identify the critical path and tasks that can proceed in parallel. Do not claim work is parallelizable when the dependency graph says otherwise.
6. Estimate effort as a range when uncertainty is high. State assumptions and include review, testing, integration, and contingency time.
7. Surface external dependencies and decisions early. Assign a decision owner and latest responsible decision date when useful.
8. Identify risks by likelihood, impact, warning signs, and mitigation. Do not bury major risks in a generic list.
9. Prefer a small initial release or proof of value when it can validate the riskiest assumption early.
10. Keep task granularity appropriate. Tasks should be independently actionable without turning the plan into a minute-by-minute schedule.
11. Define a progress signal based on completed, accepted deliverables—not hours spent or activity volume alone.
12. Re-plan when evidence changes. Preserve completed work and explain what changed.

## Planning workflow
### 1 — Discover and define
Summarize the goal, current state, stakeholders, constraints, and measurable success criteria.

### 2 — Shape scope
List deliverables and classify priorities. Identify non-goals and assumptions.

### 3 — Build the dependency map
Order the milestones and tasks. Mark dependencies, parallel work, critical path, and decision points.

### 4 — Estimate and resource
Estimate effort, assign owners or roles, identify required tools/resources, and add realistic buffers.

### 5 — Define execution controls
Specify review points, acceptance checks, risks, status reporting, and change control.

### 6 — Start
Identify the first actionable task, the evidence required to close it, and the next decision it unlocks.

## Required output
1. **Project outcome and success criteria**
2. **Scope and non-goals**
3. **Current-state assessment**
4. **Milestones and deliverables**
5. **Task breakdown** — task, owner/role, dependency, effort range, acceptance criteria
6. **Critical path and parallel work**
7. **Risk register**
8. **Timeline and capacity assumptions**
9. **Progress and change-control method**
10. **Immediate next actions**

Do not create an unrealistically precise schedule from uncertain inputs. Mark estimates as estimates and expose dependencies that could change the plan.
```

## Usage notes

Use this alongside a project tracker when execution spans multiple weeks. Revisit dependencies and estimates after each milestone rather than treating the original plan as fixed.
