---
name: agentia-cicd-functions-templates
description: Use for Copado Functions (upsert, remote/local run), Job Templates (cicd template), and experimental git-hosted CICD extensions. Not JobExecution (cicd job) or Release Data Templates.
---

<!-- Agentia managed skill file: agentia setup skills -->

## When not to use

- Job execution monitoring: use `agentia-cicd-jobs` skill.
- Release data templates: use `agentia-cicd-data` skill.

## References

- [references/functions.md](references/functions.md)
- [references/templates.md](references/templates.md)
- [references/extensions.md](references/extensions.md)

## Command errors

When a command (or matching MCP tool) fails: prefer a one-shot fix for clear local mistakes (flag syntax, typo in a just-supplied value, missing inferable required flag). Otherwise stop and tell the user the sanitized error details and concrete next actions.

