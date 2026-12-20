---
name: myflow-pr
description: Step 3 of the user's own development flow (myflow). Builds one pull request test-first, with three separate subagents (tests, code, verify), loops until nothing real is left, then opens the PR for the user to review and merge. The user types the first /myflow-pr of a stage. Claude may invoke it on its own ONLY to carry on that stage's next rows or waves, in a project whose CLAUDE.md has a `## myflow settings` section. Never for any other pull request.
argument-hint: "[row of the stage plan, e.g. 5b, or wave]"
---

# myflow: one pull request

Where this sits: `/myflow-stage` made the stage plan with its PR list and waves; this skill builds one
row of it. The global rules still apply (`~/.claude/rules/`): `pull-requests.md` decides size and the
PR body, `coding.md` decides how code is written. This skill does not repeat them.

## Who does what

The main session (Claude) opens the branch, checks every hand-off and opens the PR. **It does not
write the tests or the code.** Test-first only means something if whoever writes the code cannot
shape the tests.

- **A, test writer**: turns the acceptance cases into tests. The tests must fail before the code
  exists.
- **B, builder**: writes the code. Never edits a test: if a test looks wrong, it reports that and
  stops.
- **C, verifier**: a fresh agent that has not seen A's or B's reasoning. Reruns everything, breaks
  the behaviour once per case to prove each test catches it, and reviews the code. Reports only and
  leaves the tree clean.

Each is a separate subagent, started fresh for its job.

## Running the waves

The user starts a stage's pull requests by typing `/myflow-pr` the first time (one row, or `wave`).
From then on, carry on without asking:

- `wave`: settle the settings below in this session first (so the parallel sessions do not all ask
  and edit `CLAUDE.md`), then start one session (or worktree) per row of the current wave, each
  running `/myflow-pr <row>`.
- When the user reports that a wave is merged, or comes back to the session and the merged pull
  requests show it, start the next wave the same way. Never poll for merges.
- Stop and wait only where the steps below already stop (acceptance cases, pushing if the settings
  say to ask, 5 PRs waiting for review), and when the last PR of the stage is merged. Then tell the
  user to type `/myflow-stage <n> check`; never start the
  stage check yourself.

## Settings, first use only

If the project's `CLAUDE.md` has no `## myflow settings` section, or it lacks one of these, ask in one
popup and write the answers there: the model and effort for A, B and C (offer Opus high, Opus high,
Opus xhigh first), and whether to ask before pushing and opening the PR.
`CLAUDE.md` is committed and the whole team's agents read it: commit the settings change on its
own, never mixed into a pull request's work.

## Steps

1. **Pick the PR.** Take the next row of the current wave in the stage plan. If 5 PRs are already
   waiting for the user's review, say so and wait. Open its branch the way the settings say.
2. **Acceptance cases.** Write them from the stage plan row and the design documents, as a table in
   the chat: situation → expected result. The user nods or changes them. They become the test names.
   Any choice the plan does not show (a field, a limit, a change in another module) is asked here,
   before anything is built.
3. **Tests (A).** Brief A with the acceptance cases, the files involved and the project's test
   style. Check that the new tests fail, then commit the tests alone.
4. **Build (B).** Brief B with the acceptance cases and what it must not touch. When B returns,
   diff the test files against the tests commit: any change → reject the build and start a new B.
5. **Verify (C).** Brief C with the acceptance cases and the diff, not with A's or B's reports.
6. **Fix until clean.** For every real bug or realistic risk C finds: A adds a failing test → B
   fixes → C verifies again. Each round, commit A's new test alone first and diff the tests again
   after B, as in steps 3–4. Repeat until nothing real is left. A finding may stay unfixed only when,
   after several rounds, it is so far-fetched that it practically cannot happen; it then goes in the
   PR body with the reason.
7. **Open the PR.** The body follows `pull-requests.md` and adds:
   - which row of the stage plan this is
   - the acceptance table with an "actual" column filled in from the final run
   - what stayed unfixed (far-fetched only), each with why
8. **Hand over.** The user reviews and merges. They usually run `/review-levels <PR>` first, so end
   with that command in a code block. Never merge and never run `/review-levels` yourself. Changes the user asks for go through the same loop (A → B → C).

## Things every brief carries

- Follow `~/.claude/rules/coding.md` and the project's `CLAUDE.md`.
- Comments only where the code cannot say it: a non-obvious reason, an outside constraint, a security
  warning. No restating the next lines, no probe logs; those go in the PR body.
- When behaviour depends on an AI model, test it in two layers: the program with a fake model
  (automatic tests), and the real model run a few times, with the results pasted in the PR.
