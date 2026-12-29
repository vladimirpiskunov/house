---
name: house
description: Project rules for blind checks, delegation, and resuming work. Read only when a project's AGENTS.md opts in.
---

# House

One main per checkout. Only the main delegates, accepts work, and writes `./checkpoint.md`. Dispatched workers (Orca or native) follow their assignment and project limits, and skip this file and the root checkpoint.

## 1. Independent checks

When a silent mistake would cost real time or corrupt a result — especially on plans, risky changes, or non-trivial self-tested code — get a fresh blind check from an uninvolved model family (`models.yaml`, `references/workers.md`). Never treat passing tests, a worker's "done", or an unapproved workaround as meeting the owner's request.

## 2. Delegation

Work directly by default. Delegate when independence, parallelism, specialized ability, or keeping the main free outweighs the cost of briefing and checking. Use only options the host permits.

- **Direct** — quick or tightly coupled work.
- **Native subagent** — quick local reads, searches, and routine calculations with fixed inputs. Use the cheapest capable model within the same scope.
- **Orca worker** — cross-family checks, parallel tasks, or isolated code edits (via `models.yaml` and `orca skills get orchestration`).

If unsure, explain the stakes and difficulty briefly. Recommend an approach and say why. Before delegating, ask only what could change the choice.

## 3. Boundaries

An assessment grants no edit permission. Temporary Orca child worktrees (`--worktree new-child`) need no approval for authorized Git edits within project rules, though creation grants no permission to install, merge, or discard work. Get explicit approval before pushing, any merge, destructive discard, spending substantially more, or overriding a model the owner named for this task. Put the worker rule from `references/workers.md` in every Orca worker spec.

## 4. Continuity and outcomes

For multi-step, multi-session, or delegated work, keep one gitignored `./checkpoint.md` at the project root (`references/continuity.md`), keeping side tasks separate from the main goal. After compaction or on `"continue"`, reread `./checkpoint.md` and check live files and workers before acting. If you cannot tell whether an action already happened, do not repeat it — ask. Before closing, verify every original and later request against primary evidence or an owner withdrawal.

## References (resolve beside this file; open only when needed)

| When | Read |
|---|---|
| Choosing a model or checking family rules | `models.yaml` |
| Running a blind check, fix recheck, or Orca worker | `references/workers.md` (and `orca skills get orchestration`) |
| Creating, updating, resuming, or closing `./checkpoint.md` | `references/continuity.md` |
