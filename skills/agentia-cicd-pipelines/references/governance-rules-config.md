<!-- Agentia managed skill file: agentia setup skills -->

# Pipeline Governance Rules — YAML config format

Document shape for `agentia cicd pipeline governance-rules get|set` (`--yaml` / `--json`).
Product UI: [Pipeline Governance Rules](https://docs.copado.com/articles/#!copado-pipelines-publication/pipeline-governance-rules/).

## CLI usage

**Requires Copado Admin.** Only users with the Copado Admin license can create, update, or delete rules via `set` (or the UI). Other users can still `get` / view rules.

| Command | Purpose |
| --- | --- |
| `agentia cicd pipeline governance-rules get` | Download the merged global governance rules document |
| `agentia cicd pipeline governance-rules set` | Write the full rules document from a YAML or JSON file |

### Flags

| Flag | `get` | `set` |
| --- | --- | --- |
| `--yaml` | Write YAML to stdout | — |
| `--yaml=<file>` | Write YAML to a file | Read YAML from a file (required unless `--json`) |
| `--json` | Write JSON to stdout | — |
| `--json=<file>` | Write JSON to a file | Read JSON from a file (required unless `--yaml`) |

`get` with neither flag prints a human summary table. `set` requires exactly one of `--yaml=<file>` or `--json=<file>`.

### Get and set example

```sh
# 1. Download current rules (any authenticated user can get)
agentia cicd pipeline governance-rules get --yaml=governance-rules.yaml

# 2. Edit governance-rules.yaml
#    - Keep `id` on rules you want to update or retain
#    - Omit `id` on new rules (set assigns UUIDs)
#    - Delete entries you want removed
#    - Field schema: see sections below

# 3. Apply the file (Copado Admin only)
agentia cicd pipeline governance-rules set --yaml=governance-rules.yaml
```

`set` writes the full document: it creates, updates, and deletes so the stored rules match the file. After sync it rewrites the file with stored rule ids.

Stdout variants:

```sh
agentia cicd pipeline governance-rules get --yaml
agentia cicd pipeline governance-rules get --json=governance-rules.json
agentia cicd pipeline governance-rules set --json=governance-rules.json
```

## Document

```yaml
rules:
  - <rule>
  - <rule>
```

Root is always `rules:` — a list of rule objects.

## Per-rule fields

| Field | Type | Required | Allowed / meaning |
| --- | --- | --- | --- |
| `id` | string (UUID) | no on create; keep on edit | Stable rule id. Omit for new rules (`set` assigns one). Keep existing ids or the rule is recreated. |
| `name` | string | yes | Display name (non-blank). |
| `isActive` | boolean | yes | `true` / `false`. Inactive rules are stored but ignored at evaluation. |
| `ruleEffect` | string | yes | `Allow` \| `Deny` |
| `type` | string | yes | `Metadata` \| `Environment` \| `QualityGateBypass` |
| `targetAction` | string | yes | Depends on `type` (see below). One action per rule. |
| `targetValues` | list of strings, or `null` | depends | Depends on `type` (see below). |
| `pipelines` | list of strings | yes | Pipeline **names** (or Salesforce Ids). `[]` = all pipelines. Named values = those pipelines only. |
| `applyToAllUsers` | boolean | yes | Subject scope. Exactly one of: all users, one user, or one persona. |
| `userId` | string \| `null` | when subject is a user | Salesforce User Id (15/18). Must be `null` if `applyToAllUsers: true` or a persona is set. |
| `personaDefinitionId` | string \| `null` | when subject is a persona | Persona definition Id. Must be `null` if `applyToAllUsers: true` or a user is set. |

`ruleEffect`, `type`, and `targetAction` are case-sensitive (`Deny` not `deny`; typos or other casings are treated as `Allow`). Always set `ruleEffect`, `isActive`, and `applyToAllUsers` explicitly—omitted fields default silently (`ruleEffect` → Allow, `isActive` → true, `applyToAllUsers` → false). After `set`, re-read the file (or run `get`) to confirm stored values.

**Subject (exactly one):**

- All users: `applyToAllUsers: true`, `userId: null`, `personaDefinitionId: null`
- One user: `applyToAllUsers: false`, `userId: <id>`, `personaDefinitionId: null`
- One persona: `applyToAllUsers: false`, `userId: null`, `personaDefinitionId: <id>`

## `type` + `targetAction` + `targetValues`

### `Metadata` (Commit)

| `targetAction` | UI label |
| --- | --- |
| `Commit_Full` | Full |
| `Commit_Delete` | Delete |
| `Commit_Selective` | Selective / Add (Selective) |
| `Commit_Retrieve_Only` | Retrieve only |
| `Commit_AddWithSystemPermissions` | Add with system permissions |

`targetValues`:

- Metadata type API names, e.g. `[Profile, PermissionSet]`
- `null` = **all metadata types**
- Types must be compatible with the chosen operation (gateway rejects unsupported pairs)

### `Environment` (Deployment)

| `targetAction` | Meaning |
| --- | --- |
| `Validate` | Validation promotion |
| `Deploy` | Deployment promotion |
| `Commit` | Environment-scoped commit gate |

`targetValues`:

- **Required**, non-empty
- Environment **names** in YAML (CLI resolves to Ids); Ids also accepted

### `QualityGateBypass`

| `targetAction` |
| --- |
| `Bypass_Request` |
| `Bypass_Approve` |

`targetValues`: environment names/Ids (same resolution as Environment rules).

## Constraints

- One operation per rule; multiple operations → multiple rules.
- Prefer Deny-for-all + Allow-for-persona/user overrides.
- Same scope + action + overlapping `targetValues` with opposite effects → conflict; same effect → duplicate.
- YAML `pipelines` / Environment `targetValues` use unique names when possible; users/personas stay as Ids.

## Example

```yaml
rules:
  - applyToAllUsers: true
    id: cc7315c1-f62a-4bbb-9b95-8a3a0471d592
    isActive: true
    name: Only the Release Manager can deploy to PROD
    personaDefinitionId: null
    pipelines: []
    ruleEffect: Deny
    targetAction: Deploy
    targetValues:
      - Production
    type: Environment
    userId: null
  - applyToAllUsers: false
    id: de576448-02dd-4fa5-a19a-852df32f9427
    isActive: true
    name: Only the Release Manager can deploy to PROD (Allow)
    personaDefinitionId: a17i800000bCbjXAAS
    pipelines: []
    ruleEffect: Allow
    targetAction: Deploy
    targetValues:
      - Production
    type: Environment
    userId: null
  - applyToAllUsers: true
    id: 88d38398-fd1b-4eef-af76-9745f6f235e8
    isActive: true
    name: Do not commit full Profiles, only selective permissions
    personaDefinitionId: null
    pipelines:
      - Dreamhouse Pipeline
    ruleEffect: Deny
    targetAction: Commit_Full
    targetValues:
      - Profile
    type: Metadata
    userId: null
```
