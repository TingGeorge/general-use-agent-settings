---
name: review-levels
description: Plan a review of backend code split into three levels so the user reads only what matters, and show the plan as one picture-first page. The user reads level 1 line by line, verifies level 2 themself with their own agents (the page only lists what to verify), and leaves level 3 to an agent. User-invoked only.
disable-model-invocation: true
argument-hint: "[folder, branch, diff or PR to review]"
---

# Review levels

This skill is for **backend code**. When a project has separate frontend and backend folders, the
user names the backend folder to review.

The user designed the system and knows what they care about. They do not want a full line-by-line
review or a heavy formal process. This skill decides **what the user must read line by line, what the user verifies
themself with their own agents, and what an agent can review alone**, and shows that as a page they can follow while reviewing.

This skill only makes the split and the page. It does not hunt for bugs, explain the code, write
tests or start any agents: how the levels are then carried out, and by which agents, the user decides
separately.

The page's look follows the user's artifact style rules (`~/.claude/rules/artifact-style.md`, the
`artifact-diagram-style` skill). This file adds only what is specific to a review plan. It describes
what the page must achieve, not a fixed layout: every codebase has a different shape, so design the
page around this one.

## The agent sweep comes first

Before the user reads anything, an agent has reviewed all of the code once and its findings are
fixed. The levels then say what the user still checks against their own design: an agent can find
bugs, but only the user knows whether the code does what they meant. Who wrote the code decides
where the sweep stands:

- **Built through the user's own process** (each part reviewed by a fresh agent, with tests, when it
  was finished): the sweep is already done. Those reviews each saw one part, so the seams between
  parts (the calls and data passed between modules) were never reviewed as a whole. One review of
  just those seams is left, and it goes to level 3.
- **Written by someone else** (a teammate's PR, an unfamiliar codebase): an agent sweeps the whole
  diff or project first. Level 2 matters more, because nobody on the user's side has checked the
  behaviour yet. With no design of their own to compare against, the user may need to
  move "maybe" files up to must-read.

## The three levels

The unit is the **file**, except helpers in level 1, which are named by **function**. Never plan by
line numbers: they make the plan noisy and go stale.

- **Level 1, must read.** Each module's main file (its entry point, the functions other modules
  call), read **in full, every line**, and checked against the user's own design. Helpers are not
  must-read as whole files: name only the helper functions where the user's own decisions live
  (agent or harness setup, prompts, security boundaries, what the user picked as mattering most).
  Mark them with `*` and say in one line why. Point out such a function when it sits two or more
  calls below the main file: reading one level down misses it. Keep level 1 small: when a
  function's correctness can be settled by checking its behaviour, prefer level 2.
- **Level 1, maybe.** The functions the main file calls directly (one level down) and the types it
  uses: the user clicks into these while reading the main file, not the rest of their files. What
  the user does not read goes to level 2 or the agent.
- **Level 2, the user verifies with their own agents.** Logic whose correctness can be stated as
  "this situation → this result": error mapping, parsing and validation, limits and cut-offs, file
  formats, cost and retention rules. The user does not read the code; they check its behaviour
  themself, with their own agents. The page only lists the situations worth verifying. Do not give
  expected results or existing tests' values, do not write tests, and do not run the verification
  for them.
- **Level 3, agent reviews.** Everything else: plumbing, glue, small private functions, the tests and
  config the change touches, "maybe" files the user did not read, and the seam review when the sweep was done at
  build time. The user does not read these; they see only the findings.

Any file can move level. The split is a draft to discuss, not a verdict.

## Before building the page: ask, don't assume

Do not fill gaps with defaults, and do not count on the user remembering which details to mention.
Ask short, simple questions so you know their situation and what they want before you decide
anything. Ask with the popup question tool (`AskUserQuestion`), not in plain chat text: each question
one short sentence in the user's language, with ready-made options to click (your recommendation
first), at most four questions per popup. Use plain chat only when the tool is not available.

Do not ask how much the user wants to read. That is fixed: the main files plus the helper functions that carry
their own decisions are must-read, the functions one level down are "maybe", the rest goes to the user's own verification (level 2) or the agent.

1. **First popup, before reading the code.**
   - Where the code under review came from. This is about the code being reviewed (this diff, PR or
     set of files), not who owns the project. Say so in the question, and give options such as:
     "an agent built it through my process (each part reviewed by a fresh agent, with tests)",
     "a teammate or someone else wrote it", "a mix". This decides whether the agent sweep is already
     done (see above).
   - What to review, only if the request did not say: a folder, a branch or a PR. If the project has
     separate frontend and backend folders, offer the backend folders you found. If frontend and
     backend are not separated, say so and ask the user how to scope it; do not guess.
2. **Read the target:** module folders, each file's line count, each module's main functions, and
   which functions modules call on each other with what arguments and return data.
