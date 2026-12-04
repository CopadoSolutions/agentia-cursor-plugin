<!-- Agentia managed skill file: agentia setup skills -->

# CICD Promotions Reference

Use this reference for `agentia cicd promotion ...`, `agentia cicd promotion conflict ...`, `agentia cicd promotion queue ...`, and `agentia cicd cloud promote`.

## Entry Points

| Command | Starts From | Use When |
| --- | --- | --- |
| `agentia cicd promotion run <promotion-id>` | Promotion ID | You already know the Promotion record and want explicit merge or merge-and-deploy control. |
| `agentia cicd cloud promote [story-id]` | User Story | Resolve or create the story's Promotion for promote-only/validate flows; Story-level flags can mark ready-to-promote or promote-and-deploy. |
| `agentia cicd work submit --done` | Active User Story branch | The story is approved and should move to the next stage (Copado UI Submit promote). |

Prefer `cloud promote` when the user talks about a story. Prefer `promotion run` when the user provides a Promotion ID.

## Promotion Commands

| Command | Use For | Notes |
| --- | --- | --- |
| `promotion list` | Find promotions | Filter by `--work-id`, status, project, pipeline, source/destination environment, or back-promotion flags. |
| `promotion status ID` | Actionable run status | Prefer when the user asks "promotion status", what is running, or what is blocking. Includes user stories, current job step, queue, and Manual Task action-needed. MCP: `agentia_promotion_status`. |
| `promotion get ID` | Inspect one promotion record | Read this before running, resuming, or resolving conflicts. Does not load job steps; use `promotion status` for blockers. `openPullRequest.url` is the pull request creation link; `--pull-requests` adds `pullRequests` and `pullRequestsApproved`. |
| `promotion metadata query` | Promoted metadata inventory / provenance / override risk | CICD Gateway promoted-metadata dataset. Prefer over SOQL. MCP: `agentia_promotion_metadata`. Details: [promotion-metadata.md](promotion-metadata.md). |
| `promotion metadata schema` | Dataset fields/filters | Call before inventing filter names. MCP: `agentia_promotion_metadata_schema`. |
| `promotion run ID` | Preflight and submit a run | Requires `--operation merge` or `--operation merge_and_deploy` unless `--resume` is used. |
| `promotion open ID` | Open in browser | CLI-only navigation helper. `--pull-request` opens the Git provider PR creation page. |
| `cloud promote [ID]` | Story-centric promote | Default runs promote-only through the Story's Promotion. Use `--validate` for validation, `--ready-to-promote` to set the Story ready flag, and `--deploy` to set Story promote-and-deploy and follow generated jobs. Use `--promotion-id` only for direct promote-only/validate disambiguation. JSON/MCP return `createdPromotion` when auto-created. |
| `promotion job-step update ID` | Update a manual task step | Requires `-p` / `--promotion`. Set `--status`, assignee, or task text. MCP: `agentia_promotion_job_step_update`. |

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
agentia cicd promotion run <promotion-id> --operation merge_and_deploy --json
agentia cicd cloud promote <story-id> --deploy --json
```

## Ignored Metadata

`promotion run` (`--ignored-metadata-json`), `cloud promote` (`--ignored-metadata-json`), and MCP `ignoredMetadata` take included-metadata rows. Read them from `includedMetadata` in `promotion get <promotion-id> --json` and pass the rows to ignore, each with `id` and `metadataApiName` or `name`. The list replaces the ignored metadata stored on the promotion and is saved before the run starts, so send the complete list you want.

```sh
agentia cicd promotion get <promotion-id> --json
agentia cicd promotion run <promotion-id> --operation merge --ignored-metadata-json '[{"id":"<row-id>","metadataApiName":"<api-name>","type":"<type>"}]'
```

## Resume And Wait

`promotion run` and `cloud promote` can poll job execution status. Use the default wait for normal agent workflows and lower it only when the user wants a fire-and-follow-up flow. For `cloud promote --deploy`, `--wait` follows both the generated promote and deploy jobs; `--no-wait` returns after the generated promote job is discoverable.

Use `--resume <job-execution-id>` to resume the original execution after conflict resolution instead of starting a new `/run` request.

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
- `--deployment-step-id` belongs on `promotion run --operation merge_and_deploy`, not `cloud promote --deploy`.
- `--recreate-promotion-branch` is a sensitive run option and should be paired with explicit user intent and `--yes` when required.
- If conflicts exist, resolve them first and then resume the same execution.
