---
name: wf-write-research-doc
description: Use when documenting research findings to create properly structured research documents with frontmatter, sections, and file references.
---

# Write Research Document

Create structured research documents following project conventions.

## Document Structure

Use the template from `templates/research-document.md`:

1. **Frontmatter** (YAML):
   - date, researcher, git info, topic, tags, status
   - feature_slug (e.g., "erik/0005-authentication")

2. **Research Question**:
   - Original user query verbatim

3. **Summary**:
   - High-level findings (2-3 paragraphs)

4. **Detailed Findings**:
   - Organized by component/area
   - Include file:line references

5. **Key Discoveries**:
   - Bullet list of important findings

6. **Implementation Patterns**:
   - Common patterns found

7. **References**:
   - Links to source files and related docs

## File Path and Naming

Determine feature slug first using `determine-feature-slug` skill:
- Save to: `thoughts/{namespace}/NNNN-description/research.md`

## Metadata Collection

Use `gather-project-metadata` skill for timestamps, git branch, and repo info.

## File References

Always include specific file:line references for existing code analysis.
