# Workflows Extension for Gemini CLI

A professional-grade Gemini CLI extension for automated research, milestone-based planning, and iterative implementation with a built-in auto-correction loop.

## Overview

This extension transforms the Gemini CLI into a senior AI architect and developer that follows a structured, evidence-based development lifecycle:

1.  **Research** (`/research`): Deep analysis of the codebase using the `codebase_investigator` sub-agent.
2.  **Plan** (`/plan`): Interactive creation of milestone-based implementation plans.
3.  **Implement** (`/implement`): Systematic, phase-by-phase execution with automated verification.
4.  **Refine**: Post-implementation reviews via CodeRabbit and project-wide refactoring via Jules.

## Key Features

- **Personal vs. Shared Namespaces**: Maintains an atomic `thoughts/{namespace}/NNNN-slug/` directory structure to isolate features and prevent documentation conflicts.
- **Auto-Correction Loop**: The implementation agent reads a `changelog.md` before every phase to adapt its strategy based on real-world code deviations.
- **Milestone-Based Planning**: Groups technical phases into user-facing milestones for easier validation.
- **Multi-Agent Orchestration**: Seamlessly delegates complex tasks to `codebase_investigator`, `browser_agent`, and `jules`.
- **Integrated Code Review**: Built-in iterative review cycle using CodeRabbit CLI.
- **Tutorial Syncing**: Dedicated logic to keep separate tutorial repositories in sync with core library changes.

## Commands

| Command | Description | Usage |
| :--- | :--- | :--- |
| `/research` | Analyze a bug or feature area and document findings. | `/research [topic]` |
| `/plan` | Create a structured plan from research or a ticket. | `/plan [path/to/research.md]` |
| `/implement` | Execute an approved plan phase-by-phase. | `/implement [path/to/plan.md]` |
| `/share` | Promote a personal feature directory to the shared namespace. | `/share [personal/path]` |
| `/setup` | Configure a project for the workflow (tools/MCPs). | `/setup [stack-name]` |
| `/upgrade` | Migrate existing documentation to the latest version. | `/upgrade` |

## Installation

1.  Clone this repository to your local machine.
2.  Open your global or project-level `.gemini/settings.json`.
3.  Add the extension path and enable experimental agents:

```json
{
  "extensions": [
    "/path/to/workflows"
  ],
  "experimental": {
    "enableAgents": true
  },
  "agents": {
    "overrides": {
      "browser_agent": {
        "enabled": true
      }
    }
  }
}
```

## Structure

- `commands/`: TOML definitions for all user-facing commands.
- `skills/`: Procedural instructions for complex logic (e.g., test writing, slug generation).
- `agents/`: Custom sub-agent personas (e.g., `error-analyzer`).
- `templates/`: Standardized markdown templates for plans, research, and PRs.
- `GEMINI.md`: The operational manual that guides the AI's internal reasoning.

## Directory Workflow

The extension enforces a "Thoughts" directory structure:
- `thoughts/{user}/0001-feature-name/research.md`
- `thoughts/{user}/0001-feature-name/plan.md`
- `thoughts/{user}/0001-feature-name/changelog.md`

Use the `/share` command to move your work to the `thoughts/shared/` directory for team review and implementation.

---
**Maintained by Gregory Hunt**
