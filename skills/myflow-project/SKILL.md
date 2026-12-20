---
name: myflow-project
description: Step 1 of the user's own development flow (myflow). Starts a project (a topic becomes one short concept document and an ordered list of stages, one core function per stage) or updates it later (new or changed core functions, a new stage order). User-invoked only; the next step is /myflow-stage.
disable-model-invocation: true
argument-hint: "[start | update] [topic, notes, or the change wanted]"
---

# myflow: plan a project

The user's flow has three skills, called by the user at different times:

- `/myflow-project`: when a project starts, and again whenever its functions or stage order change
  (this skill)
- `/myflow-stage`: at the start and at the end of each stage
- `/myflow-pr`: for each pull request

The global rules still apply (`~/.claude/rules/`: pull requests, coding, artifact style). This skill
does not repeat them.

## What comes out

Only two things, and nothing "for later":

1. **A concept document**, short: the problem, who it is for, the core functions (one sentence each,
   plus what "done" looks like to the user), and what the product will not do.
2. **The stage order**, as the last section of the concept document: one stage builds one core
   function. Order the stages by what a later function
   needs from an earlier one. Shared base work (sign-in, database, AI access) is never a stage of its
   own: it goes into the first stage that needs it, as groundwork pull requests.

Added later, only when needed:

- **Use cases**: written in the stage that uses them as acceptance.
- **A glossary**: once a term keeps being misread, or two people use one word for different things.
- **Decision records**: only for decisions that are hard to reverse.

## How

1. **Settings, first use only.** If the project's `CLAUDE.md` has no `## myflow settings` section, ask
   where the concept document should live, then write the answer there so later skills read it
   instead of asking again. `CLAUDE.md` is committed and the whole team's agents read it: commit
   the settings change on its
   own, never mixed into a pull request's work.
2. **Restate before writing.** Say the topic back in a few lines with one concrete example of someone
   using the product. The user's short ideas are easy to misread: when a sentence has two readings,
   offer both and let the user pick before arguing for one.
3. **Draft the core functions as a picture** shown inline in the chat (one box per function, arrows
   for "needs"), plus a short list. Ask the user to confirm, cut or reorder them.
4. **Write the concept document** in the user's language, short. Show it; the user decides.
5. **Close** with the stage order and one line: the next step is `/myflow-stage` for stage 1.

## Updating the project

For a new core function, a changed one, or a new stage order.

1. **Read** the concept document and every stage plan: which stages are done, in progress, not
   started.
2. **Restate the change** with a concrete example, as in starting.
3. **Place it**, and say which case it is:
   - it belongs to a core function that already exists → it becomes a row in that function's stage
     if the stage has not started; otherwise a new stage after it
   - it is a new core function → a new stage, placed by what it needs from earlier stages
   - it changes a function that is already built → a new stage that changes it; stages that are done
     are never rewritten
4. **Show before and after** as one picture (stage order now → stage order after), plus the lines
   the concept document gains or loses. Change the concept document only on the user's word.
5. **Close** with which stage the change lands in, and the next command for it.

## Asking

- Ask with the popup question tool (`AskUserQuestion`): short questions, ready-made options, your
  recommendation first, at most four per popup. Ask only what you really cannot decide; the user finds
  long question rounds tiring.
- Questions also go the other way: the user asks, Claude answers. Do not lead the user through a
  quiz.
