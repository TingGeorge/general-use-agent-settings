# Pull requests — one purpose, verifiable alone

Applies whenever work is planned or split into pull requests, in every project.
A project's own instructions win when they conflict with this file.

## The test

A pull request is the right size when both are true:

1. One sentence says what it does.
2. After merging it alone, it can be verified on its own.

If either fails, split it.

## Three kinds, never mixed

- **Feature**: adds or changes behaviour a user can see.
  Verified by running the user scenario.
- **Groundwork**: project setup, database, outside services.
  Verified by tests, start-up and a real connection.
- **Tidy-up**: renames, moved files, dependency upgrades.
  Behaviour does not change; the existing tests still pass.

A feature and a tidy-up never share a pull request: the reviewer cannot tell
which lines change behaviour.

## Size

- Judge by "can it be read in one sitting", not by line count.
  A few hundred changed lines is the usual ceiling.
- A feature that is too big becomes several pull requests in a row,
  each verifiable alone.

## Groundwork stays small

- Build only what the next feature needs.
- Nothing "for later": no tables, modules or settings that no current feature uses.

## Plan by feature, not by module

- One pull request delivers one feature and touches only the parts of each
  module that the feature needs.
- Do not finish a whole module first: a finished module may deliver no feature,
  and nothing can be verified until several modules exist.

## Every pull request shows its part

- The PR body shows one picture inline (not only a link): the project's module
  diagram, with the modules this PR touches highlighted (thick border) and the
  rest faded but still readable (about 45% opacity).
- Each project keeps only one such base diagram; no new drawing per PR.
  Deeper pictures (how the work splits inside the PR, data flow) are drawn on
  demand during review.
- A project with no module diagram gets no picture: do not draw one just for a PR.

## The pull request body

- First line: the one sentence from the test above.
- The checks that ran (tests, types, format) and the ones that did not.
- Decisions made in this PR that the code and the docs do not show.
- No suggested review level: the user picks it.
- Claude never merges a pull request unless the user asks it to.
