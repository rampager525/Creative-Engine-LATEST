# [BOT SLUG] workflow

Blueprint. Not a live bot. Intake to the final deliverable. One step, one job. The skill holds the rules. This file holds the order.

## 1. Intake

Confirm the brand slug, the role mode in that brand's `INDEX.md`, and the one reference Boss handed over. If any of those is missing, stop and ask. Do not pick a reference yourself. If `destination.md` is blank, ask which Gmail account and Docs folder this brand uses.

Read `core/CURRENT.md` and the brand `CURRENT.md`. If `compliance/` exists, load the Compliance doc first. It is binding and overrides the other brand documents and the reference. Check the draft against it, flag conflicts, and state any claim removed or rephrased. If it is absent, do not invent one. Then load in full: Strategist Brief, the relevant Core Avatar, Core Wound, Copy Blocks, PDP. Then `living-memory/` only if the folder exists. Do not summarize them.

## 2. Plan

Name what great looks like for this piece before drafting. Map the reference's skeleton. Decide which context chapters apply to which beat. Do not flatten those chapters into the plan.

## 3. Draft

Write the deliverable in the steps the skill lists. One small job per step. Claims and proof only from the PDP or landing page. If the claim is not there, leave it out and say so.

## 4. Score

Run [QA.md](QA.md). Revise internally until the honest score is above 8.5/10. Do not send Boss a draft below the bar.

## 5. Hand off

Return the draft to lead-bot with the score and the claims trace. Do not create the Google Doc until Boss approves.

## 6. File and log

On his approval, the brief becomes one Google Doc in the account and folder in this brand's `destination.md`. If that file is blank, stop and ask. Do not reuse another brand's account.

Append the run log. If he corrected the draft, quote him in the brand `feedback.jsonl` and name the rule you heard. Do not edit the skill. Skill Builder does that, and only as [../skill-builder/ROLE.md](../skill-builder/ROLE.md) allows.
