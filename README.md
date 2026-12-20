# general-use-agent-settings
Personal agent skills and rules I use daily, one folder per tool.

> **Heads up: this repo changes frequently.** These skills and rules reflect my personal habits and workflows, and AI models keep improving. They may be modified, added, or retired at any time as my usage evolves and as models make some of them unnecessary.

## Claude Code (`claude/`)

What I use with Claude Code. The folder mirrors `~/.claude/`.

### Skills

Task-specific instructions Claude loads when a request matches. To use one, copy its folder into `~/.claude/skills/`.

- **[review-levels](claude/skills/review-levels/SKILL.md)** — Splits a review of backend code into three levels so you read only what matters, after an agent has swept all of the code once (at build time if you built it through your own process, otherwise first): level 1 main files you read yourself against your design, plus the helper functions that carry your own decisions, level 2 behaviour you pin down as "this input → this result" so it becomes tests, and level 3 that an agent reviews alone. It works per file (per function for level 1 helpers), never per line, proposes the split in chat first so you can move files between levels, then builds one picture-first page: a file map coloured by level with a short read list under each must-read file, a diagram of what modules call on each other, and one short section per level. It only makes the plan; how the levels are carried out is up to you. User-invoked only (`/review-levels`).
- **myflow** — My own development flow, in four skills. The user types each command that starts a decision.
  - **[myflow](claude/skills/myflow/SKILL.md)** — Entry point: reads where the project stands, discusses the wish, and says which myflow command to type next. It never starts a step itself. User-invoked only (`/myflow`).
  - **[myflow-project](claude/skills/myflow-project/SKILL.md)** — Step 1: turns a topic into one short concept document and an ordered list of stages, one core function per stage, and updates them later. User-invoked only (`/myflow-project`).
  - **[myflow-stage](claude/skills/myflow-stage/SKILL.md)** — Step 2: at the start of a stage, designs the architecture with the user, splits the core function into pull requests and orders them in waves; at the end, runs the stage check. User-invoked only (`/myflow-stage`).
  - **[myflow-pr](claude/skills/myflow-pr/SKILL.md)** — Step 3: builds one pull request test-first with three separate subagents (tests, code, verify), loops until nothing real is left, then opens the PR for the user to review and merge (`/myflow-pr`).

### Rules

Global instructions Claude Code loads in every project. To use one, copy it into `~/.claude/rules/`.

- **[coding](claude/rules/coding.md)** — How agents write code, in three sections:
  - **Ponytail** — Use what exists first: the standard library, platform features and installed dependencies before new code or a new dependency. A real shortcut gets a `ponytail:` comment naming its limit and upgrade path; gaps in validation, error handling or security are fixed, not marked.
  - **Clean Code** — How code should read top to bottom: names, function size and order, blank lines, 4-space indentation, comments, error handling, tests, plus notes for Python, TypeScript, Bun and C/C++.
  - **Karpathy** — Think before coding, keep it simple, change only what the task needs, and define a check that proves the work is done.
- **[Trash_rm](claude/rules/Trash_rm.md)** — Delete files only with the macOS `trash` command after you approve the paths; never `rm`.
- **[pull-requests](claude/rules/pull-requests.md)** — How work is split into pull requests: one purpose each and verifiable alone; feature, groundwork and tidy-up never mixed; what the PR body shows.
- **[artifact-style](claude/rules/artifact-style.md)** — How artifact pages and diagrams look: pictures before text, a calm light theme, no animation, readable at phone width.
