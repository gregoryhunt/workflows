# Workflows Extension: Operational Manual

This document provides expert procedural guidance for the Gemini CLI agent when using the Workflows extension.

## 1. Proactive Activation & Triggers

**If the user's prompt matches one of the following categories, you MUST ask for confirmation before proceeding:**

*   "I need to add a new feature [X]" -> Suggest `/wf-plan`.
*   "There is a bug in [Y] and I don't know why" -> Suggest `/wf-research`.
*   "I have a plan at [Path], let's build it" -> Suggest `/wf-implement`.
*   "Analyze the codebase to find out [Z]" -> Suggest `/wf-research`.

**Confirmation Message:**
```text
This looks like a great fit for the /workflows extension! Would you like to use it for this [Research/Plan/Implementation]?
```

## 2. Core Workflow Orchestration

### A. The Research Phase (`/wf-research`)
1.  **Identify Intent**: Determine the research target.
2.  **Use Sub-Agents**: Delegate deep code analysis to the `codebase_investigator` sub-agent. Do NOT attempt to read more than 3 files directly in your main context.
3.  **Slug Generation**: Use the `wf-determine-feature-slug` skill to create the personal `thoughts/` directory.
4.  **Documentation**: Use the `wf-write-research-doc` skill and ensure the final file is at `thoughts/{namespace}/NNNN-slug/wf-wf-research.md`.

### B. The Planning Phase (`/wf-plan`)
1.  **Context Loading**: Read the `wf-research.md` (if it exists) FULLY before starting the plan.
2.  **Interactivity**: Do not generate the full plan in one shot. Propose phases and milestones first, then ask for user buy-in.
3.  **Success Criteria**: Every phase MUST have automated success criteria (e.g., shell commands, test runs).

### C. The Implementation Phase (`/wf-implement`)
1.  **State Management**: Read BOTH the `wf-plan.md` and the `wf-changelog.md` before starting each phase.
2.  **Auto-Correction**: If the `wf-changelog.md` shows a deviation from the original plan in a previous phase, adapt the current phase's logic to match the actual state of the code.
3.  **Verification**: After every code change, use the `wf-verify-implementation` skill. Never mark a phase as complete without successful verification.
4.  **Review Loop**: After verification, use the `wf-coderabbit-review` skill to perform an iterative CodeRabbit review cycle. If critical issues are found, loop back to step 3.
5.  **Changelog Update**: Immediately after verification and review, use the `wf-update-changelog` skill to document what was done and any deviations.

### D. Iterative Improvements & Maintenance
1.  **Jules Integration**: For large-scale refactoring or project-wide improvements, use the `wf-jules-integration` skill to orchestrate `/jules` tasks.
2.  **Tutorial Syncing**: If a core feature is changed, use the `wf-tutorial-sync` skill to update the separate tutorial repository.
3.  **Docs & README**: Always ensure that `wf-plan.md` phases include updating the `README.md` and documentation files to match new changes.

## 3. Directory & Pathing Rules

*   **Namespace**: Always default to the git user's name (`git config user.name`) in kebab-case.
*   **Pathing**: All extension-relative paths MUST use the `${extensionPath}` variable.
*   **Feature Isolation**: Never mix files from different features in the same directory. Each `NNNN-slug` directory is an atomic unit of work.

## 4. Error Handling & Recovery

*   **Missing Directories**: If a `thoughts/` directory is missing, create it automatically using the `wf-determine-feature-slug` logic.
*   **Verification Failure**: If a phase verification fails, do NOT proceed to the next phase. Backtrack to the implementation step and fix the code based on the error output.
*   **Plan/Code Mismatch**: If the plan references a file that no longer exists or has moved, use `codebase_investigator` to find the new location and update the plan checkboxes accordingly.
