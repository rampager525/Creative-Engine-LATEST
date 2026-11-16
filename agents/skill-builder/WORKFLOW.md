# Skill builder workflow

The procedure for [ROLE.md](ROLE.md). Read it when building a bot or changing a live skill. Do not skip a step. Drafts live in `proposals/`. Live bots live in `agents/` and `skills/`.

## 1. Hear the ask

Boss or lead-bot names the bot they want, or the skill that is wrong.

Clarify only when the ask is truly ambiguous:

- Two jobs in one ask ("write the ads and buy them"). Ask which single job this bot is. The other job waits for its own bot.
- No deliverable ("make creative better"). Ask what the bot hands back.

Anything else, decide. A "dedicated long-form static ads bot" is one job. Name the slug (`long-form-static` or whatever matches the job). Record the decision in the summary. Do not stall on taste.

## 2. Think the format through

Before any file is written, work the job end to end on paper:

- What the bot is handed, and what "done" is.
- What great looks like for that format, in Boss's terms: a draft he would run with at most light edits.
- Which direct-response mechanics the format actually uses. Name them.
- Which rows of [context/INDEX.md](../../context/INDEX.md) apply. Load those chapter files at full depth: techniques, mechanics, reasoning, examples, nuances, warnings. Do not flatten them into the skill. The skill will point at the paths and say when to open each one.
- For your own grounding, the skill-builder row says to load 16-Word 01, 02, and 13, plus Breakthrough Advertising `00-INDEX` and 01, then each technique file the new job needs.
- Open `source/*.pdf` only when you need the book's original wording, a full example, or a detail the chapter file does not contain.
- Brand files the bot will need, and the moment it needs them. If a required field is `[OWNER FILLS IN]`, the bot stops and asks. It does not guess.
- The one reference rule. The bot swipes a reference Boss hands over. It does not go find another, and it does not research the market.

## 3. Write the package

Copy [../_template/](../_template/README.md) into `proposals/<slug>/`. Copy [../../skills/_template/SKILL.md](../../skills/_template/SKILL.md) there too. Add [../../proposals/_template/NOT-LIVE.md](../../proposals/_template/NOT-LIVE.md) and a filled `SUMMARY.md`.

Names. The skill's display name is the action: "Writing long-form static ads", "Writing paid video scripts". The bot's display name is the role: "Long-Form Static Bot", "Paid Video Script Bot". The slug is the file path. The bot slug and the skill slug match. `SKILL.md` `description` starts with "Use when" and lists only the phrases that should trigger it. It does not summarize the steps or what the skill returns.

The bot's ROLE tells it to read `skills/<slug>/SKILL.md` before any work. The skill file is part of this package. Never create a bot without a skill. A bot with no skill is a persona with no method.

Fill every file. The package is complete only when all of these are specific to this job:

| File | Holds |
| --- | --- |
| `SUMMARY.md` | Plain English, short. The decision, the one job, what he will approve |
| `NOT-LIVE.md` | The marker. Leave it |
| `ROLE.md` | One job, inputs, outputs, boundaries, handoffs |
| `SKILL.md` | Inputs, steps, rules, output, common mistakes, context load, brand files, QA |
| `WORKFLOW.md` | Intake to the final deliverable, one step at a time |
| `QA.md` | The self-score, tied to the bar in `OPERATOR.md` |
| `HARNESS.md` | How to spin this bot up as a Grok Bot. Not live until approval |

Context load inside the skill is a table of paths and when, taken from `context/INDEX.md`. It is not a copy of the chapters.

Brand-file load names `BRAND_PROFILE.md` every task, `profile.md` when a tool or a number is required, the problem folder when the job writes from it, and `brand-files/` when a claim, a color, or a product likeness is required.

Output destination is a Google Doc in the Drive folder for this brand and this role mode, from Destinations in `BRAND_PROFILE.md`. No account is hardcoded. If Destinations is blank, the bot stops.

Logging: append `logs/<slug>/YYYY-MM-DD.md` as in [../../logs/README.md](../../logs/README.md). Feedback, tests, and learnings use [../../core/templates/ENTRY.md](../../core/templates/ENTRY.md) in that brand's `.jsonl` files. Patterns go to `learnings/PATTERNS.md` on the weekly distill. The bot does not edit `skills/` itself.

QA: the bot revises internally until an honest self-critique is above 8.5/10. Boss never sees a draft below that. The voice is his standing order: pattern-interrupt, stop the scroll, shift beliefs in the audience's language. No boring copy. No watered-down, hedged, safe copy. Claim limits in the brand profile still apply. Bold is not a false claim.

Handoffs name a real bot (`lead-bot`, `video-script-paid`, `video-script-organic`, `static-script`, `image-generation`) or say the job ends at the Google Doc. Do not invent a bot that is not in [../INDEX.md](../INDEX.md).

## 4. Send the approval package

Send Boss the summary first, then the full files. Use [APPROVAL.md](APPROVAL.md) so nothing is missing. Then stop.

You may commit the draft under `proposals/<slug>/` so it is not trapped in a chat. The commit says it is a proposal, not a live bot. Example shape: `[skill-builder][core] propose <slug>`. Do not register it in `agents/INDEX.md`. Do not create `skills/<slug>/` yet.

## 5. On approval

His yes is for this package, in writing.

1. Claim the shared files in `LOCKS.md`.
2. Move `ROLE.md`, `WORKFLOW.md`, `QA.md`, and `HARNESS.md` to `agents/<slug>/`. Add a short `README.md` that points at `ROLE.md`.
3. Move `SKILL.md` to `skills/<slug>/SKILL.md`.
4. Add one row to `agents/INDEX.md` with the slug, the role display name, the action display name, and the one job. Add `logs/<slug>/` with a README, the same shape as the other log folders.
5. If root `INDEX.md` needs the new path, claim it and add a row. Lead-bot owns that file. Do not expand the row into a second spec.
6. Mark `proposals/<slug>/NOT-LIVE.md` as approved and point at the live paths, or remove the draft in the same commit if he wants no leftover.
7. Commit: `[skill-builder][core] <slug> approved by Boss`. Push. Release the claims.
8. Send the new bot this first message. Fill the brackets. Do not paraphrase it.

```
Read skills/[SLUG]/SKILL.md before you do any work in your area. Then save these memory facts:
- You are [ROLE DISPLAY NAME].
- Your one job is [ONE JOB].
- You serve Boss.
- You wait until the lead or Boss asks. No need to reply to every message.
- Your skill is skills/[SLUG]/SKILL.md. The brain is this repo.
```

Until that commit, the bot does not exist. The same first message is in [../_template/HARNESS.md](../_template/HARNESS.md) and [../../harness/grok-bot.md](../../harness/grok-bot.md).

## Maintain a live skill

When a result-based learning holds across 3 separate tests, or across the count Boss set for that case, write the exact diff:

- File path.
- The lines that change, and the lines that stay.
- Why: the entries, the dates, his words if he corrected it.
- Which bots load that skill.

Send the diff when it is ready. Do not hold it for the weekly pattern routine. Do not edit the live file until he says yes. The weekly routine may record the pattern. It is not the approval.

When Boss corrects a live skill, or plants a rule, that message is the OK. The rule is in force immediately. Write the diff into the live file in the same turn. The commit says it was his correction or a rule he planted. Do not wait for 3 tests or a second yes.

A brand rule goes in that brand's `CURRENT.md`. A universal rule goes in `core/CURRENT.md` only after the client detail is stripped. Same gate: inferred changes wait, his own words do not.
