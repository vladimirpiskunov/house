# Workers and blind checks

Follow `orca skills get orchestration` for Orca commands and recovery (Terminal mode). On Antigravity, live `orca` commands need `BypassSandbox: true` on that single command; never bypass a denied permission. In a fresh session, check active Runs before binding a saved Run with `orca orchestration run-use --id <run>` — `run-use` unbinds every other Run you coordinate, so settle other Runs first.

## Worktrees and isolation

- For delegated code edits in Git repositories, use `--worktree new-child`. Folder-only projects stay in their existing workspace.
- Verify the base commit and required inputs before starting. Pass `--base-branch` when the intended base differs from the repository's default. Transfer authorized uncommitted inputs explicitly or stop.
- Review code in the worktree and revision that actually hold the change. Name the workspace, base, HEAD, and any unstaged or new files.
- Workers in a child worktree commit on their child branch only when assigned. After owner approval to merge or discard, release the worker and run `orca worktree rm` (add `--delete-branch` after a merge).
- Native subagents are not guaranteed write-free. `git status` misses new edits to files that were already dirty — in a dirty workspace, send anything that writes to `new-child`.

## Three-stage blind check loop

1. **First check (fresh and blind)** — pick a reviewer per `models.yaml`. Pass only the owner's request, settled constraints, the exact workspace/revision, and primary evidence. Omit your verdict, reasoning, and collaborator identities. Ask what is wrong, missing, unverified, or quietly narrowed.
2. **Fix and recheck** — after fixing real findings, follow up with the **same** reviewer via Orca `send` (with `--subject` and the full updated diff/revision) so it checks both its prior findings and the whole change since the reviewed revision. If a new session or worker takes over, label the check fresh and pass the findings plus updated inputs.
3. **Dispute or reset** — if a material disagreement survives recheck or the premise changes, escalate to a fresh uninvolved judge (`models.yaml`).

## Acceptance

The main decides what the evidence supports. A worker reporting `succeeded` with open findings does not settle the task — resolve, disprove with evidence, or leave open for the owner.

## Required worker spec rule

Include this line in every Orca worker spec and follow-up (leaving Orca's `Placement:` line last when required):

> Write only to: `<explicit paths, or "no files">`. Do not read the project's root `checkpoint.md` or earlier reviews of this work. Leave Git state (except commits on your assigned child branch when asked), project records, and shared installs alone. If you cannot tell whether a step already ran, do not repeat it — ask. Never push, merge, or spawn sub-workers.
