---
name: plan-it
description: Interview me until nothing about the work is assumed, then write the plan.
argument-hint: "What do you want to build? Optionally a path to a prototype or an options.md."
disable-model-invocation: true
---

Reach a **shared understanding** of the work with the user, with nothing silently assumed, then write it down as a plan that `implement-it`, `delegate-it` and `review-it` will read.

## 1. Gather context

- Read what the user asked for. If they passed a prototype (an HTML file), open it: it is the source of truth for layout and look, and the `PROTOTYPE CHANGES` list in its top comment says what differs from the live app. Your questions cover what it cannot show (behaviour, data, empty, loading and error states, permissions).
- If they passed an `options.md` from `explore-it`, its Problem, Goals, Constraints and Decision are settled: build on them rather than asking again, and start the interview from its "Open for plan-it" list. Write the plan into the same folder.
- Read `GLOSSARY.md` and any ADRs in the area being touched, if they exist, and use their terms.
- Explore the code the work touches, so your questions are grounded in how the code works today.

## 2. Interview

Map the work as a **design tree**: every decision branches into the decisions that hang off it. The **frontier** is every open decision whose prerequisites are already settled.

Work in **rounds**. Each round, ask the whole frontier, wait for the answers, recompute the frontier, and ask the next round. A question that depends on another question still open belongs to a later round.

### How to ask

Ask through the harness's **question tool** when it has one (Claude Code's `AskUserQuestion`, or the equivalent picker elsewhere), so the user answers by clicking:

- **One decision per question**, phrased as a short question ending in `?`, with a 1-2 word header.
- **As many options as the decision really has**, each a concrete alternative: a short label plus a one-line description of what it means or costs. Turn a yes/no into the real alternatives ("Server-side merge" vs "Keep whole-state writes").
- **Recommended option first**, with " (Recommended)" at the end of its label.
- **"Not sure" last, on top of the real options**, described as "I'm not sure; look into it and explain it more simply". When the real options plus "Not sure" exceed the tool's option limit (4 in Claude Code), ask that question in text instead. When the user picks it, follow [the "Not sure" steps](#when-the-user-picks-not-sure).
- **Multi-select** when the options can combine (which edge cases to handle, which screens change).
- The tool adds an "Other" choice for free answers; leave it out of your options.
- Batch up to the tool's limit per call (4 questions in Claude Code), and use several calls when the frontier is larger.
- Put shared context in one short message before the call, never repeated inside each question.

Without a question tool, ask in text, compactly:

```
**1. <question>?**
  a) <option> (recommended): <one line>
  b) <option>: <one line>
  c) Not sure: look into it and explain it more simply
```

and tell the user they can answer like "1a, 2b, 3: <own words>".

**Facts are your job; decisions are the user's.** When a question hinges on a fact you can find (in the code, the config, the docs, the git history), find it yourself, using a subagent if the lookup is large, and ask only about what remains a choice. Put every choice to the user, including the ones you feel sure about.

Cover these branches before you finish, alongside whatever the work itself raises:

- **Scope:** what is in, and what is explicitly out.
- **Behaviour:** what each user or caller sees, including edge cases and failure states.
- **Design:** which modules change, the shape of new interfaces, data and schema changes.
- **Testing:** if the repo has a test setup, which public boundaries (seams) get tests. Prefer existing seams and the highest one that reaches the behaviour. If the repo has no test setup, ask whether to add one.
- **Size:** does this fit one agent session (`implement-it`) or does it need splitting across subagents (`delegate-it`)?

The interview is done when the frontier is empty, every branch above is settled, and the user confirms you have a shared understanding.

### When the user picks "Not sure"

They lack the knowledge to choose, so **teach** before you ask again:

1. **Investigate.** Look up what the first question left out: how the code, data or screen works today, and what each option would change there.
2. **Explain in a chat message**, before anything else in the next round, for a reader who has not seen the code. Cover:
   - **Today:** what happens now, with every technical term defined in a few words.
   - **Why it matters:** what goes wrong or gets harder later with a poor choice.
   - **Each option:** one concrete example from this project, played through step by step ("A user opens X, clicks Y, then sees Z"), then what it gains and what it costs.
   - **Your pick:** which option you would take and why, and what would change your mind.
3. **Then ask through the question tool**, right after the explanation, with "Not sure" still last. The picker can cover the chat, so each option also carries its own consequence: in its description, and its example in the option's preview where the tool has one. Hold the rest of the frontier until this decision is settled, and take several "Not sure" picks one at a time.

The explanation is ready when it gives the user facts and an example that the first question did not have. If they are still unsure, ask which part is unclear and explain that part with a new example, or offer to go with your pick and record it in the plan as an assumption they accepted.

## 3. Write the plan

Pick a short kebab-case slug for the feature (or reuse the `options.md` folder's) and write `docs/plans/<slug>/plan.md`. If `.gitignore` does not already cover `docs/plans/`, add that line and tell the user: plans are working files, never committed.

Write it in plain, concise prose, using the glossary's terms:

```markdown
# <Feature name>

## Problem
What the user faces today, from their point of view.

## Solution
What changes, from the user's point of view.

## Behaviour
1. As a <actor>, I want <capability>, so that <benefit>.
(Numbered; one line each; cover every behaviour settled in the interview, edge cases included.)

## Decisions
Every decision from the interview, one bullet each: modules touched, interfaces, data and schema changes, API contracts. File paths are welcome.

## Testing
The agreed seams and what each one catches, plus existing tests to model new ones on. Or: "No test setup; agreed to <answer>."

## Prototype
Path to the prototype, if there is one. Otherwise omit this section.

## Out of scope
What was explicitly ruled out.
```

The plan is done when every decision from the interview appears in it exactly once.

## 4. Hand over

Show the plan's path, then tell the user the next step, using the size decision. Write each command in the form this skill was started with, plugin prefix included (`/skill-it:implement-it` in Claude Code):

- Fits one session: run `implement-it docs/plans/<slug>/plan.md`.
- Too big: run `delegate-it docs/plans/<slug>/plan.md`.
