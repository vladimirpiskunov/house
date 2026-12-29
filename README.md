# House

House is a set of instructions for agents working with Orca. It helps the main agent decide when to delegate, how to check an answer independently, and what to pick up after a break.

Orca runs workers and tracks their tasks. House asks the main agent to check the result against your original request, even when every worker reports success. The agents follow these rules by reading them. House runs no scripts or hooks.

## Try it in one project

1. Keep this repository in a stable location that your agent can read. Open [the House skill](rules/SKILL.md) to see the rules your project will adopt.
2. Follow [Opting a project in](rules/references/continuity.md#opting-a-project-in). Add the paragraph to your project's existing AGENTS.md and replace `<house>` with the absolute path to this checkout. Keep existing project instructions. For Claude Code, include `@AGENTS.md` in CLAUDE.md. Ignore `/checkpoint.md` in Git.
3. Check [model preferences](rules/models.yaml) against the agents and models you can use. Put project overrides in AGENTS.md. For Orca workers, use Orca in Terminal mode and check that `orca skills get orchestration` works.
4. Start a fresh session in your project. Ask “Which House rules apply here, and when would you request an independent review?” Check that the agent can read the skill.

Projects pointing to the same checkout share its updates. An absolute path is specific to your machine, so check it before sharing project instructions with teammates.

## An example

Suppose you ask an agent to fix a data import that silently drops rows. The fix passes the author's tests. A fresh reviewer gets the original request, the input data and the changed code, without the author's explanation. The reviewer can compare the imported records with the source and look for cases the tests missed.

The [review procedure](rules/references/workers.md#three-stage-blind-check-loop) favors a model family that has not worked on the fix. If the reviewer finds a problem, the main agent arranges a fix and asks for a recheck. The main agent decides what the evidence supports.

For work that spans sessions or involves workers, the main agent keeps a local [checkpoint](rules/references/continuity.md) with the request, open outcomes and evidence. Quick standalone tasks skip it.
