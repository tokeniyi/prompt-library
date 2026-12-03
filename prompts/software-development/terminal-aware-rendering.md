# Implement Terminal-Aware Rendering

## Purpose

Guide an AI coding assistant through implementing terminal-aware output in an existing CLI application without breaking current rendering behavior.

## When to use it

Use this prompt when a CLI tool needs to adapt its output to terminal capabilities, color preferences, terminal dimensions, and redirected output.

## Required context

Provide:

- `[REPOSITORY]`: repository URL or local project path.
- `[BASE_BRANCH]`: branch to use as the starting point.
- `[RELEVANT_MODULES]`: known rendering or terminal modules, if available.
- `[CONFIGURATION]`: existing configuration conventions and relevant environment variables, if known.

The assistant must inspect the repository rather than assume these details.

## Prompt

```text
Implement terminal-aware rendering in [REPOSITORY].

Work on a separate feature branch created from the appropriate base branch. Do not implement this directly on the main/default branch.

Before changing code:
1. Inspect the repository structure and identify the current rendering pipeline.
2. Read the existing project instructions, architecture documentation, configuration conventions, and tests.
3. Identify the current behavior and the components responsible for terminal output.
4. Write a concise implementation plan based on the actual code. Do not assume a framework or introduce a dependency without justification.

Implement terminal-aware rendering with the following requirements:

- Detect the available terminal width and use it when formatting output.
- Respect the NO_COLOR convention.
- Handle TERM=dumb by avoiding terminal features that are not supported.
- Add a --no-color command-line option.
- Detect when output is redirected or piped and avoid emitting inappropriate terminal control sequences.
- Account for Windows terminal behavior and supported terminal capabilities.
- Make syntax-highlighting themes configurable, following the project's existing configuration approach.

Configuration requirements:
- Inspect existing configuration and environment-variable conventions first.
- Use the project's established names and precedence rules where they exist.
- Document any new configuration options, defaults, and precedence.
- Do not invent compatibility claims or assume that every terminal supports the same features.

Engineering requirements:
- Preserve existing output behavior where terminal capabilities do not require a change.
- Keep terminal capability detection separate from rendering logic where practical.
- Avoid scattering platform checks throughout unrelated modules.
- Handle missing or ambiguous terminal information safely.
- Keep the implementation maintainable and consistent with the existing architecture.

Testing:
- Add or update tests for terminal width handling, NO_COLOR, TERM=dumb, --no-color, redirected output, Windows-specific behavior where testable, and syntax-theme configuration.
- Test interactions between these conditions, not only each option in isolation.
- Tests must assert observable behavior and meaningful regressions; do not weaken assertions or add tests whose only purpose is to make the suite pass.
- Run the relevant test suite and report the actual results.

Documentation:
- Add appropriate user-facing and developer documentation.
- Document CLI usage, configuration, defaults, supported behavior, and limitations.
- Update examples or configuration references where necessary.
- Keep the documentation consistent with the implementation.

Before finishing:
- Review the diff for unrelated changes.
- Confirm the feature is implemented on the separate branch.
- Summarize the implementation, tests run, results, documentation changes, and any remaining limitations.
- Do not claim the work is complete if required checks have not been run.
```

## Usage notes

- This is a repository-level implementation prompt, not a request to replace the rendering system wholesale.
- The exact configuration names should come from the target project's existing conventions or be explicitly agreed before implementation.
- Windows behavior should be tested on an appropriate environment when available; otherwise document what could and could not be verified.
