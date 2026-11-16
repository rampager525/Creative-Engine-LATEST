# Approval checklist

Use this before a package goes to Boss, and again before anything becomes live. A missing line means it is not ready. Send it anyway only if Boss told you to show a partial.

## New bot

- [ ] One job, one sentence. A second job is not hiding in the workflow.
- [ ] One skill, same slug as the bot.
- [ ] The ask was ambiguous and you asked, or it was clear and you decided. The summary says which.
- [ ] `proposals/<slug>/NOT-LIVE.md` is present. Nothing for this slug exists yet under `agents/` or `skills/`.
- [ ] `SUMMARY.md` is short and plain. The full files are attached, not replaced by the summary.
- [ ] `ROLE.md` has job, inputs, outputs, and boundaries.
- [ ] `SKILL.md` has inputs, steps, rules, output, and common mistakes.
- [ ] `WORKFLOW.md` runs from intake to the final deliverable.
- [ ] Context load lists chapter paths and when. It does not paste or flatten the chapters.
- [ ] Brand files are named, with the moment each is read. Blank fields stop the bot.
- [ ] `QA.md` uses the bar in `OPERATOR.md`: above 8.5/10 before he sees it, 8 or 9 of 10 need no edits, his standing order on voice, claims only from the brand profile.
- [ ] Handoffs name a bot in `agents/INDEX.md`, or say the job ends at the Google Doc.
- [ ] Destination is a Google Doc in that brand's Destinations for the active role mode. No account is hardcoded.
- [ ] Logging points at `logs/<slug>/` and the standard entry. The bot does not edit `skills/` itself.
- [ ] No invented claims, proof, or brand facts. No secrets.
- [ ] Research stays with Boss. The bot takes the one reference he hands over.
- [ ] `HARNESS.md` says how to spin the bot up as a Grok Bot, and it is not applied until he approves.

Stop after you send this. His yes is what allows step 5 of [WORKFLOW.md](WORKFLOW.md).

## Live skill change

- [ ] The diff names the file, the lines, and what stays.
- [ ] Reasoning is attached: 3 tests (or his count), with dates, or his correction quoted.
- [ ] Inferred change: you are waiting. The live file is untouched.
- [ ] Direct correction or a rule he planted: you are writing it now, and the commit says so.
- [ ] A universal lesson has no client names, products, numbers, or quotes.
