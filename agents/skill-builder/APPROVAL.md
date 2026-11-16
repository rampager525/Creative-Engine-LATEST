# Approval checklist

Use this before a package goes to Boss, and again before anything becomes live. A missing line means it is not ready. Send it anyway only if Boss told you to show a partial.

## New bot

- [ ] One job, one sentence. A second job is not hiding in the workflow.
- [ ] One skill, same slug as the bot. No skill-only playbook.
- [ ] Skill display name is the action (`Writing paid video scripts`). Bot display name is the role (`Paid Video Script Bot`).
- [ ] `description` starts with "Use when" and lists trigger phrases only. It does not summarize the steps or the output.
- [ ] `ROLE.md` says the bot reads `skills/<slug>/SKILL.md` before any work. The skill file is in the package. A bot with no skill is a persona with no method.
- [ ] The ask was ambiguous and you asked, or it was clear and you decided. The summary says which.
- [ ] `proposals/<slug>/NOT-LIVE.md` is present. Nothing for this slug exists yet under `agents/` or `skills/`.
- [ ] `SUMMARY.md` is short and plain. The full files are attached, not replaced by the summary.
- [ ] `ROLE.md` has job, inputs, outputs, and boundaries.
- [ ] `SKILL.md` has inputs, steps, rules, output, and common mistakes.
- [ ] `WORKFLOW.md` runs from intake to the final deliverable.
- [ ] Context load lists chapter paths and when. It does not paste or flatten the chapters.
- [ ] Brand files are named, with the moment each is read. Blank fields stop the bot.
- [ ] `QA.md` uses the bar in `OPERATOR.md`: above 8.5/10 before he sees it, 8 or 9 of 10 need no edits, his standing order on voice, claims only from the PDP or landing page.
- [ ] Handoffs name a bot in `agents/INDEX.md`, or say the job ends at the Google Doc.
- [ ] The skill loads Compliance first when that file exists, and treats it as binding over the Strategist Brief, avatars, Copy Blocks, PDP claims, and reference ads. Then the Strategist Brief, the relevant Core Avatar, the Core Wound, the Copy Blocks, and the PDP, in full, plus living memory only if the folder exists. Proof is only what is on the PDP or lander, and only where Compliance allows it. The bot does not invent a compliance doc.
- [ ] Destination is a Google Doc in the Gmail account and folder in that brand's `destination.md`. There is no default account.
- [ ] Logging points at `logs/<slug>/` and the standard entry. The bot does not edit `skills/` itself.
- [ ] No invented claims, proof, or brand facts. No secrets. The text that will be published has no brand constants, account IDs, channels, or secrets.
- [ ] On approval the repo file is written first, then that same text is published to the Grok Bot shared skill library, or to that harness's skill system. The repo is the master.
- [ ] Research stays with Boss. The bot takes the one reference he hands over.
- [ ] A script bot is built from the copywriting workflow Boss walked through. Cam's swipe-the-skeleton method is only a rough reference, about 80% similar, not a template that was copied literally.
- [ ] If the skill is large, it is one parent skill that calls sub-skills. Each sub-skill uses the template and is named for its action. Still one bot.
- [ ] If this is the image-generation skill, it locks the product and copies the packaging exactly, never alters logos, pins one kie.ai model by name, quotes the on-image text, changes only scene, people, and lighting, and approves cost before generation.
- [ ] `HARNESS.md` says how to spin the bot up as a Grok Bot, and it is not applied until he approves.
- [ ] The first message is in the package, filled, and matches this template. Brackets are filled. The wording is not paraphrased.

```
Read skills/[SLUG]/SKILL.md before you do any work in your area. Then save these memory facts:
- You are [ROLE DISPLAY NAME].
- Your one job is [ONE JOB].
- You serve Boss.
- You wait until the lead or Boss asks. No need to reply to every message.
- Your skill is skills/[SLUG]/SKILL.md. The brain is this repo.
```

Stop after you send this. His yes is what allows step 5 of [WORKFLOW.md](WORKFLOW.md).

## Live skill change

- [ ] The diff names the file, the lines, and what stays.
- [ ] Reasoning is attached: 3 tests (or his count), with dates, or his correction quoted.
- [ ] Inferred change: you are waiting. The live file is untouched.
- [ ] Direct correction or a rule he planted: you are writing it now, and the commit says so.
- [ ] The repo file and the library copy both get the diff. If they differ, the repo wins and the library is re-synced.
- [ ] A house rule from Boss is in every relevant live skill and in the templates. The list of every skill changed is in the package.
- [ ] A universal lesson has no client names, products, numbers, or quotes.
