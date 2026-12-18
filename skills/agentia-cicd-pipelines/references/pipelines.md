<!-- Agentia managed skill file: agentia setup skills -->

# CICD Pipelines Reference

Use this reference for `agentia cicd pipeline ...`, `agentia cicd pipeline automation ...`, `agentia cicd pipeline quality-gate ...`, `agentia cicd pipeline connection ...`, `agentia cicd pipeline stage-connection ...`, `agentia cicd stage ...`, and `agentia cicd extension-configuration ...`.

Pipeline connections, stage connections, stages, automation rules, quality gates, and extension configurations are related but distinct. Read the target object before mutating it. These pipeline quality gates are not local `cicd work test` quality gates.

## Pipeline Commands

| Command | Use For | Notes |
| --- | --- | --- |
| `pipeline list` | Find pipelines | Filter by `--active`, `--name`, `--platform`, cursor, and page size. |
| `pipeline get ID` | Inspect one pipeline | Returns describe-style details, including embedded connections. JSON may also include redesigned `automations` / `qualityGates` rule aggregates (one quality-gate entry per condition row). |
| `pipeline create NAME` | Create a pipeline | Common flags: `--platform`, `--main-branch`, `--git-repository-id`. |
| `pipeline update ID` | Sparse pipeline changes | Set `--name`, branch, repository, or conflict strategy fields. Pass `""` (or `null` in MCP) to clear non-mandatory fields (`mainBranch`, `gitRepositoryId`, `calculateBasedOn`); `name` and `platform` are mandatory. |
| `pipeline open ID` | Open in browser | CLI-only navigation helper. |
| `pipeline governance-rules get` | Download global governance rules | `--yaml` / `--json` write the document to stdout; `--yaml=file` / `--json=file` write a file. Environment `targetValues` and `pipelines` use unique names (Ids kept when names collide). Users/personas stay as Ids. Any authenticated user may get. CLI + field schema: [governance-rules-config.md](governance-rules-config.md). |
| `pipeline governance-rules set` | Write the full global governance rules document | **Requires Copado Admin.** Exactly one of `--yaml=file` or `--json=file`. Rejects duplicate rule ids. Missing ids get a UUID written back; after sync the file is refreshed with stored ids. Syncs via per-rule create/update/delete. Resolves environment/pipeline names to Ids. CLI + field schema: [governance-rules-config.md](governance-rules-config.md). |

Example:

```sh
agentia cicd pipeline list --platform SFDX --active --json
agentia cicd pipeline get <pipeline-id> --json
```

## System Properties

The current gateway list path resolves properties only when both a pipeline and one or more API names are supplied. Use those filters before update because update must first recover and merge the complete required property body.

| Command | Use For | Notes |
| --- | --- | --- |
| `system-property list --pipeline <id> --api-name <name>` | Find pipeline properties | Repeat `--api-name`; sensitive values are omitted by the gateway or displayed as `********`. |
| `system-property create --name <name> --api-name <api-name> --value <value>` | Create a property | Optional global, pipeline, environment, and user scope flags are sent as supplied. |
| `system-property update --id <id-or-uid> --pipeline <id> --api-name <current-name>` | Change a property | Id/uid lookup requires the current API name; an API-name identifier can use `--api-name` as its new name. Unspecified required fields are preserved. |
| `system-property delete --id <id-or-uid> --yes` | Delete a property | Destructive; confirm before using `--yes`. |

For sensitive values, prefer `--value-stdin` so the value does not enter shell history; it removes one trailing LF or CRLF produced by common shell input. Update warns for every inline `--value` because the existing property may be sensitive. Sensitive values stay masked in human, JSON, MCP, debug, and error output.

MCP: `agentia_system_property_list`, `agentia_system_property_create`, `agentia_system_property_update`, `agentia_system_property_delete`.

## Pipeline governance rules get / set

**`set` requires Copado Admin.** View/get does not.

```sh
agentia cicd pipeline governance-rules get --yaml=governance-rules.yaml
# edit file: keep ids to retain/update; omit id on new rules; delete entries to remove
agentia cicd pipeline governance-rules set --yaml=governance-rules.yaml
```

`set` writes the full document (create/update/delete to match the file), then rewrites the file with stored ids. Full flags, YAML field schema, and examples: [governance-rules-config.md](governance-rules-config.md).

## Automation Rules

