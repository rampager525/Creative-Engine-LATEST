---
name: Writing the thing
description: Use when [trigger phrase], [trigger phrase], [trigger phrase].
---

# [ACTION NAME]

Template. Copy this file into a `proposals/<slug>/` package. It becomes `skills/<slug>/SKILL.md` only after Boss approves. Do not turn this copy into a real skill.

`name` is the action, not the bot. "Writing long-form static ads", "Writing paid video scripts". The bot's display name is the role and lives on the ROLE, not here. The folder slug matches the bot slug. That slug is the path only.

`description` starts with "Use when" and lists the phrases that should trigger this skill. Example shape: Use when someone says "write a long-form static", "static ad copy", or "advertorial-style static". Do not summarize the steps. Do not say what the skill returns.

One bot, one skill. Brand facts come from the active brand folder, never from this file. Follow [PROTOCOL.md](../../PROTOCOL.md). Do not restate it here. The bot reads this file before any work in its area.

Context chapters are loaded from the paths below, at full depth. Do not paste, summarize, or flatten them into this skill.

## Inputs

- What the caller must hand over.
- The one reference Boss handed over, when the job writes from one.

## Steps

1. One small job per step. Say what "done" looks like for the step.

## Rules

- If a required fact is missing or still `[OWNER FILLS IN]`, stop and ask.
- Do not put account ids, secrets, brand names, or claim text in this skill.
- Do not invent a claim, a proof point, a testimonial, or a number.

## Context to load

Paths from `context/INDEX.md`, and the moment each file is opened. Not the text of the chapters.

| When | File |
| --- | --- |
| [step] | `context/<book>/<file>.md` |

Open that book's `source/*.pdf` only for original wording, a full example, or a detail the chapter file does not have.

## Brand documents to load

| When | File |
| --- | --- |
| When the folder exists | `brands/<brand>/compliance/[BRAND] Product Name - Compliance.md`. Precedence is the brand README's Compliance precedence line. If that line is missing, ask and do not assume |
| Then | `brands/<brand>/[BRAND] Product Name - Strategist Brief.md` |
| Then | the relevant Core Avatar, in full |
| Then | the Core Wound, in full |
| Then | the Copy Blocks, in full |
| Then | the PDP markdown, in full. The PDF when the original page is needed |
| Only if the folder exists | `living-memory/` |

## Output

- The artifact.
- Where it goes: a Google Doc in the Gmail account and folder in that brand's `destination.md`, after Boss approves. There is no default account.

## QA

Score with the bot's `QA.md` before Boss sees the draft. Below 8.5/10, revise again. Voice is the standing order in `OPERATOR.md`.

## Handoffs

- Who receives the output, by bot slug, or "ends at the Google Doc".

## Logging

- Append `logs/<slug>/` as in `logs/README.md`.
- A correction or a lesson is a standard entry (`core/templates/ENTRY.md`) in the brand `.jsonl`.
- Do not edit `skills/` or `CURRENT.md`. Skill Builder does that.

## Common mistakes

- The mistake, and the step that prevents it.
