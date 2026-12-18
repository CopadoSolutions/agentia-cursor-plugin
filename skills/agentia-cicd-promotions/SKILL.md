---
name: agentia-cicd-promotions
description: Use for Copado promotions (cloud promote, promotion run/resume, status, queue, merge conflicts, ignored metadata, work submit --done, experimental work promote). Not promotion-metadata analytics.
---

<!-- Agentia managed skill file: agentia setup skills -->

## When not to use

- Promoted-metadata dataset inventory, provenance, or override-risk analysis: use `agentia-cicd-promoted-metadata` skill.
- Story setup, publish, or submit without promoting: use `agentia-cicd-work` skill.

## Direct execution

When the user supplies a story ID, a promotion ID or name, or clear promote/deploy/resume intent, run the matching command (`cloud promote`, `promotion run`, `work submit --done`) immediately. Do not chain `auth get`, `work get`, or `promotion get` first unless the ID is missing or ambiguous; rely on CLI preflight refusals and error text.

Use this reference for `agentia cicd promotion ...`, `agentia cicd promotion conflict ...`, `agentia cicd promotion queue ...`, and `agentia cicd cloud promote`.

## Entry Points

Check the workflow lock first by reading the `workflow` key (`"local"` or `"cloud"`) in `.copado/agentia/config.user.json`, then `~/.config/agentia-cli/config.json` (project user wins); if neither file is present or the key is not found, fall back to `agentia cicd workflow get --json` (`local` blocks `cloud promote`; `cloud` blocks `work submit --done` and `work promote`). See `agentia-cicd-work` skill.

### Cloud Flow

| Command | Starts From | Use When |
| --- | --- | --- |
| `agentia cicd cloud promote [story-id]` | User Story | Resolve or create the story's Promotion for promote-only/validate flows; Story-level flags can mark ready-to-promote or promote-and-deploy. |
| `agentia cicd promotion run <promotion-id>` | Promotion ID | You already know the Promotion record and want explicit merge or merge-and-deploy control, or you are handling a merge conflict / resuming after conflict resolution (`--resume <lastPromotionExecutionId>`). Works on any Copado Promotion record, independent of the workflow lock. |

Prefer `cloud promote` when the user talks about a story in Copado Cloud Flow. Prefer `promotion run` when the user provides a Promotion ID.

### Local Flow

| Command | Starts From | Use When |
| --- | --- | --- |
| `agentia cicd work submit --done` | Active User Story branch | The story is approved and should move to the next stage (Copado UI Submit promote). |
| `agentia cicd work promote [story-id...]` | User Story (local Git) | Experimental local promotion merge into `promotion/<name>`; requires `enableLocalPromote` in project config. Use `--continue` / `--abort` after conflicts. Details: `agentia-cicd-work` skill. |

## Promotion Commands

### Cloud Flow

| Command | Use For | Notes |
| --- | --- | --- |
| `cloud promote [ID]` | Story-centric cloud promote | Default runs promote-only through the Story's Promotion. Use `--validate` for validation, `--ready-to-promote` to set the Story ready flag, and `--deploy` to set Story promote-and-deploy and follow generated jobs. `--promotion-id` accepts a promotion ID or name when disambiguating; it is never used to create a promotion. JSON/MCP return `createdPromotion` when auto-created. Blocked when workflow lock is `local`. |
| `promotion run ID` | Preflight and submit a promotion run | Requires `--operation merge` or `--operation merge_and_deploy` unless `--resume` is used. Accepts a promotion ID or name (e.g. `P00123`). |

Example:

```sh
agentia cicd promotion run <promotion-id> --operation merge_and_deploy --json
agentia cicd cloud promote <story-id> --deploy --json
```

### Local Flow

| Command | Use For | Notes |
| --- | --- | --- |
| `work submit --done` | Submit and promote active branch | Matches Copado UI Submit when promoting (`--deploy` is an alias; `work done` is a compatibility alias). Blocked when workflow lock is `cloud`. Details: `agentia-cicd-work` skill. |
| `work promote [story-id...]` | Experimental local Git promotion | Skips Quality Gates; requires `enableLocalPromote: true` in `.copado/agentia/config.json`. Supports `--backpromote --destination-branch`, `--validate`/`--deploy` with `--sf-alias`, and `--promotion <id-or-name> --continue`/`--abort`. Blocked when workflow lock is `cloud`. Details: `agentia-cicd-work` skill. |

### Shared Promotion Record Commands (Cloud & Local)