| Command | Use For | Notes |
| --- | --- | --- |
| `pipeline automation list --pipeline-id <id>` | List automation rules | Filters: `--active`, `--name`, `--source-action`, `--execution-time`, `--include-system-generated`. |
| `pipeline automation get ID --pipeline-id <id>` | Inspect one rule | Accepts Id or name. |
| `pipeline automation create --pipeline-id <id> ...` | Create an inactive rule | Scopes: `promotion`, `backPromotion`, `environmentSyncBackPromotion`, `advanced`. Requires stage/environment targets; Scheduled needs `--cron-expression`. Optional `--filter-criteria` is a user-story filter: builder `{mode,logic,conditions[]}` or custom `{mode:"custom",whereCondition}`. |
| `pipeline automation update ID --pipeline-id <id> ...` | Sparse update | Scope is immutable after create. |
| `pipeline automation activate\|deactivate ID --pipeline-id <id>` | Lifecycle | Salesforce Id only (not name). Requires Copado Deployer ≥ 27.46. |
| `pipeline automation delete ID --pipeline-id <id> --yes` | Delete | Confirmation required for headless/JSON. |
| `pipeline automation open ID` | Open in browser | Salesforce Id only. |

## Quality Gates

| Command | Use For | Notes |
| --- | --- | --- |
| `pipeline quality-gate list --pipeline-id <id>` | List quality gates | Filters: `--name`, `--tool`. |
| `pipeline quality-gate get ID --pipeline-id <id>` | Inspect one gate | Aggregate may include multiple conditions. |
| `pipeline quality-gate create --pipeline-id <id> ...` | Create inactive gates | Requires an active `--extension-configuration-id` and targeting (`--entire-pipeline` or stage/environment Ids). Optional `--filter-criteria` is a metadata-change filter (`Name`/`Type`/`Directory` conditions + numbered `logic`). Create may return an array. |
| `pipeline quality-gate update ID --pipeline-id <id> ...` | Sparse update | Gate must be inactive; update uses singular `--stage-id` / `--environment-id`. |
| `pipeline quality-gate activate\|deactivate ID --pipeline-id <id>` | Lifecycle | Salesforce Id only. |
| `pipeline quality-gate delete ID --pipeline-id <id> --yes` | Delete inactive gate | Confirmation required for headless/JSON. |
| `pipeline quality-gate open ID` | Open in browser | Salesforce Id only. |

## Extension Configurations

| Command | Use For | Notes |
| --- | --- | --- |
| `extension-configuration list` | Discover configs | Filters: `--name`, `--tool`, `--test-type`, `--active`. |
| `extension-configuration get ID` | Inspect one config | Accepts Id or name. |
| `extension-configuration open ID` | Open in browser | Salesforce Id only. Create/update/activate are not exposed (gateway lifecycle currently unavailable). |

## Environment Connections

Pipeline connections define source-to-destination environment promotion edges.

| Command | Use For |
| --- | --- |
| `pipeline connection list --pipeline-id <id>` | List environment edges in a pipeline. |
| `pipeline connection create --pipeline-id <id> ...` | Create one edge or pass a JSON file for bulk creation. |
| `pipeline connection update --pipeline-id <id> ...` | Update one edge or pass a JSON file for bulk update. |
| `pipeline connection delete --pipeline-id <id> ... --yes` | Delete one or more edges. |
| `pipeline connection open ID` | Open one connection in the browser. |

Single-create example:

```sh
agentia cicd pipeline connection create --pipeline-id <pipeline-id> --source-environment-id <dev-id> --destination-environment-id <uat-id> --branch main --json
```

## Stages And Stage Connections

Stages are reusable stage records. Stage connections order those stages inside a pipeline.

| Command | Use For |
| --- | --- |
| `stage list|get|create|update|delete|open` | Manage stage records. |
| `pipeline stage-connection list --pipeline-id <id>` | Read ordered stages for a pipeline. |
| `pipeline stage-connection create --pipeline-id <id> --stage-id <id>` | Add a stage to a pipeline chain. |
| `pipeline stage-connection update ID --pipeline-id <id>` | Rewire the next stage connection. |
| `pipeline stage-connection delete ID --pipeline-id <id> --yes` | Remove a stage connection. |
| `pipeline stage-connection open ID` | Open the stage connection in a browser. |

## Gotchas

- `pipeline connection` is an environment promotion edge.
- `pipeline stage-connection` is the ordered stage chain inside a pipeline.
- `cicd stage` manages stage records that can be referenced by stage connections.
- Pipeline `quality-gate` commands manage Copado pipeline quality gates. Local script gates remain under `cicd work test`.
- Activate/deactivate and open require Salesforce Ids, not names.
- Delete commands prompt in interactive mode. Use `--yes` only when the user already confirmed the destructive action.
- Repository setup is a neighboring domain: pipelines can reference `--git-repository-id`, but repository lifecycle commands are under `agentia cicd repository`.
- Pipeline governance rules: always `get` to a file, edit (new rules omit `id`), then `set` that file. Do not invent ids for existing rules or drop ids you intend to keep.
