---
name: myflow
description: Entry point of the user's own development flow (myflow). The user says what they want; this skill reads where the project stands, discusses it with them, and tells them which myflow command to type next. It never starts a step itself. User-invoked only.
disable-model-invocation: true
argument-hint: "[what you want to do]"
---

# myflow: where am I, and what next

The flow, in the order the user types the commands:

- `/myflow-project start` or `/myflow-project update`: when a project starts, and whenever its
  functions or stage order change
- `/myflow-stage <n> start`: plan a stage
- `/myflow-pr <row>` or `/myflow-pr wave`: build the stage's pull requests
- `/review-levels <PR>`: the user's own review skill, usually run before reviewing each PR
- `/myflow-stage <n> check`: the stage check, then the next stage

## Who presses start

The user types every command that starts a decision: `/myflow-project`, both uses of
`/myflow-stage`, and the first `/myflow-pr` of a stage. This skill only says which one and why. It
never runs those steps itself, not even when the user answers "ok": it answers with the command to
type. Once the user has started a stage's pull requests, `/myflow-pr` carries on through the waves on
its own.

## Steps

1. **Read where the project stands.** Do not ask what the files can tell:
   - the `## myflow settings` section of the project's `CLAUDE.md`
   - the concept document and its stage order
   - the current stage plan: which rows are merged, open or not started (branches, open pull
     requests), and how many wait for the user's review
2. **Place the request.** In one or two lines: where the project is (stage, wave, PRs waiting), and
   where the user's wish fits:
   - a row of the current stage
   - a later stage, or not in the concept at all: point to `/myflow-project update`; never edit the
     concept document from here
   - too small for the flow (a typo, a fix outside every stage row): say so; it is an ordinary pull
     request under `~/.claude/rules/pull-requests.md`, no myflow
3. **Discuss when it helps.** The user asks, Claude answers. Restate a short idea with a concrete
   example before arguing for or against it; draw a picture inline when it settles things faster. Use
   the popup question tool only for a real choice, at most four questions.
4. **End with the next command** in a code block, and one line on why it is next. When two next steps
   both make sense, give both, each with when it fits. Never more than two.