| Command | Use For | Notes |
| --- | --- | --- |
| `promotion list` | Find promotions | Filter by `--work-id`, status, project, pipeline, source/destination environment, or back-promotion flags. |
| `promotion status ID` | Actionable run status | Prefer when the user asks "promotion status", what is running, or what is blocking. Includes user stories, current job step, queue, and Manual Task action-needed. MCP: `agentia_promotion_status`. Requires 18-character promotion ID. |
| `promotion get ID` | Inspect one promotion record | Read this before running, resuming, or resolving conflicts. Does not load job steps; use `promotion status` for blockers. `openPullRequest.url` is the pull request creation link; `--pull-requests` adds `pullRequests` and `pullRequestsApproved`. `lastPromotionExecutionId` is the resume target after conflicts. Requires 18-character promotion ID. |
| `promoted-metadata query` | Promoted metadata inventory / provenance / override risk | CICD Gateway promoted-metadata dataset. Prefer over SOQL. MCP: `agentia_promotion_metadata`. Details: `agentia-cicd-promoted-metadata` skill. |
| `promoted-metadata schema` | Dataset fields/filters | Call before inventing filter names. MCP: `agentia_promotion_metadata_schema`. |
| `promotion open ID` | Open in browser | CLI-only navigation helper. `--pull-request` opens the Git provider PR creation page only when the latest promotion job succeeded (`openPullRequest.isMerged` in `promotion get --json`). |
| `promotion job-step update ID` | Update a manual task step | Requires `-p` / `--promotion` (ID or name). Set `--status`, assignee, or task text. MCP: `agentia_promotion_job_step_update`. |
| `promotion queue list ID` | Job queue detail | Promotion ID or name. MCP: `agentia_promotion_queue_list`. |
| `promotion queue remove ID` | Remove queue items | Promotion ID or name; repeatable `--item`; requires `--yes` (or confirm in TTY). MCP: `agentia_promotion_queue_remove`. |

## Promotion Replacement Rules

Promotion identifiers accept either an Id or name.

| Command | Use For | Notes |
| --- | --- | --- |
| `promotion replacement list --promotion <id-or-name>` | List structured rules | Also returns the regex library and environment-mapping warnings. |
| `promotion replacement add --promotion <id-or-name> --name <name>` | Append a rule | Repeat file names, patterns, extensions, replacement values, and branches as needed. |
| `promotion replacement set --promotion <id-or-name> --rule <name>` | Replace or upsert a named rule | `--find-mode` is passed through for gateway validation. |
| `promotion replacement delete --promotion <id-or-name> --rule <name> --yes` | Delete a named rule | Destructive; confirm before using `--yes`. |
| `promotion replacement get-raw --promotion <id-or-name>` | Read the complete raw rules document | Use `--out <path>` to write it to a file. |
| `promotion replacement set-raw --promotion <id-or-name> --file <path> --yes` | Replace the complete raw rules document | Destructive; read or back up the current document first. |

Use structured add/set for isolated rule changes. Use raw set only when the user explicitly intends to replace the whole document. MCP delete and raw-set tools require `confirm: true`.

MCP: `agentia_promotion_replacement_list`, `agentia_promotion_replacement_add`, `agentia_promotion_replacement_set`, `agentia_promotion_replacement_delete`, `agentia_promotion_replacement_get_raw`, `agentia_promotion_replacement_set_raw`.

## Status Reports

When the user asks about a promotion's progress or blockers, call `agentia cicd promotion status <id> --json` (or MCP `agentia_promotion_status`) and report **all** of:

1. Promotion name/id and status (and Salesforce status when present).
2. User stories involved (name and id).
3. Current job and current step (name, status, type).
4. Whether `actionNeeded.kind` is `manual_task` or `queue` — quote `actionNeeded.message` and tell the user they must act; do not say only "In Progress".
5. Queue summary when present; call `promotion queue list` if they need item-level detail.

Example:

```sh
agentia cicd promotion list --work-id <story-id> --json
agentia cicd promotion status <promotion-id> --json
```

## Preflight Refusals

Before `/run` or a default `cloud promote` execution, Agentia may refuse to start:

- **In Progress or Scheduled** — avoids a duplicate run; the error may include the existing `lastPromotionExecutionId`.
- **Merge Conflict** — `/run` is blocked; resolve conflicts and use `--resume` with that execution id instead (see Resume And Wait).
- **Promote-only with no changes** — `merge` (and default `cloud promote`) requires at least one metadata change in the promotion context.
- **Multiple promotions for one story** — `cloud promote` lists matching promotions and requires `--promotion-id`; never guess.
- **Resume while still in Merge Conflict** — `--resume` is refused until every conflict is resolved (status moves off Merge Conflict; Conflicts Resolved triggers automatic resolution validation).

## Ignored Metadata

