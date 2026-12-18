---
name: agentia-cicd-pipelines
description: Use for Copado pipelines, stages, automations, quality gates, system properties, extension configurations, environment connections, Slack pipeline notification subscriptions, and pipeline governance-rules get/set YAML.
---

<!-- Agentia managed skill file: agentia setup skills -->

## When not to use

- User story delivery: use `agentia-cicd-work` (local flow) or `agentia-cicd-cloud` (cloud flow) skill.

## References

- [references/pipelines.md](references/pipelines.md)
- [references/governance-rules-config.md](references/governance-rules-config.md) — CLI get/set usage (Copado Admin for set), YAML/JSON field schema, examples
- [references/notifications.md](references/notifications.md)

## Command errors

When a command (or matching MCP tool) fails: prefer a one-shot fix for clear local mistakes (flag syntax, typo in a just-supplied value, missing inferable required flag). Otherwise stop and tell the user the sanitized error details and concrete next actions.

