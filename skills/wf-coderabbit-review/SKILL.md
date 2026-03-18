---
name: wf-coderabbit-review
description: Execute an iterative CodeRabbit review cycle to ensure high-quality code reviews after implementation.
---

# CodeRabbit Review Cycle

Use this skill after a `/implement` phase is complete to perform an iterative CodeRabbit review.

## 1. Goal
- Ensure that the implemented code meets quality standards, follows best practices, and doesn't introduce regressions.

## 2. Review Workflow
- **Run the review**: Execute the `coderabbit` CLI command (e.g., `coderabbit --prompt-only -t uncommitted`).
- **Poll for results**: Wait for the CodeRabbit analysis to complete.
- **Filter for critical fixes**: Identify any "Critical" or "Recommended" suggestions.

## 3. Iteration
- For each critical issue found:
  - Generate a new plan to address the issue.
  - Implement the fix.
  - Re-run the CodeRabbit review to verify.
- Repeat the loop up to 3 times to ensure code quality.

## 4. Final Verification
- Once CodeRabbit gives a "Clean" report, move on to the next phase in the `plan.md`.
