---
name: ticket-it
description: Draft a Jira ticket, a title plus a paste-ready Markdown description, from what the user described or the conversation so far. Use when the user asks for a ticket, story or bug report.
---

Draft a ticket that describes the **problem**, never the solution: what is wrong or missing, who it affects, and what done looks like. The team picks the fix when they take the ticket.

## Source

Draft from what the user describes in the request; when they describe nothing, from the problem discussed in this conversation. When the source does not say what is wrong or why it matters, ask before drafting.

## Sections

Include only what the engineer needs to pick the ticket up: a section earns its place when, without it, they could not start or would build the wrong thing. **Problem** always comes first; add at most two more. Background the engineer finds in their first hour of work, and the investigation trail, stay in the chat.

| Section | Include when | Holds |
|---|---|---|
| Problem | Always | What is wrong or missing, who it affects, why it matters. 1-3 sentences. |
| Context | Problem makes no sense without background | 1-2 lines. |
| Steps to reproduce | A bug someone can trigger | Numbered steps, then **Expected** and **Actual**. |
| Findings | A bug, and investigation turned up facts that change what gets built | Up to 3 observed facts: errors, data, where it happens. |
| Acceptance criteria | Done is not obvious from Problem | Up to 3 observable results a tester can verify. |
| Out of scope | Something nearby would otherwise get built too | 1-2 lines. |
| Open questions | A decision blocks starting the work | One question per bullet. |

## Problem, not solution

Every line states what a user or system observes: behaviour, data, errors, outcomes. Name a service, screen or job only to say where the problem shows. Leave the fix out (code, files, functions, libraries, technical approach), even when the conversation already settled on one.

## Write

- **Title**: under 10 words naming the problem or the wanted outcome, such as `Safari users cannot play DRM content`.
- **Description**: one `##` heading per section, short bullets or 1-3 sentence paragraphs, under 120 words in all. Use only Markdown that Jira converts on paste: headings, bullet and numbered lists, bold, links, inline code and code blocks.

## Hand over

Before handing over, check the draft: at most three sections, under 120 words, no line about the fix. Then show the title in one `text` code block and the description in one `markdown` code block fenced with four backticks, so code blocks inside it survive, ready to paste into Jira's Summary and Description fields. End after the description block.
