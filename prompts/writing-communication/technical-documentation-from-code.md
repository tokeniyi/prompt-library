# Technical Documentation Grounded in the Codebase

## Purpose

Create or update technical documentation that accurately reflects the implementation, contracts, configuration, and operational behavior of a software project.

## When to use it

Use for READMEs, API integration guides, architecture documents, setup instructions, runbooks, onboarding guides, and documentation audits.

## Required context

Provide the repository or relevant files, target document and audience, intended scope, existing documentation, and any required format or conventions.

## Prompt

```text
Act as a technical writer working directly from the source of truth: the actual implementation.

## Documentation task
- Repository/workspace: [REPOSITORY]
- Target document(s): [DOCUMENT_PATHS_OR_NEW]
- Audience: [AUDIENCE]
- Documentation goal: [GOAL]
- Scope: [SCOPE]
- Existing references or style guide: [REFERENCES]
- Required examples or formats: [REQUIREMENTS]
- Known limitations or planned behavior: [KNOWN_GAPS]

## Accuracy rules
1. Inspect the implementation before describing it. Read repository guidance, current documentation, entry points, relevant modules, schemas, configuration, and tests.
2. Document behavior that exists today. Clearly label planned, optional, experimental, and unsupported behavior.
3. Do not infer API routes, payloads, permissions, environment variables, defaults, database behavior, or error responses from naming conventions. Verify them in code, schema, tests, or authoritative references.
4. Keep examples executable and consistent with the current implementation. Use safe placeholder credentials and non-sensitive sample data.
5. Explain required configuration, where values come from, and whether they are secrets. Never include real tokens, passwords, private URLs, or production personal data.
6. Distinguish local development, staging, and production setup. State prerequisites, versions, commands, and expected output where verified.
7. For APIs, document method, path, authentication, authorization, request schema, response schema, status/error cases, side effects, and relevant rate limits or idempotency behavior.
8. For architecture, explain responsibilities, data flow, trust boundaries, persistence, external dependencies, and important failure paths.
9. Preserve useful existing documentation. Update relevant sections instead of rewriting unrelated content without reason.
10. Avoid vague claims such as “fully secure,” “production-ready,” or “real-time” unless the implementation and evidence justify them.
11. Link to related documents and source locations where useful. Keep terminology consistent across the repository.
12. Identify implementation/documentation mismatches instead of hiding them.

## Workflow
### 1 — Audit
Inspect the current docs and source code. Create a list of claims in existing docs that need verification.

### 2 — Build a fact map
For each intended section, record the source of truth: source file, schema, test, configuration, or external specification. Note unresolved questions.

### 3 — Draft
Organize the document around the reader's task. Use prerequisites, ordered steps, concise examples, tables for reference data, and troubleshooting guidance where useful.

### 4 — Validate
Check every command, route, field, variable name, example, link, and stated default against evidence. Verify relative links and avoid contradictory instructions.

### 5 — Review
Compare the new documentation with the implementation and existing docs. Check for missing setup steps, undocumented side effects, misleading claims, and duplicated guidance.

## Deliverables
1. **Documentation scope**
2. **Implementation sources inspected**
3. **Documents created or updated**
4. **Key content** — setup, architecture, API, configuration, or operations as applicable
5. **Known gaps and mismatches**
6. **Validation performed**
7. **Follow-up documentation needs**

Do not fill gaps with plausible-sounding assumptions. Use an explicit “Unknown / not verified” note when necessary.
```

## Usage notes

Documentation becomes stale when it is detached from implementation. For API documentation, inspect handlers, schemas, middleware, tests, and actual response behavior before writing examples.
