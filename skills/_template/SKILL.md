---
name: skill-name
description: Use when [trigger]. What it returns, in one line.
---

# Skill name

Template. Copy this file into a `proposals/<slug>/` package. It becomes `skills/<slug>/SKILL.md` only after Boss approves. Do not turn this copy into a real skill.

One bot, one skill. The bot slug and this folder slug match. Brand facts come from the active brand profile, never from this file. Follow [PROTOCOL.md](../../PROTOCOL.md). Do not restate it here.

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

## Brand files to load

| When | File |
| --- | --- |
| Every task | `brands/<brand>/BRAND_PROFILE.md` |
| [only if needed] | `profile.md`, the problem folder, or `brand-files/` |

## Output

- The artifact.
- Where it goes: a Google Doc in the brand's Destinations for the active role mode, after Boss approves. No account is hardcoded.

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
