---
name: ticket-it
description: Draft a Jira ticket, a title plus a paste-ready Markdown description, from what the user described or the conversation so far. Use when the user asks for a ticket, story or bug report.
---

Draft a ticket that describes the **problem**, never the solution: what is wrong or missing, who it affects, and what done looks like. The team picks the fix when they take the ticket.

## Source

Draft from what the user describes in the request; when they describe nothing, from the problem discussed in this conversation. When the source does not say what is wrong or why it matters, ask before drafting.

## Sections

**Problem** always comes first. Add another section only when the source has real content for it; most tickets need two or three in all.

| Section | Include when | Holds |
|---|---|---|
| Problem | Always | What is wrong or missing, who it affects, why it matters. 1-3 sentences. |
| Context | The reader needs background to see why it matters now | The situation that surfaced it, earlier decisions, related tickets. |
| Steps to reproduce | A bug someone can trigger | Numbered steps, then **Expected** and **Actual**. |
| Findings | Investigation already turned up facts | What was observed: errors, data, measurements, where it happens. |
| Scope | The boundaries are not obvious from Problem | What the ticket covers, as outcomes. |
| Out of scope | Something nearby could be mistaken as included | What it does not cover, one line each. |
| Acceptance criteria | Done can be checked | Observable results a tester can verify, one bullet each. |
| Open questions | A decision is needed before work starts | One question per bullet. |

## Problem, not solution

Every line states what a user or system observes: behaviour, data, errors, outcomes. Name a service, screen or job only to say where the problem shows. Leave the fix out (code, files, functions, libraries, technical approach), even when the conversation already settled on one.

## Write

- **Title**: under 10 words naming the problem or the wanted outcome, such as `Safari users cannot play DRM content`.
- **Description**: one `##` heading per section, short bullets or 1-3 sentence paragraphs. Use only Markdown that Jira converts on paste: headings, bullet and numbered lists, bold, links, inline code and code blocks.
- Cut every sentence the reader can do without.

## Hand over

Show the title in one `text` code block and the description in one `markdown` code block fenced with four backticks, so code blocks inside it survive, ready to paste into Jira's Summary and Description fields. End after the description block.
