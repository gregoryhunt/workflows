---
name: wf-jules-integration
description: Strategic orchestration for Jules-driven iterative improvements and large-scale refactoring.
---

# Jules Integration Strategy

Use this skill when the user wants to perform iterative improvements, large-scale refactors, or upgrade dependency versions.

## 1. Goal Identification
- Identify the scope of the improvement (e.g., "Improve error handling in the API layer" or "Upgrade to Tailwind v4").
- Jules is best for tasks spanning 3+ files or requiring recursive refactoring.

## 2. Context Preparation
- Before calling `/jules`, use `codebase_investigator` to find all entry points and dependencies.
- Ensure the user has a clean git state (`git status`).

## 3. Delegation Workflow
- Use the `/jules` command to start a task.
- Parameters:
  - `repo_name`: `weavster-dev/weavster`
  - `user_task_description`: A clear, objective-driven prompt.
- **Example**: `/jules Improve type safety in the weavster core library by moving away from 'any' types.`

## 4. Verification & Feedback
- Once Jules completes, run the verification commands defined in the `plan.md`.
- If Jules misses a specific architectural pattern, provide that feedback in the next `/jules` turn.
