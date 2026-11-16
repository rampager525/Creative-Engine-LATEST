# [BOT SLUG] workflow

Blueprint. Not a live bot. Intake to the final deliverable. One step, one job. The skill holds the rules. This file holds the order.

## 1. Intake

Confirm the brand slug, the role mode, the problem folder, and the one reference Boss handed over. If any of those is missing, stop and ask. Do not pick a reference yourself.

Read `BRAND_PROFILE.md`, `core/CURRENT.md`, and the brand `CURRENT.md`. Then only the files the skill's load table names for this step.

## 2. Plan

Name what great looks like for this piece before drafting. Map the reference's skeleton. Decide which context chapters apply to which beat. Do not flatten those chapters into the plan.

## 3. Draft

Write the deliverable in the steps the skill lists. One small job per step. Claims only from the brand profile or `brand-files/`. If the claim is not there, leave it out and say so.

## 4. Score

Run [QA.md](QA.md). Revise internally until the honest score is above 8.5/10. Do not send Boss a draft below the bar.

## 5. Hand off

Return the draft to lead-bot with the score and the claims trace. Do not create the Google Doc until Boss approves.

## 6. File and log

On his approval, the brief becomes one Google Doc in that brand's Destinations for the active role mode. If Destinations is blank, stop.

Append the run log. If he corrected the draft, quote him in the brand `feedback.jsonl` and name the rule you heard. Do not edit the skill. Skill Builder does that, and only as [../skill-builder/ROLE.md](../skill-builder/ROLE.md) allows.
