---
name: agentia-cicd-cloud
description: Use for remote Copado Story tests in either delivery workflow, and for Cloud Flow delivery from a source org (cloud set, commit-context, changes list, selective-commit, cloud commit, cloud promote). Not local quality gates or User Story CRUD.
---

<!-- Agentia managed skill file: agentia setup skills -->

## Flow ownership

**Belongs to: Copado Cloud Flow** (`workflow` lock is `cloud` or unset).

Before starting delivery, read the lock with `agentia cicd workflow get --json` (MCP `agentia_workflow_get`). Honor that value:

- `cloud` or unset → use this skill (**Copado Cloud Flow**) for delivery. User Story management (`work list|get|create|update|delete|status`, custom fields, deployment steps) still lives in `agentia-cicd-work`.
- `local` → use `cloud test` for remote Story tests. `cloud set`, `cloud changes list`, `metadata list --include-local` / MCP `includeLocal`, and cloud commit/promote/commit-context/selective-commit commands remain blocked. Use `agentia-cicd-work` for local delivery.

Do **not** call `workflow set` or `workflow unset` yourself while following a flow—only the user (or an explicit request) changes the lock. Do **not** continue a `cloud commit` with local `work publish` or `work submit`: those commands inspect and push a local Git feature branch.

## When not to use

- Local Repository Flow (`workflow` is `local`, `work set`, `work publish`, `work submit`, `work environment-sync`) or flow-agnostic User Story management (`work list|get|create|update`, custom fields, deployment steps, plus full `work test` / `work check` flag references): use `agentia-cicd-work` skill.
- Full promotion options, merge conflicts, queue, or status (`cloud promote --validate|--deploy|--ignored-metadata-json`, `promotion run|resume|status|queue`): use `agentia-cicd-promotions` skill.
- Metadata index download/refresh, dependency list, or Org Intelligence: use `agentia-cicd-metadata` skill.
- Job execution logs after `cloud commit`, `cloud test`, or `cloud promote`: use `agentia-cicd-jobs` skill.

## Direct execution

When the user gives an explicit story ID or name and a clear mutating intent (`cloud set`, `cloud commit`, `cloud test`, `cloud promote`), run that command immediately. Do not chain `auth get` or redundant `work get` first unless the story ID is missing or the task is read-only discovery.

Use this reference for `agentia cicd cloud ...` and matching MCP tools such as `agentia_cloud_set`, `agentia_cloud_commit_context_set`, `agentia_cloud_changes_list`, `agentia_cloud_commit`, `agentia_cloud_test`, and `agentia_cloud_promote`.

## Copado Cloud Flow

Use this path when Copado should retrieve metadata from a configured source environment instead of using local Git changes (and `workflow get` is `cloud` or unset):