3. **Second popup: what matters most to the user.** Ask after reading, so the options name what this
   code really has. Make the options concrete, never vague words like "quality". Use up to three
   multi-select questions grouped by theme, four options each, for example:
   - interfaces and data: API routes and request/response schemas; data schemas and file formats;
     what modules pass each other; calls to outside services;
   - AI: model and agent harness setup; prompts; tool definitions; cost and limits;
   - safety: auth, keys and secrets; data that must not be lost or corrupted; error handling and
     error codes; cancellation and concurrency.
   Drop themes this code does not have, and add ones it does (migrations, queues, payments...).
   What the user picks pulls the matching files up: to level 1 if judging them needs their design,
   to level 2 if "this situation → this result" can settle it. Level 1 stays about the size of the
   main files plus a few promoted helpers, since it is read line by line. If the picks would make it
   clearly bigger, prefer level 2 for what checking behaviour can settle, and ask in the next popup before promoting the rest.
4. **Third popup, only if something is still unclear,** grounded in the code:
   - a borderline file ("`agent.ts` sets up the harness: read it yourself, or leave it to the
     agent?");
   - the design to compare against: only in their head, a design document you found (name it), or
     none;
   - where to save the page, if the project has no obvious place such as `docs/review/`.
5. **Propose the split** in the chat as a picture (files grouped by module, styled by level) with a
   few rows of reasoning, then ask in a popup whether to build it as is or move files first. If the
   user wants changes, take them and ask again.
6. **Build the page,** check it in a browser, and save it.

## What the page must show

Start with the overview: one sentence on the method and how many files and roughly how many lines sit
in each level, and one line on where the agent sweep stands (done at build time with only the seams
left, or still to do). The user should see at a glance how much reading they signed up for.

**The file map is the main picture.** Each module is a labelled frame around its file boxes; each box
says `file · what it is for` in a few words; the box style shows the level. Keep the level styles the
same across every review so the user recognises them without reading the legend:

- level 1 must read: solid blue border, light blue fill
- level 1 maybe: dashed blue border, white fill
- level 2: green
- level 3: grey

Under each must-read box, inside the map itself, list two to four landmarks: the names that carry the
design, one per line, with a light marker so the list visibly belongs to its box. They help the user
find their way; the whole file is still read. Never move these lists out of the map into a separate
section. This fragment shows the rule, not a layout to copy:

```
┌──────────────────────────┐
│ index.ts · request flow  │
└──────────────────────────┘
┃ generate()
┃ type Ending
```

Rules for the list, learned the hard way:

- Give real names, never descriptions of what the code does ("stdin exit" is not a name).
- Function names end in `()`. Anything that is not a function says what it is: `type X`, a constant,
  a file name, or plain words for top-level code ("startup check (top-level code)").
- Do not dump every name in a dense block, and do not replace names with counts.
- Each box links to its entry further down the page.

**Show how modules talk to each other** when the code has more than a couple of modules. The nodes
are **modules** (folders, or shared files used by several modules), never individual functions. Draw
only calls that cross a module boundary; calls inside one module stay out. The called function's
signature goes on the arrow; the shape of the data it returns (fields of returned objects, allowed
values of options) goes in a note beside the module that returns it. This fragment shows the rule,
not a layout to copy:

```
[ generate/ ] ── openMemory(noteFolder, opts) ──▶ [ memory/ ]
                                                  returns Memory = { sessionStore, resume, ... }
(buildPrompt() is called inside generate/, so it is not drawn)
```

If one diagram would need crossing arrows, split it, for example the main flow in one and the shared
helpers in another, where letters on the arrows can point to a key of the shared functions. Say in
one line what the diagrams leave out (outside services, other processes).

**Then one section per level**, each with a one-sentence lead saying what the user does there:

- Level 1 must read: a table with the file (and line count), what it is responsible for, and two to
  four short points to check against the design while reading it.
- Level 1 maybe: a short list, one line per function (with its file), saying what it is responsible for.
- Level 2: one row per behaviour group: which file, and the situations worth verifying, concrete
  enough to start ("12 turns used up", "trailing slash in the URL"), written as questions without
  answers. Say which
  ones can only be checked on real hardware or with real accounts.
- Level 3: a short list of what the agent gets.

End with a small "not verified" box: the plan came from reading code, not from running tests or
finding bugs; line counts are from a named branch or commit; what the page leaves out.

## Keep it light

- The point is to reduce the user's load. If the page feels busy, cut text before adding structure.
- Fit the shape of this codebase: a small change may need only a short list and no call diagram; a
  repo without module folders can group by folder or by feature. Do not force every section above to
  appear if it adds nothing.
- Page text is either Traditional Chinese or English, never another language. If the project's
  instructions (CLAUDE.md, existing review pages) name a language, use it; otherwise follow the
  language the user writes in. Any Chinese, simplified included, means Traditional Chinese; anything
  else means English. Short labels inside diagrams stay in English.
