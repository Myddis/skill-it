---
name: implement-it
description: Build a plan, have it reviewed, resolve the findings with you, and leave the changes uncommitted.
argument-hint: "Path to the plan, e.g. docs/plans/<slug>/plan.md"
disable-model-invocation: true
---

Build what the plan describes, then hand the user a reviewed, clean, **uncommitted** diff.

## 1. Load the plan

Use the plan the user passed. With no argument, list the folders under `docs/plans/` and ask which one. State the plan's title before starting.

Read `GLOSSARY.md` and any ADRs in the area you're touching, if they exist.

The plan is the **scope**. Build every behaviour and decision in it and nothing beyond it. When the plan turns out wrong, incomplete or contradicted by the code, stop and ask the user; a gap in the plan is a decision, and decisions are theirs. Ask through the harness's question tool when it has one: 2-4 concrete options, your recommended option first and marked "(Recommended)".

## 2. Build

If the repo has a test setup, call the Skill tool with "tdd" and work test-first at the seams in the plan's Testing section. If it has none, follow whatever the plan's Testing section settled.

Run the repo's own typecheck, lint and the relevant test files as you go. Run the full test suite once at the end.

**Tag every temporary line** you add (a debug log, a hard-coded value for manual testing, a skipped check) with `[TEMP-<4 random hex>]` in a comment on the same line, and give temporary files a name containing `TEMP-<hex>`, so step 3 finds them by search.

Building is done when every Behaviour item and every Decision in the plan is implemented, and the full test suite passes.

## 3. Clean

Search the uncommitted changes (`git diff HEAD` and the new files from `git ls-files --others --exclude-standard`) for `TEMP-[0-9a-f]{4}`. Delete every tagged line and file, along with any blank line or import it leaves behind, then re-run the tests that touch the edited files.

This step is done when the search finds nothing and those tests pass.

## 4. Review

Call the Skill tool with "review-it" on the uncommitted changes, passing the plan's path. Its reviewers run in fresh subagents, so they see the diff and the plan, never your reasoning.

Its findings are the input to step 5: leave out its PR Response and carry straight on.

## 5. Resolve the findings

Check each finding against the code, add your own concerns from building, then sort them all:

- **Clear fix:** a real problem with one sensible solution inside the plan's scope (a bug, a plan item missing or built wrong, a broken repo rule, a leftover). Fix it without asking.
- **Needs a decision:** several sensible solutions, a change to the plan or its scope, a trade-off, or a judgement call you would not make for the user. Ask.
- **Not a problem:** the code shows the finding is wrong. Drop it, and keep the reason for the report.

Ask every decision before changing any code, through the harness's question tool when it has one. One finding per question: say what is wrong and what it leads to, then give the concrete fixes as options, your recommendation first and marked "(Recommended)", and "Leave as is" last. With nothing to decide, skip the questions.

Then implement the clear fixes and the user's answers in one go, working as in step 2. When an answer changes what the plan says, update the plan file to match. Finish by repeating step 3 and running the full test suite. Review once: the fixes do not start another review round.

This step is done when every finding is fixed, left by the user's choice, or dropped with a reason, and the full test suite passes.

## 6. Stop

Leave everything uncommitted: the user commits. Report:

- what was built, in a few lines
- test results (the full-suite command and its outcome)
- every review finding and concern of your own, one line each: fixed (and how), left as is, or dropped (and why)
- the tagged lines and files removed

Then tell the user the next step: review the diff, commit, and run `pr-it`, written in the form this skill was started with, plugin prefix included (`/skill-it:pr-it` in Claude Code).
