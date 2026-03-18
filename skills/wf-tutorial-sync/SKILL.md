---
name: wf-tutorial-sync
description: Ensure the separate tutorial repository is synchronized with the main repository's changes.
---

# Tutorial Synchronization

This skill maintains the `weavster-dev/weavster-tutorials` repo when core features or docs change in `weavster-dev/weavster`.

## 1. Trigger Identification
- If a phase in `plan.md` modifies a public API or a major configuration setting.
- If a new feature is added that needs a corresponding tutorial.

## 2. Sync Workflow
- Use `browser_agent` to read the current tutorial content in the other repository.
- Identify discrepancies between the latest core version and the tutorial code.
- Generate a plan for the tutorial update in a separate `thoughts/` directory (e.g., `thoughts/erik/0010-tutorial-sync`).

## 3. Implementation
- Clone/Open the tutorial repository: `/Users/greghunt/code/weavster-dev/weavster-tutorials`.
- Apply updates to match the core repo's logic and patterns.
- Ensure all example code in the tutorial repo actually runs.

## 4. Documentation Validation
- Use `test-writer` to generate unit tests for the *tutorial examples* to ensure they don't break as the core library evolves.