`promotion run` (`--ignored-metadata-json`), `cloud promote` (`--ignored-metadata-json`), and MCP `ignoredMetadata` take included-metadata rows. Read them from `includedMetadata` in `promotion get <promotion-id> --json` and pass the rows to ignore, each with `id` and `metadataApiName` or `name`. The list replaces the ignored metadata stored on the promotion and is saved before the run starts, so send the complete list you want.

Ignored metadata cannot be combined with `cloud promote --deploy` or `--ready-to-promote` (CLI flags are mutually exclusive; MCP rejects the combination).

```sh
agentia cicd promotion get <promotion-id> --json
agentia cicd promotion run <promotion-id> --operation merge --ignored-metadata-json '[{"id":"<row-id>","metadataApiName":"<api-name>","type":"<type>"}]'
```

## Resume And Wait

`promotion run` and `cloud promote` can poll job execution status. Use the default wait for normal agent workflows and lower it only when the user wants a fire-and-follow-up flow. For `cloud promote --deploy`, `--wait` follows both the generated promote and deploy jobs; `--no-wait` returns after the generated promote job is discoverable.

**Resume execution id:** use `lastPromotionExecutionId` from `promotion get <promotion-id> --json`. The Merge Conflict refusal from `promotion run` also prints this id in the suggested `--resume` command.

**After merge conflicts:**

```sh
agentia cicd promotion conflict list -p <promotion-id> --json
agentia cicd promotion conflict resolve <conflict-id> -p <promotion-id> --mode auto
# ... repeat for each conflict; use conflict get + manual --file when needed
agentia cicd promotion run <promotion-id> --resume <lastPromotionExecutionId> --json
```

When promotion status is Conflicts Resolved, resume validates the resolution automatically before continuing. Do not call `/run` again for the same conflict cycle.

## Conflict Commands

| Command | Use For |
| --- | --- |
| `promotion conflict list -p <promotion-id>` | List merge conflicts for a promotion. Each item has an `attachmentId`, used as `<conflict-id>` below. |
| `promotion conflict get <conflict-id> -p <promotion-id>` | Fetch raw conflict content; use `--output` to write a file. |
| `promotion conflict resolve <conflict-id> -p <promotion-id> --mode auto` | Let Copado apply automatic resolution. |
| `promotion conflict resolve <conflict-id> -p <promotion-id> --mode manual --file <path>` | Submit reviewed manual content. |
| `promotion conflict unresolve <conflict-id> -p <promotion-id>` | Undo a prior resolution. |

Take `<conflict-id>` from the `attachmentId` returned by `conflict list`.

Read conflict content before manual resolution. Do not invent resolved content; use the user's reviewed file or ask for confirmation.

## Queue Commands

| Command | Use For |
| --- | --- |
| `promotion queue list <promotion-id>` | Show the job queue holding the promotion's destination (status, step, owner, whether the user can manage the queue). |
| `promotion queue remove <promotion-id> --item <queue-item-id> --yes` | Remove queued items; needs the Manage Queue permission. Repeat `--item` for several. |

List first and take item IDs from the output. Removal is destructive: confirm the item with the user. A conflict error means the queue changed since the read; list again. MCP: `agentia_promotion_queue_list`, `agentia_promotion_queue_remove` (`itemIds`).

## Gotchas

- Promotion IDs are not User Story IDs. Use `cloud promote` if you only have the story; do not create the promotion manually first when none contains the story.
- `--deploy` on `cloud promote` updates the User Story with promote-and-deploy intent, so Salesforce Story validations can reject the update before Copado creates jobs. It returns the prior promotion-run JSON shape after discovering the generated jobs.
- `--ready-to-promote` on `cloud promote` only updates the Story ready flag and does not accept wait or Promotion execution options.
- When promote/deploy/run is blocked by User Story readiness (PRO-056), human errors list the blocking stories and `--json` includes sanitized `error.userStoryValidations` rows (`userStoryName`, `userStoryId`, `title`, `errorCode`, `message`). Prefer those rows over scraping the message text.
- `--deployment-step-id` is intended for `promotion run --operation merge_and_deploy`. The CLI does not reject it on `merge`; do not pass it for promote-only runs.
- `--recreate-promotion-branch` is a sensitive option on `promotion run` and `cloud promote`. Pair with explicit user intent: CLI `--yes`, or MCP `confirmRecreate: true` with `recreatePromotionBranch`.
- If conflicts exist, resolve them first and then resume the same execution (`--resume`), not a new `/run`.

## Command errors

When a command (or matching MCP tool) fails: prefer a one-shot fix for clear local mistakes (flag syntax, typo in a just-supplied value, missing inferable required flag). Otherwise stop and tell the user the sanitized error details and concrete next actions.

