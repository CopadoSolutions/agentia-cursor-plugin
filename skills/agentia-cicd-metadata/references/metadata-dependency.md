<!-- Agentia managed skill file: agentia setup skills -->

# Copado Metadata Dependency List

Use `agentia cicd metadata dependency list` (MCP `agentia_metadata_dependency_list`)
for the **Copado CICD dependency graph** against pipeline/org context—not Org
Intelligence `find_references` (org Metadata API references).

Prefer this when the caller has local Salesforce DX source paths (for example
IDEX) or already knows metadata type/name and needs uses / dependants from
Copado.

## Choose An Input Mode

Use **only one**:

| Mode | When |
| --- | --- |
| `--path` / MCP `path` | Local DX file path(s). Resolves type/name via existing SDR helpers. |
| `--metadata-name` + `--metadata-type` | Explicit selection. |
| `--from-changes` | Committed branch diff + staged index (not unstaged). |
| `--file` / `--stdin` | Full JSON dependency request body. |

Do not invent a second path mapper—`--path` reuses the same resolvers as
`--from-changes`. Unresolvable paths fail with a clear error and do not call
the gateway.

```sh
agentia cicd metadata dependency list \
  --path force-app/main/default/classes/MyClass.cls \
  --target-org-id <id> \
  --retrieve-mode all \
  --json
```

MCP accepts `path` as a string or string array. Mutually exclusive with
`metadataName` / `metadataType`.

## Context Defaults

When omitted, these resolve from the **active work item**, then **project
defaults**:

- `--pipeline-id` / `pipelineId`
- `--source-credential-id` / `sourceCredentialId`
- `--source-org-id` / `sourceOrgId`
- `--platform-experience` / `platformExperience` (from story `platform`, else
  `sfdx`). For `--file` / `--stdin`, set optional top-level
  `platformExperience` (or `platform_experience`); when omitted, uses the
  active work item platform, then `sfdx`. Do not put platform under
  `headers`—that shape is rejected. Every dependency gateway call sends the
  value as the `platform-experience` header (never in the request body).

`--target-org-id` / `targetOrgId` is **never** inferred—pass it when compare
status is needed.

Explicit flags always win.

## Local Content (Undeployed Edits)

By default the gateway analyses the **deployed** source environment. Add
`--use-local-content` (MCP `useLocalContent`, requires `path`) with `--path` or
`--from-changes` to analyse outgoing dependencies from the **working-tree bytes**
of your local files instead (unstaged edits included).

- Applied to every type the gateway parses from file content (for example
  `Profile`, `PermissionSet`, `Flow`, `FlexiPage`, `Layout`, `QuickAction`,
  `LightningComponentBundle` with its `.js` and `.html`, and Data 360 types). For
  types the Dependency API also covers, local results are added to the
  environment result. `ApexClass`, `ApexTrigger` and Agentforce types are still
  checked against the source environment; the output lists them under
  `localContent.notApplied` so nobody assumes undeployed Apex was scanned. Types
  the gateway cannot parse are ignored with a warning.
- Reverse `uses` (what depends on the component) always come from the
  environment, not local files.
- Limits: 256 KiB per selection, 1 MiB per request. Files outside the working
  directory (including symlinks) and missing files are skipped, not sent.
- File bytes are never printed, logged, or returned. `--file` / `--stdin`
  requests never carry content.

```sh
agentia cicd metadata dependency list --from-changes --use-local-content --target-org-id <id> --json
```

## Inconclusive Checks

When a target org is passed, a dependency the target cannot be checked for is
`UNKNOWN`, not `MISSING`. This happens when the target metadata index is
unavailable, unindexed, or truncated, or when the destination has no default
credential. Never report "no missing dependencies" while `targetIndexStatus` is
`unavailable` or `truncated`, or while `warnings` / `message` explain a partial
result (for example a gateway timeout). Refresh the target index and rerun.

## Output

- **`--json` / MCP:** gateway `DependencyResult` (including enriched
  `localPaths` for `--path` / `--from-changes` when resolvable), plus
  `targetIndexStatus` (`available`, `unavailable`, `truncated`; absent without a
  target), `warnings`, `message`, and `localContent` when
  `--use-local-content` is set.
- **Human table columns:** `PARENT` (evaluated metadata), `RELATION`
  (`used by` from `u`, `dependant` from `d`), `NAME`, `TYPE`, and `STATUS`
  from gateway `s`. The STATUS column is omitted when `s` is absent (typical
  without a target org).

## Vs Org Intelligence

| Need | Command |
| --- | --- |
| Org Metadata API references | `cicd metadata explore --action find_references` |
| Copado dependency graph (pipeline/org compare) | `cicd metadata dependency list` |
| Local DX path → dependency graph | `cicd metadata dependency list --path …` |
