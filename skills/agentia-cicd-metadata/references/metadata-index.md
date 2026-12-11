<!-- Agentia managed skill file: agentia setup skills -->

# Local metadata index

Copado can expose metadata index **snapshots** (SQLite) per source credential. Agentia downloads them into the project at `.copado/agentia/metadata-index/<credentialId>.sqlite` so list/type/user discovery can run **offline** and faster when a copy exists.

**Experimental:** `metadata index download`, `metadata index local status|clear`, `--index-source` when the local snapshot is used, and `cloud set --download-index` emit an experimental warning (human stderr and JSON/MCP `warnings`). Prefer treating the contract as unstable.

## When to use

- Prefer **local** discovery during Copado Cloud Flow when commit context or project defaults resolve a source credential and a snapshot is already downloaded (or `auto` can fall back to the gateway).
- Use **remote** (`--index-source remote` / MCP `indexSource: "remote"`) when you must always hit the live gateway POST index or when local snapshots are disabled on the org (gateway category **MDT-016** stays remote-only).
- Server-side index **refresh** is still `cicd metadata refresh run` / MCP `agentia_metadata_refresh_run`; download only copies existing snapshots.
- **Local index management is CLI-only** (`download` / `local status` / `local clear`). MCP does not expose those tools—use the shell/CLI (or `cloud set --download-index`) to bootstrap or clear the cache. Agents still consume the local copy through list/type/user with `indexSource`.

## Commands and MCP

| Task | CLI | MCP |
| --- | --- | --- |
| Download or refresh local copy | `cicd metadata index download` | *(CLI only)* |
| Inspect local path, size, variants, last download outcome, staleness | `cicd metadata index local status` | *(CLI only)* |
| Remove local SQLite file(s) | `cicd metadata index local clear` | *(CLI only)* |
| Search index | `cicd metadata list` | `agentia_metadata_list` |
| List types / users | `cicd metadata type list` / `user list` | `agentia_metadata_type_list` / `agentia_metadata_user_list` |

List/type/user JSON results include `indexSource` (`local`|`remote`) and `durationMs` (includes context resolution, so it matches wall-clock wait). Local answers do not call the CICD gateway for org Id lookup; `sourceOrgId` may be omitted on local results until remote work needs it. Explicit `--source-credential-id` on `local status` / `local clear` / `index download` skips org resolution entirely.

Type/user/list accept `--module-type vlocity` / MCP `moduleType: "vlocity"`. That includes the vlocity snapshot on top of Salesforce/standard when both are present; without the flag, Vlocity is excluded. Type-list items use bare `name` plus optional `category` (e.g. `name: DataRaptor`, `category: Vlocity`); Salesforce types omit `category`. Filter with `--metadata-types` / MCP `metadataTypes` using bare Salesforce names (`ApexClass`) or `Category:Type` for modules (`Vlocity:DataRaptor`). Legacy `Name (Category)` filter tokens are rejected. If only the vlocity snapshot is downloaded, `--module-type vlocity` returns vlocity-only (still valid). If the requested vlocity snapshot is missing, `auto` falls back to the gateway and `local` errors (`metadata index download --variant vlocity`).

### Download flags

- `--source-credential-id` — optional; resolves from active Story `lastCloudCommitContext` or project defaults when omitted.
- `--variant standard|vlocity|deleted` — download one variant only.
- `--force` — re-download even when fingerprints match.
- `--max-size-mb` — skip download when remote size exceeds the limit (local files unchanged).
- `--background` — detached worker; CLI returns immediately.

### Local status

- Shows local file state only (not the remote gateway index catalog).
- Includes `lastDownload` (success / skipped / redacted error), including outcomes from background `--download-index` / `--background` downloads.
- `--check-remote` — compare local fingerprints with gateway; stale copies suggest re-download.

### Local clear

- `--source-credential-id <id>` **or** `--all` (mutually exclusive). Clears **local** files only.
- Requires confirmation: interactive prompt or CLI `--yes` / `-y`.

## Index source mode (`--index-source` / MCP `indexSource`)

| Value | Behavior |
| --- | --- |
| `auto` (default) | Use local SQLite when present; otherwise gateway. |
| `local` | Require local copy; error if missing (suggests `metadata index download`). |
| `remote` | Always gateway for list/type/user (not valid with `metadata list --source PreviouslyCommitted`). |

When source tracking enrichment is enabled (default derives from cloud commit context; `--source-tracking-enriched` / MCP `sourceTrackingEnriched`), local list/type/user results can merge **SourceMember** changes since the snapshot `lastRefreshed` timestamps.

Local `metadata type list` items include `companionMetaSuffix` when applicable (same as remote), for example `cls-meta.xml` for ApexClass.

### Users and `--modified-by`

`metadata user list` / MCP `agentia_metadata_user_list` returns `{id, name}` (local index sets `id` equal to `name`). Pass the **`name`** value to `metadata list --modified-by` (MCP `modifiedBy`). Do not treat `id` as a Salesforce user Id for filtering.

## Cloud set

`cicd cloud set <story> --download-index` (after successful commit-context refresh) starts the same background download for the Story source credential so the next `auto` list/type/user calls can use the local index. Inspect failures with `cicd metadata index local status`.

## Storage and errors

- Path: `.copado/agentia/metadata-index/` (gitignored); one SQLite file per credential Id; last-download outcome sidecar `<credentialId>.last-download.json`.
- Disabled snapshots (**MDT-016**) / missing local copy with `--index-source local`: JSON/MCP `error.code` is **`SNAPSHOT_UNAVAILABLE`** (exit 2). Stay on remote index or run `metadata index download` / server refresh first.
- Busy gateway (**MDT-018** / 429 after retries): download JSON `error.code` is **`INDEX_GATEWAY_BUSY`** — retry shortly or use `--background`.
- Contended download lock timeout: JSON `error.code` is **`INDEX_LOCK_TIMEOUT`**. A cancelled or crashed download no longer leaves a live lock; dead-pid locks are taken over immediately and orphaned `.building` markers do not keep `local status` as downloading.
- Too large (**MDT-017**), gateway timeout (**MDT-020**): follow CLI error text; adjust `--max-size-mb` or retry.
