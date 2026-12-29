# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate this team and build Mona's Project Pulse dashboard.

## Orchestrator

- **Target model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Coordinates the Planner, Coder, and Designer, splits the work into dependency-aware phases, assigns file scopes, and verifies that the integrated dashboard hangs together.
- **Definition:** [.github/agents/orchestrator.agent.md](../.github/agents/orchestrator.agent.md)

## Planner

- **Target model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Researches the repository and requirements, identifies edge cases and dependencies, and produces a practical implementation plan for the orchestrator.
- **Definition:** [.github/agents/planner.agent.md](../.github/agents/planner.agent.md)

## Coder

- **Target model:** GPT-5.5 (copilot)
- **Responsibility:** Implements the dashboard code and supporting configuration, validates behavior, and keeps changes within the assigned file scope.
- **Definition:** [.github/agents/coder.agent.md](../.github/agents/coder.agent.md)

## Designer

- **Target model:** Gemini 3.7 Flash (copilot)
- **Responsibility:** Defines the dashboard's UI/UX, accessibility, visual hierarchy, responsive layout, project cards, status badges, and interaction direction.
- **Definition:** [.github/agents/designer.agent.md](../.github/agents/designer.agent.md)
