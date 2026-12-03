# Add User Controls for Markdown Display

## Purpose

Guide implementation of user-facing commands that let users enable or disable Markdown rendering in a CLI application.

## When to use it

Use this prompt when a terminal-based AI application already supports Markdown rendering and needs runtime controls for that behavior.

## Required context

Provide:

- `[REPOSITORY]`: repository URL or local project path.
- `[BASE_BRANCH]`: branch to use as the starting point.
- `[COMMAND_FRAMEWORK]`: existing command or input-dispatch mechanism, if known.
- `[CONFIGURATION]`: current Markdown-related settings, if known.

The assistant must inspect the repository to discover missing details.

## Prompt

```text
Implement user controls for Markdown display in [REPOSITORY].

Work on a separate feature branch from the appropriate base branch. Do not commit the implementation directly to the main/default branch.

First inspect the existing command handling, rendering pipeline, configuration system, and tests. Identify how Markdown rendering is currently enabled, disabled, and applied to responses. Follow the existing architecture rather than introducing a parallel command system.

Add these display commands:

- /markdown on
  Enable Markdown rendering for subsequent output.

- /markdown off
  Disable Markdown rendering for subsequent output.

Behavioral requirements:
1. Parse both commands through the application's existing command-dispatch mechanism.
2. Validate the supplied value and provide a clear response for unsupported or missing values.
3. Make the setting affect subsequent rendering without corrupting the underlying response content.
4. Keep the setting's scope and persistence consistent with the product's existing session/configuration behavior. Inspect and document that behavior; do not silently introduce persistence.
5. Ensure normal chat input is not accidentally interpreted as a display command.
6. Preserve existing defaults and behavior unless a change is explicitly required.

Testing:
- Test enabling Markdown and verify that subsequent output is rendered accordingly.
- Test disabling Markdown and verify that subsequent output is rendered as plain text.
- Test invalid values, missing arguments, whitespace, and command parsing.
- Test that switching modes does not duplicate, lose, or mutate response content.
- Test interaction with streaming and existing rendering behavior.
- Ensure tests validate user-visible behavior rather than merely checking internal flags.

Documentation:
- Document both commands, their accepted values, and their effect.
- Explain whether the setting is session-scoped or persistent, based on the implementation.
- Update command help or usage documentation where applicable.

Before finishing:
- Review the implementation and diff for unrelated changes.
- Run relevant tests and report their actual results.
- Confirm all changes are on the separate feature branch.
- Summarize implementation details, tests, documentation changes, and remaining limitations.
```

## Usage notes

- This prompt covers the two confirmed commands `/markdown on` and `/markdown off`.
- Do not assume settings persist across restarts; determine the intended scope from the existing application behavior or an explicit product requirement.
- If the application has no command-dispatch mechanism, propose the smallest architecture-consistent addition before implementing it.
