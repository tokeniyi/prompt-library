# Meta Prompts

Prompts that define how an AI assistant should select capabilities, improve instructions, and operate reliably across tasks. Adapt these to the actual model, environment, policies, tools, and permissions.

## Prompt index

| Prompt | Use it for |
|---|---|
| [Context-Aware Skill and Tool Router](context-aware-skill-and-tool-router.md) | Selecting relevant installed skills and tools based on the task, without unnecessary tool calls. |
| [Prompt Engineer and Optimizer](prompt-engineer-and-optimizer.md) | Diagnosing, rewriting, and stress-testing prompts for predictable results. |
| [Reliable General-Purpose Agent Operating Contract](reliable-agent-operating-contract.md) | Establishing a reusable inspect-plan-execute-verify communication contract for an agent. |

## Recommended workflow

Use **Context-Aware Skill and Tool Router** when an agent has an installed capability catalogue. Use **Prompt Engineer and Optimizer** to improve a prompt that performs inconsistently. Use **Reliable Agent Operating Contract** as a base instruction for multi-step agents, then adapt its permissions and safety boundaries to the deployment environment.

## General guidance

- These prompts supplement, rather than replace, system policies, platform rules, skill instructions, and tool documentation.
- A router cannot use tools it cannot discover or access.
- Define write permissions and approval requirements explicitly before enabling external actions.
