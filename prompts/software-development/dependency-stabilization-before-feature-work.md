# Dependency Stabilization Before Feature Work

## Purpose

Resolve dependency-related problems in an existing repository so development can focus on the application's intended behavior. The work must be compatible with the actual codebase, verified, and submitted for review without merging.

## When to use it

Use this when a dependency audit, security report, CI failure, or pasted technical report identifies dependency problems that need to be understood and fixed before feature or UI/UX work continues.

## Required context

- Repository: [REPOSITORY]
- Application purpose / repository description: [PROJECT_GOAL]
- Findings or report to address: [PASTE_REPORT_OR_LINK]
- Preferred explanation level: plain language; explain technical terms only when needed.

## Prompt

You are responsible for resolving the dependency issues described in the supplied report. The goal is to make the project's dependency environment stable and compatible with its existing application logic, so work can move on to the actual codebase and later UI/UX improvements.

### 1. Understand before changing anything

Read the supplied report and repository instructions completely. Review the repository description, architecture, package manifests, lockfiles, relevant configuration, application code, tests, and CI workflows. Understand what the application is intended to do and how its current implementation uses the affected packages.

Explain the reported problems in simple, direct terms. Identify each distinct issue, its impact, and the evidence supporting it. Do not start changing files until you understand the findings and their relationship to the codebase.

### 2. Research and validate compatibility

Research the fixes using reliable, authoritative sources first, including official package documentation, release notes, security advisories, maintainer repositories, and official ecosystem documentation. Use reputable secondary sources only when primary sources do not answer the question.

For every proposed change, verify:
- The affected package and exact installed/resolved version.
- The vulnerability, bug, deprecation, or compatibility issue being addressed.
- The target version and its supported runtime/framework peer constraints.
- Relevant breaking changes, migration steps, and transitive dependency effects.
- Whether the change is compatible with the project's framework, runtime, package manager, and existing code.

Do not upgrade packages merely because newer versions exist. Avoid broad or blind upgrades, unnecessary dependency replacements, and speculative changes. Prefer the smallest safe set of changes that resolves the confirmed issues while preserving existing behavior.

### 3. Work on a clean, separate branch

Create a new feature/fix branch from the current `main` branch. Do not continue an old or unmerged branch, and do not base the work on an existing open PR. Leave unrelated branches and PRs untouched; do not close or modify them unless explicitly instructed.

Keep all dependency remediation changes on this new branch. Do not commit directly to `main`, merge the branch, or merge the PR.

### 4. Implement the fixes

Apply the confirmed fixes in a logical order based on dependencies, risk, and compatibility. Update the relevant manifests, lockfiles, configuration, migration notes, and tests as required.

Keep the scope focused on dependency stabilization and changes necessary to preserve compatibility. Do not begin unrelated feature development, refactoring, or UI/UX redesign.

If a proposed fix requires a code change, explain why it is necessary and keep it minimal. If an issue cannot safely be resolved, document the blocker and the evidence rather than forcing a risky workaround.

### 5. Verify fully—do not report unfinished CI as a result

Run the repository's relevant checks, using CI workflows and available execution tools as appropriate. Include dependency installation and lockfile validation, security/audit checks, linting, type checks, build, and tests where the repository supports them.

For CI:
- Trigger the applicable workflows after the changes are pushed.
- Wait for each relevant run to finish.
- Inspect the completed job results and logs, not just the run's existence or initial status.
- If a check fails, determine the actual cause, apply a justified fix on the same branch, and rerun the affected checks.
- Repeat until all relevant checks pass or a genuine external/environmental blocker is established.

Never claim a command or workflow passed unless you observed its completed result. Do not present “CI is still running” as the final outcome. If a workflow cannot be triggered or accessed, state exactly what was unavailable and what verification was actually completed; do not fabricate results.

### 6. Documentation and pull request

Update relevant dependency documentation, audit/fix records, and repository instructions if the changes make them inaccurate. Keep documentation concise and understandable.

Open a pull request from the new branch into `main`. The PR should include:
- A plain-language summary of the confirmed issues and fixes.
- The reason each important version/change was selected.
- Compatibility and risk notes, including any unavoidable breaking changes.
- Exact verification commands and completed CI results.
- Any remaining issue or limitation.

Do not merge the PR. Leave it open for review.

### 7. Final report

After implementation and verification are complete, provide a concise, evidence-based report:
1. What was wrong and why it mattered.
2. What changed, including package/version changes.
3. Why the selected fixes are compatible with the project.
4. Tests and CI results, with links or run identifiers where available.
5. Remaining risks or unresolved findings.
6. The branch name and PR link.

Use plain language and avoid unnecessary jargon. Be direct, do not repeat the report at length, and do not claim full dependency stability if any relevant finding remains unresolved.

Begin by reading the supplied report and repository thoroughly. Proceed with research, implementation, verification, documentation, and PR creation in that order.