1. **Required — set the active work context:** `agentia cicd cloud set <id> --json` (MCP `agentia_cloud_set`). This defines the current Story for the cloud path (no Git checkout). It reuses the Gateway work/set request, clears local-delivery-only keys, refreshes `lastCloudCommitContext` unless the stored snapshot already matches this Story and its source credential, writes `lastCloudChangeMarker` (ISO timestamp, scoped by `lastWorkItemId`) into `.copado/agentia/config.user.json`, and returns `deliveryFlow: "cloud"`. Each cloud set refreshes the marker to now. Do not skip this step. On success human output notes that local source changes are tracked from now (and how to list them); a gateway warning still attempts commit-context refresh when the stored snapshot does not already match. To clear the active Story and cloud change window without Git checkout, run `agentia cicd cloud set --none` (MCP `agentia_cloud_set` with `none: true`); that clears every `last*` key. `agentia cicd work set --none` also clears the same keys (and may check out base/main/master).
2. **Only when step 1 warned that commit context was missing:** fix the User Story (credential/environment/pipeline readiness as reported), then run `agentia cicd cloud commit-context set --json` (active Story only; no Id; hard-fails on error). Inspect with `agentia cicd cloud commit-context get --json` when useful. Skip this step when `cloud set` already refreshed context successfully.
3. **Implement the change in the source org:** use Salesforce CLI, VS Code, an IDE, or the Salesforce UI to create or edit metadata in the Story’s source environment. Local files may mirror those edits for reference, but cloud delivery commits from the org—not via `git commit` / `work publish`.
4. **Identify what to commit (index, org content, compare, and/or local files):** Prefer offline local discovery when local source mirrors org edits: `agentia cicd cloud changes list --json` (MCP `agentia_cloud_changes_list`) lists pending local files since `cloud set` (mtime at or after `lastCloudChangeMarker`) without a gateway call. Or add local pending changes with `agentia cicd metadata list --include-local --json` (MCP `includeLocal`), which keeps gateway `data`/counts unchanged and adds a separate `local` block. You can still mix: local Salesforce source files; `agentia cicd metadata content get ... --json`; `agentia cicd metadata content compare ... --json`; and the index via `agentia cicd metadata list --json` (pipeline/credential optional when `lastCloudCommitContext` or project defaults exist). **Prefer the local metadata index when downloaded:** run `agentia cicd metadata index download --json` once per credential (or `cloud set ... --download-index` to start background download after context refresh), then use `--index-source auto` (default) or `local` on `metadata list` / `type list` / `user list` (MCP `indexSource`). See `agentia-cicd-metadata` skill (local metadata index reference). To list metadata already committed on the Story as index-shaped rows, use `agentia cicd metadata list --source PreviouslyCommitted [--user-story-id <id>] --json` (MCP `source: PreviouslyCommitted`, optional `userStoryId`; defaults to the active work item). That path GETs committed-metadata and rejects other index filters/context flags; it is separate from `work get --committed-metadata`, which returns a slim `{action, category, name, type}` list. When the source environment has source tracking enabled, pass `--source-tracking-enriched` so newer org changes still appear from the org’s source tracker even if the Copado index is outdated. If the index still looks stale or empty (or source tracking is not available), refresh it with `agentia cicd metadata refresh run --source-credential-id <id>` (default `--refresh-mode ALL`; use `CUSTOM` with `--selected-type` for type-scoped refresh), then check `metadata refresh status` as needed and list again. Use `agentia cicd metadata type list --json` and `agentia cicd metadata user list --json` to extract types and users from that index; type-list JSON may include `companionMetaSuffix` (for example `cls-meta.xml` for ApexClass) so clients can build `<apiName>.<companionMetaSuffix>` (`Foo.cls-meta.xml`) for `metadata content get`/`compare` `--file-name` (MCP `fileName`); use `agentia cicd metadata bundle list --metadata-type ... --api-name ... --json` when you need a bundle’s internal member structure for a partial selection. Context for list/type/user/bundle resolves atomically (explicit credential/pipeline → active-Story commit context → project defaults); org Id is derived internally.
5. **Optional — local preflight and quality gates:** `agentia cicd work check --json` (experimental; automatically checks local files changed since `cloud set` when `--path`/`--members` are omitted; also checks metadata dependencies online unless `--offline`) and `agentia cicd work test --json` (project quality gates `.agentia_quality_gates.*` or `--gate lint|lwc|apex`) are allowed in Cloud Flow. Note that `--auto-add` and branch-diff lint scoping rely on `lastBaseBranch` from `work set` (`LINT_SCOPE=all` falls back to a full scan). See `agentia-cicd-work` for full flags.
6. **Only when a metadata item must be partially committed:** create/get an opaque selective-commit session with `agentia cicd cloud selective-commit create --metadata-type <type> --api-name <name> [--member-path <relative-path>] --file <content> --json` and `agentia cicd cloud selective-commit get <session-id> --json` (returns Id/hash only; `--member-path` is required for file-based bundles like Aura/LWC and omitted for non-bundle types and `DataPackageKitDefinition`; `--file` is raw edited XML, text, or JSON for Data Kit types—not a Copado session envelope). Skip this when committing whole metadata items.
7. **Cloud commit:** `agentia cicd cloud commit <story-id> ... --json`. Use the simple metadata flags for one change, or `--file`/`--stdin` for a multi-change request. Always pass `--metadata-category` (use `SFDX` for Salesforce metadata). With `--file`/`--stdin`, each change requires `c` (or `category`). The command waits for its Job Execution by default; after a timeout, follow with `agentia cicd job get` / `job log get` using `jobExecution.id` from the commit response—do not immediately submit a duplicate commit. Local change listing is relative to the latest `cloud set` marker time.
8. **Cloud promote (when explicitly approved):** `agentia cicd cloud promote <story-id> --json`; add `--deploy` only for promote-and-deploy. Creates a forward Draft promotion when none contains the story (`createdPromotion` in JSON/MCP). This is independent of local `work submit`. See `agentia-cicd-promotions` skill for full promotion flags, conflicts, and queue controls.

