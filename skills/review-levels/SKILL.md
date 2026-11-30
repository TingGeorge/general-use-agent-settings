---
name: review-levels
description: Plan a code review split into three levels so the user reads only what matters, and show the plan as one picture-first page. The user reads level 1 themself, defines expected results for level 2 (an agent turns them into tests), and leaves level 3 to an agent. User-invoked only.
disable-model-invocation: true
argument-hint: "[folder, branch, diff or PR to review]"
---

# Review levels

The user designed the system and knows what they care about. They do not want a full line-by-line
review or a heavy formal process. This skill decides **what the user must read, what tests can prove,
and what an agent can review alone**, and shows that as a page they can follow while reviewing.

This skill only makes the split and the page. It does not hunt for bugs, explain the code, write
tests or start any agents: how the levels are then carried out, and by which agents, the user decides
separately.

The page's look follows the user's artifact style rules (`~/.claude/rules/artifact-style.md`, the
`artifact-diagram-style` skill). This file adds only what is specific to a review plan. It describes
what the page must achieve, not a fixed layout: every codebase has a different shape, so design the
page around this one.

## The three levels

The unit is the **file**. Never plan by line numbers: they make the plan noisy and go stale.

- **Level 1, must read.** The files that carry the design: each module's main file (its entry point,
  the functions other modules call) and the files where the user's own decisions live even if they
  are helpers (agent or harness setup, prompts, security boundaries). Mark promoted helpers with `*`
  and say in one line why they were promoted.
  The user reads these first; an agent reviews them again afterwards for details a human read misses.
- **Level 1, maybe.** Important helpers the user will naturally click into while reading a main file.
  If the user does not read one, it goes to the agent.
- **Level 2, verify by tests.** Logic whose correctness can be stated as "this input → this result":
  error mapping, parsing and validation, limits and cut-offs, file formats, retention rules. The user
  does not read the code; they decide the expected results, and those become tests. Expected values
  in existing tests were set by agents and are not answers.
- **Level 3, agent reviews.** Everything else: plumbing, glue, small private functions that level 1
  files skip, "maybe" files the user did not read, and the level 1 re-review. The user reads only the
  findings.

Any file can move level. The split is a draft to discuss, not a verdict.

## Before building the page

1. Read the target: module folders, each file's line count, each module's main functions, and which
   functions modules call on each other with what arguments and return data.
2. Propose the split in the chat as a picture (files grouped by module, styled by level) with a few
   rows of reasoning. Let the user move files between levels before anything is built.
3. Then build the page, check it in a browser, and save it in the project (look for an existing
   `docs/review/` or similar; ask if there is no obvious place).

## What the page must show

Start with the overview: one sentence on the method and how many files and roughly how many lines sit
in each level. The user should see at a glance how much reading they signed up for.

**The file map is the main picture.** Each module is a labelled frame around its file boxes; each box
says `file · what it is for` in a few words; the box style shows the level. Keep the level styles the
same across every review so the user recognises them without reading the legend:

- level 1 must read: solid blue border, light blue fill
- level 1 maybe: dashed blue border, white fill
- level 2: green
- level 3: grey

Under each must-read box, list what to read: one item per line, short, scannable, with a light marker
so the list visibly belongs to its box. Rules for the list, learned the hard way:

- Give real names, never descriptions of what the code does ("stdin exit" is not a name).
- Function names end in `()`. Anything that is not a function says what it is: `type X`, a constant,
  a file name, or plain words for top-level code ("startup check (top-level code)").
- Do not dump every name in a dense block, and do not replace names with counts. If a file has too
  many items to list cleanly, list what to read and move what to skip into the table below.
- Each box links to its entry further down the page.

**Show how modules talk to each other** when the code has more than a couple of modules: who calls
whom, the function signatures, and the shape of the data passed (fields of returned objects, allowed
values of options). Signatures go on the arrows; data shapes go in a note beside the module. If one
diagram would need crossing arrows, split it, for example main flow in one and shared helpers in
another. Say in one line what the diagrams leave out (outside services, other processes).

**Then one section per level**, each with a one-sentence lead saying what the user does there:

- Level 1 must read: a table with the file (and line count), what it is responsible for, what to read,
  and what to skip and which level it goes to instead. Name the skipped functions too.
- Level 1 maybe: a short list, one line per file, saying what it is responsible for.
- Level 2: one row per behaviour group: which file, and example situations the user should define
  results for, concrete enough to start ("12 turns used up", "trailing slash in the URL"). Say which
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
