---
name: agentia-cicd-metadata
description: Use for Org Intelligence metadata explore, Copado metadata dependency list (including local DX --path), and local/cloud metadata index download and list.
---

<!-- Agentia managed skill file: agentia setup skills -->

Applies to both **Local Repository Flow** and **Copado Cloud Flow**.

## When not to use

- Committing or delivering metadata on a User Story: use `agentia-cicd-work` (local Git flow) or `agentia-cicd-cloud` (cloud commit / selective-commit).
- Promoted-metadata inventory, provenance, or override risk (`promoted-metadata query`): use `agentia-cicd-promoted-metadata` skill.

## References

- [references/metadata-explore.md](references/metadata-explore.md)
- [references/metadata-dependency.md](references/metadata-dependency.md)
- [references/metadata-index.md](references/metadata-index.md)

## Command errors

When a command (or matching MCP tool) fails: prefer a one-shot fix for clear local mistakes (flag syntax, typo in a just-supplied value, missing inferable required flag). Otherwise stop and tell the user the sanitized error details and concrete next actions.