Cloud commit checks Story readiness and source credentials before submission. Avoid concurrent cloud commits to one Story. Treat `--recreate-feature-branch` as destructive because it can overwrite Story-branch work.

## Core Commands

| Command                              | Use For                             | Notes                                                                                                                                                                                                                                                                                                                                                         |
| ------------------------------------ | ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `cloud set ID` / `cloud set --none`  | Activate or clear Story for cloud   | No Git checkout. Set clears local-delivery-only keys, refreshes `lastCloudCommitContext` unless that snapshot already matches the Story and source credential (warns if refresh fails), writes `lastCloudChangeMarker`, returns `deliveryFlow: "cloud"`. `--none` / MCP `none: true` clears every `last*` key without Git. MCP: `agentia_cloud_set`. |
| `cloud commit-context set`           | Refresh stored cloud commit context | Active Story only (no Id). Writes `lastCloudCommitContext`. Hard-fails on error.                                                                                                                                                                                                                                                                              |
| `cloud commit-context get`           | Read stored cloud commit context    | Reads `lastCloudCommitContext` from `config.user.json`; no gateway call.                                                                                                                                                                                                                                                                                      |
| `cloud changes list`                 | Pending local files since cloud set | Offline, read-only, MCP `agentia_cloud_changes_list`. Lists local files with mtime at or after `lastCloudChangeMarker`.                                                                                                                                                                                                                                       |
| `cloud selective-commit create\|get` | Selective commit sessions           | Create with `--metadata-type`, `--api-name`, and `--file` (raw edited XML, text, or JSON for Data Kit types—not a session envelope). `--member-path` is required for file-based bundles and omitted for non-bundle types and `DataPackageKitDefinition`. MCP create paths must stay under the working directory. Get by opaque session Id. Both return only `selectiveCommitFileId` / `selectiveCommitHash`. |
| `cloud commit`                       | Copado cloud metadata commit        | Prefer `agentia cicd cloud commit`. Requires `--metadata-category` (or `c`/`category` per `--file` change); use `SFDX` for Salesforce metadata. For local Git work, use `git commit` then `work publish` (`agentia-cicd-work` skill). `cicd work commit` remains a hidden compatibility alias.                                                                |
| `cloud test`                         | Run ready Story tests remotely      | Works in either workflow. Pass `--user-story` or use the active Story from `cicd work set <id>` or `cicd cloud set <id>`. Repeat `--test-id` for a subset. Returns `testId` / `jobExecutionId`. MCP: `agentia_cloud_test` (`id`, `testIds`). |
| `cloud promote`                      | Story-centric cloud promotion run   | Auto-creates a forward Draft promotion when none contains the story. Use `--deploy` for merge and deploy. Independent of local `work submit` and `work promote`. See `agentia-cicd-promotions` skill for full flags.                                                                                                                                          |

## Cloud Operation Details

Use cloud commits when Copado should retrieve metadata itself:

```sh
agentia cicd cloud commit <story-id> --message "Commit AccountService" --metadata-name AccountService --metadata-type ApexClass --metadata-category SFDX --json
agentia cicd cloud commit <story-id> --file commit-request.json --json
```

`--metadata-category` is required on simple flag input (one component only). Each `--file`/`--stdin` change requires `c` (or `category`). For Salesforce metadata, use `SFDX`. Without `c:SFDX`, Copado deploy logs can report "Salesforce changes not found."

`--file` / `--stdin` JSON request attributes:

| Field                                                  | Required                      | Notes                                                  |
| ------------------------------------------------------ | ----------------------------- | ------------------------------------------------------ |
| `message`                                              | yes\*                         | Commit message (`*` unless also passed as `--message`) |
| `changes`                                              | yes                           | Array of change objects (below)                        |
| `userStoryId` / `user_story_id`                        | no                            | Defaults to positional Id or active work item          |
| `baseBranch` / `base_branch`                           | no                            | Base branch included in the request                    |
| `executeCommit` / `execute_commit`                     | no                            | Default `true`; run the Copado commit job              |
| `commitId` / `commit_id`                               | when `executeCommit` is false | Existing local Git commit to register                  |
| `recreateFeatureBranch` / `recreate_feature_branch`    | no                            | Default `false`                                        |
| `dataTemplateSyncConfig` / `data_template_sync_config` | no                            | Data-template sync payload when applicable             |

Each `changes[]` entry (short alias or long name):

| Field                        | Required                    | Notes                                                         |
| ---------------------------- | --------------------------- | ------------------------------------------------------------- |
| `a` / `action`               | yes                         | `Add`, `Delete`, `RetrieveOnly`, `SelectiveCommit`, or `Full` |
| `n` / `name`                 | yes                         | Metadata API name / full name                                 |
| `t` / `type`                 | yes                         | Metadata type (for example `ApexClass`)                       |
| `c` / `category`             | yes                         | Use `SFDX` for Salesforce metadata                            |
| `m` / `message`              | no                          | Per-change message                                            |
| `j` / `rawJson` / `raw_json` | no                          | Optional raw metadata JSON for the change                     |
| `selections`                 | for SelectiveCommit file bundles | Relative member paths inside Aura/LWC-style bundles. Not used for `DataPackageKitDefinition`: a bare `Add`/`Full` kit is auto-expanded with its component rows; supplying any component of the kit commits only the supplied changes. |

Example single-component request:

```json
{
  "message": "Commit AccountService",
  "changes": [{"a": "Add", "c": "SFDX", "n": "AccountService", "t": "ApexClass"}]
}
```

Example multi-component `commit-request.json`:

```json
{
  "message": "Account service and trigger",
  "changes": [
    {"a": "Add", "c": "SFDX", "n": "AccountService", "t": "ApexClass"},
    {"a": "Add", "c": "SFDX", "n": "AccountTrigger", "t": "ApexTrigger"}
  ]
}
```

### Data Kits (`DataPackageKitDefinition`)

- **Inspect kit members:** `agentia cicd metadata bundle list --metadata-type datapackagekitdefinition --api-name <kit> --json` returns type-scoped leaf paths (`<kit>/<type>/<name>`) so components of different types with the same name do not collide. Read kit JSON or individual components with `metadata content get` / `compare` without `--file-name`.
- **Commit a kit:** a bare `Add` or `Full` change for `DataPackageKitDefinition` in `cloud commit` (CLI or MCP) automatically expands all kit components as `Add` rows (deduplicated across bare kits). When the request already includes one or more of that kit's components (case-insensitive match by type + name), the kit is not expanded and only the supplied changes are committed. `Delete` and `RetrieveOnly` kit changes are not auto-expanded.
- **Selective commit:** `cloud selective-commit create` omits `--member-path` for `DataPackageKitDefinition` and accepts JSON payloads for `DataPackageKitDefinition`, `DataPackageKitObject`, and `DataKitObjectTemplate`. `selections[]` is not used for Data Kits.

For cloud promotion from a User Story:

```sh
agentia cicd cloud promote <story-id> --json
agentia cicd cloud promote <story-id> --deploy --json
```

When no Promotion contains the story, `cloud promote` and MCP `agentia_cloud_promote` create one automatically before running.

Cloud commit and promotion wait for Job Executions by default and return nonzero on failed or timed-out jobs while preserving diagnostic IDs. If a Promotion reaches Merge Conflict, resolve it and resume the original execution; do not start a replacement run (see `agentia-cicd-promotions` skill).

## Gotchas

- Cloud Flow does not use local Git branches for delivery: never follow `cloud commit` with `work publish` or `work submit`.
- `cloud promote` is not the next step after a local Git commit; local delivery uses `work publish` and `work submit` (`agentia-cicd-work` skill).
- Avoid concurrent cloud commits to the same User Story.
- Treat `--recreate-feature-branch` as destructive because it can overwrite Story-branch work.
- After a `cloud commit` timeout, inspect `jobExecution.id` with `agentia cicd job get` / `job log get` (`agentia-cicd-jobs` skill) instead of submitting a duplicate commit.
