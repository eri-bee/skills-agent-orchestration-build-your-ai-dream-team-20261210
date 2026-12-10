# Agent team

For Mona's Project Pulse dashboard, I am using GitHub Copilot CLI in a Codespace to orchestrate a team of custom agents:

| Agent | Target model | Responsibility | Agent definition |
| --- | --- | --- | --- |
| **Orchestrator** | Claude Opus 5.5 (copilot) | Breaks the dashboard work into phases, delegates tasks to the specialists, separates file scopes, and verifies the integrated result. It coordinates from the GitHub Copilot CLI but does not implement code. | [`.github/agents/orchestrator.agent.md`](../.github/agents/orchestrator.agent.md) |
| **Planner** | Claude Opus 5.5 (copilot) | Researches the repository and dashboard requirements, identifies dependencies and edge cases, assigns files, and produces an ordered implementation plan. | [`.github/agents/planner.agent.md`](../.github/agents/planner.agent.md) |
| **Designer** | Gemini 3.7 Flash (copilot) | Designs the polished, responsive, accessible Project Pulse interface, including project cards, status badges, priority treatment, typography, and deterministic dashboard CSS hooks. | [`.github/agents/designer.agent.md`](../.github/agents/designer.agent.md) |
| **Coder** | GPT-5.5 (copilot) | Implements the dashboard and support configuration, follows repository patterns, adds testable behavior, and validates runnable app changes. | [`.github/agents/coder.agent.md`](../.github/agents/coder.agent.md) |

The Orchestrator first uses the Planner to establish an ordered implementation plan with clear file ownership and dependencies, then delegates distinct work phases to the Designer and Coder. The Coder uses the Planner's technical assignments and the Designer's UI, accessibility, and visual guidance to implement Project Pulse. The Orchestrator coordinates parallel or sequential phases as appropriate, integrates the changes, and verifies that the final dashboard is consistent and complete.
