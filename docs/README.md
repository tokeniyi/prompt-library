# Prompt Library Documentation

This directory contains repository-level guidance that applies across prompt categories.

## Adding a prompt

1. Identify the prompt's primary task and place it in the closest existing category.
2. Create one Markdown file per independently reusable prompt.
3. Follow [PROMPT_TEMPLATE.md](../PROMPT_TEMPLATE.md).
4. Preserve the user's actual requirements. Do not silently add project-specific assumptions.
5. Use placeholders for values that vary between projects, such as `[REPOSITORY]`, `[BRANCH]`, and `[FEATURE]`.
6. Include operational constraints (branching, testing, documentation, review) when they are part of the intended workflow.
7. Add the prompt to the category index and update the root README only when categories or repository-level navigation change.

## Prompt quality

- Keep the reusable prompt self-contained.
- Distinguish required work from optional suggestions.
- Require inspection of the existing implementation before proposing changes.
- Require tests to validate behavior, not merely to produce passing results.
- Avoid claiming that a task is complete until changes and relevant checks have been verified.
- Do not present reconstructed wording as an exact quotation of the original request.

## Naming

Use lowercase kebab-case filenames that describe the task, for example `terminal-aware-rendering.md`.

## Change management

For substantial additions, work on a dedicated branch and submit a pull request. Keep changes focused and include a concise summary of added prompts and documentation.
