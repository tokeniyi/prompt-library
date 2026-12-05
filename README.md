# Prompt Library

A curated collection of reusable prompts for AI tools and agents. This repository is a personal, growing library for prompts that solve practical problems across software development, AI/ML, research, learning, automation, writing, and productivity.

The goal is to keep prompts **organized, reusable, understandable, and easy to improve**—not simply to collect long prompt dumps.

## Categories

| Category | What belongs here | Starter prompts |
|---|---|---:|
| [Software Development](prompts/software-development/) | Coding, debugging, code review, architecture, testing, Git and documentation | 4 |
| [AI & Machine Learning](prompts/ai-ml/) | LLMs, RAG, model development, evaluation and ML workflows | 3 |
| [Research & Learning](prompts/research-learning/) | Technical research, explanations, study plans and learning workflows | 3 |
| [Automation & Agents](prompts/automation-agents/) | AI agents, workflows, tool use and process automation | 3 |
| [Writing & Communication](prompts/writing-communication/) | Editing, technical writing, professional communication and content | 3 |
| [Productivity & Planning](prompts/productivity-planning/) | Planning, organization, task breakdown and personal workflows | 3 |
| [Meta Prompts](prompts/meta-prompts/) | Prompts that configure, guide or improve how an AI assistant operates | 3 |

**Current collection:** 22 reusable prompts across 7 categories. Each category README is an index with guidance on choosing the right prompt.

## How to use this repository

1. Browse the category that matches your task.
2. Open a prompt and read its purpose, intended use, and required context.
3. Copy the prompt into your AI tool or agent configuration.
4. Replace placeholders such as `[PROJECT]`, `[REPOSITORY]`, or `[CONTEXT]` with actual details. Mark irrelevant fields as none rather than leaving ambiguity.
5. Adapt permissions, available tools, and platform-specific instructions to the environment in which the agent will run.
6. Check the output against the prompt's stated deliverables and completion criteria.

## Prompt quality guidelines

A useful prompt should:

- State the objective and relevant context clearly.
- Define the expected output, acceptance criteria, and completion condition.
- Include important constraints, permission boundaries, and things the AI must not assume.
- Ask the AI to inspect available evidence before making claims when the task depends on external context.
- Separate required work from optional improvements.
- Define how to handle uncertainty, missing information, and tool failures.
- Require verification for implementation or external actions.
- Avoid unnecessary instructions that do not improve the result.

## Adding a prompt

Use [PROMPT_TEMPLATE.md](PROMPT_TEMPLATE.md) when adding a new prompt.

- Put each prompt in the most relevant category.
- Use a descriptive filename in lowercase kebab-case.
- Explain when to use it and what information the user must provide.
- Keep prompts tool-agnostic unless a prompt genuinely depends on a specific tool.
- Update this README if you add a new category.
- See [docs/README.md](docs/README.md) for repository documentation and contribution conventions.

## Repository structure

```text
prompt-library/
├── README.md
├── PROMPT_TEMPLATE.md
├── docs/
│   └── README.md
└── prompts/
    ├── software-development/
    │   ├── README.md
    │   ├── terminal-aware-rendering.md
    │   ├── markdown-display-controls.md
    │   └── dependency-stabilization-before-feature-work.md
    ├── ai-ml/
    ├── research-learning/
    ├── automation-agents/
    ├── writing-communication/
    ├── productivity-planning/
    └── meta-prompts/
```

Prompts are starting points, not substitutes for platform policies, tool documentation, or project-specific requirements. Review and adapt them before using them in a consequential workflow.
