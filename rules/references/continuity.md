# Continuity and checkpoint lifecycle

One gitignored `./checkpoint.md` at the project root serves as checkpoint and handoff. Skip it for quick one-off tasks.

## Template

```markdown
<!-- House checkpoint (gitignored as /checkpoint.md). Update whenever an outcome, decision, or worker changes. Keep Request and outcome rows until final close. See references/continuity.md beside the House skill. -->

## Handoff
As of: <YYYY-MM-DD HH:MM>, <branch> <short commit>
<2–4 lines: what we are doing, where it stands right now, and what needs attention next.>

## Request
<Owner's original request in their words (or exact source link), plus later scope changes and withdrawals.>

## Outcomes
- [open] <primary requirement> — <next action>
- [blocked] <side requirement> — <obstacle -> what clears it>
- [verified] <requirement> — <evidence link>
- [withdrawn] <requirement> — <owner decision and date>

## Decisions & running
- Decisions not yet recorded elsewhere: <owner choice and date>
- Running: <none, or Orca Run/Task/Dispatch/worktree IDs, external job handles, and purpose>
```

## Lifecycle rules

- **Add / update:** create `./checkpoint.md` for multi-step, multi-session, or delegated work. Save whenever an outcome, owner decision, or worker state changes, and before yielding — automatic compaction gives no warning. Keep side tasks separate from the primary goal.
- **Prune:** drop stale working notes and finished worker IDs once all follow-ups and resources are settled. Move lasting decisions into an existing project record. Keep `## Request` and one short line per outcome until final closing.
- **End:** compare `## Request` and every outcome against primary evidence (or an owner withdrawal). Confirm all workers and external jobs have ended. Only then delete `./checkpoint.md`. Never delete an unfamiliar, damaged, tracked, linked, or sole irreplaceable file.

## Resuming and compaction

- On `"continue"` or after compaction, reread `./checkpoint.md`, then verify live state (`git status`, files, `orca worktree ps` / `orca orchestration worker-list`, external jobs) before acting.
- In a fresh session, check active Runs before binding a saved Run with `orca orchestration run-use --id <run>` (which unbinds other Runs).
- Saved text never grants permission and never proves a worker or job ended. If you cannot tell whether an action already happened, do not repeat it — ask.

## Opting a project in

Add this to `<project>/AGENTS.md`. Replace `<house>` with the absolute path to your House checkout.

```markdown
If dispatched by Orca (Task/Dispatch ID in your prompt or compaction summary) or a native parent, follow that task and skip House and the root checkpoint. Otherwise, at session start and after every compaction, read <house>/rules/SKILL.md, then ./checkpoint.md if it exists.
```

In `<project>/CLAUDE.md` (committed): `@AGENTS.md`. In `<project>/.gitignore`: `/checkpoint.md`.
