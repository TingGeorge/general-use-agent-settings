---
name: myflow-stage
description: Step 2 of the user's own development flow (myflow). At the start of a stage, designs the architecture with the user, splits the stage's core function into pull requests and orders them in waves. At the end of a stage, runs the stage check. User-invoked only.
disable-model-invocation: true
argument-hint: "[stage number] [start | check]"
---

# myflow: plan a stage, check it at the end

Where this sits: `/myflow-project` (start, or update) → `/myflow-stage` (start of each stage) →
`/myflow-pr` for
each pull request → `/myflow-stage` again (stage check) → next stage.

The global rules still apply (`~/.claude/rules/`): `pull-requests.md` decides PR size, kinds and the
body; `artifact-style.md` decides how pictures look. This skill does not repeat them.

## Settings, first use only

If the project's `CLAUDE.md` has no `## myflow settings` section, or it lacks one of these, ask in one
popup and write the answers there:

- where the stage plans and the design documents live
- the branch scheme: which branch PR branches start from and go back to, how they are named, and when
  that branch goes into `main`

`CLAUDE.md` is committed and the whole team's agents read it: commit the settings change on its
own, never mixed into a pull request's work.

## Start of a stage

1. **Core function.** Read the concept document. This stage builds one core function: say in one
   sentence what "done" looks like to a user.
2. **Draft the architecture.** Read the existing code and docs, then propose the modules and data
   this stage needs, as pictures. Only this stage: no modules or tables that no PR of this stage uses.
   The first stage also settles the one-time items, in this order, because design comes before tools:
   modules → data → API → the details of one request → tech stack → where the code lives. Later
   stages only add to what exists.
3. **Ask the user.** Ask which parts the user wants to design together. Name concrete decisions, not
   area names ("how many past messages the model sees", not "memory"). Design those one at a time
   with the user; decide the rest yourself and report them. Separately, flag the parts that must be
   reviewed carefully later even if the user did not pick them (auth, tokens, money, data that must
   not be lost).
   - Every new or changed diagram is shown inline in the chat first. It goes into the repo only after
     the user has seen it.
   - Design documents hold the current state, one topic per file: picture, a short table per block,
     the rules. Keep them short.
4. **Split into pull requests.** One row per PR: its kind, one sentence, and how it is verified on
   its own. The user's kinds map onto `pull-requests.md`:
   - 底層 (groundwork): built only as far as the next feature needs
   - 必要功能 (a feature the core function cannot work without) and 使用者功能 (a step the user can
     see): both are the Feature kind
5. **Order in waves.** Draw who needs whom. PRs in one wave do not depend on each other and are
   written at the same time, each in its own session running `/myflow-pr <row>`. They may touch the
   same file: the one merged
   later catches up with the earlier one first. The next wave starts only after the previous wave is
   merged: never build on a branch that is still waiting for review. At most 5 PRs wait for the
   user's review at once.
6. **Write the stage plan**: what done looks like, links to the design documents used, what is not in
   this stage and where it goes, the PR list, the waves picture and table, the branches.
   Make sure the project has its module diagram: every PR body shows it with its own part lit.
7. **Stop.** Show the plan. Open no branch and write no code until the user says to start the first
   PR (with `/myflow-pr`).

## End of a stage: the stage check

Run only when every PR of the stage is merged.

1. On the merged branch, run the core function from start to end the way a user would, following the
   stage plan's "done" sentence and its acceptance.
2. Report what passed, what failed, and what could not be checked (real accounts, real devices,
   costs).
3. Anything that failed becomes a new row in the stage plan, built with `/myflow-pr`. The next stage
   starts only after the check passes.

## Asking

- Popup question tool (`AskUserQuestion`), short questions, recommendation first, at most four per
  popup. When the user proposes something short, restate it with a concrete example before arguing.
- Any choice the plan does not show (a field, a limit, a change in another module) is asked before
  it is made.
