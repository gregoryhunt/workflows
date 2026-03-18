---
name: wf-write-plan-doc
description: Use when creating implementation plans to generate properly structured plans with phases, success criteria, and project references.
---

# Write Plan Document

Create structured implementation plans following project conventions.

## Document Structure

Use the template from `templates/plan-document.md`:

1. **Overview** - Brief description
2. **Current State Analysis** - What exists now
3. **Desired End State** - Specification and verification
4. **What We're NOT Doing** - Explicit out-of-scope items
5. **Implementation Approach** - High-level strategy
6. **Project References** - Links to commands.md and testing.md
7. **Phases** - Detailed implementation steps
8. **Changelog** - Implementation tracking (created during implementation)
9. **Testing Strategy** - Unit, integration, manual
10. **References** - Links to tickets, research

## File Path and Naming

Determine feature slug first using `determine-feature-slug` skill:
- Save to: `thoughts/{namespace}/NNNN-description/plan.md`

## Phase Structure

Each phase must include:
**Overview** - What this phase accomplishes
**Changes Required** - Specific files and code changes
**Success Criteria** - Split into **Automated Verification** (shell commands) and **Manual Verification** (human testing).

## Milestone Structure

Group 2-4 related phases into testable milestones:
```markdown
## Milestone N: {Name}
**Goal**: {What user gets}
**Testable**: {How to verify it works}

### Phase N.1: {Technical step}
```

## Success Criteria Guidelines

**Automated**:
```markdown
- [ ] Tests pass: `npm test`
- [ ] Linting passes: `npm run lint`
```

## Project References

Always reference these documents if they exist:
- `thoughts/notes/commands.md`
- `thoughts/notes/testing.md`

## No Open Questions

Plans must be complete and actionable. Resolve all questions before finalizing the plan.
