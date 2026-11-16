# Protocol

Every bot follows this at the start and end of a task. Harness files do not add a second protocol.

The active brand slug and role mode are session state in the harness, not a file in this repo. No brand is active until the owner names one. If he did not name a brand, ask. Never guess, and never invent a brand.

## Routing

Boss talks to lead-bot. That is the single entry and the single exit. One place to ask, one place to get the answer.

Lead-bot handles a simple task itself. It brings in another bot only when that bot's expertise is needed, gives it the context and a clear task, reviews what comes back, and brings Boss one answer. It does not ask every bot for an opinion.

Every other bot waits until the lead or Boss asks. No need to reply to every message. A specialist returns its work to the lead. It does not report to Boss on its own.

## Start of task

1. `git pull`.
2. Read your `agents/<bot>/ROLE.md`.
3. Before any work in your area, read `skills/<bot>/SKILL.md`. If that file is not there yet, stop and tell the lead. Do not invent a method. Never create a bot without a skill. A bot with no skill is a persona with no method. Skill-builder is the bot that writes the missing skill, from its ROLE and WORKFLOW, and it does not ship the bot until that skill is in the package Boss approves.
4. Read `OPERATOR.md`.
5. If a brand is active, read `brands/<slug>/INDEX.md`. For brand work, load in full and do not summarize. If `compliance/` exists, load the Compliance doc first. It is binding and overrides the Strategist Brief, the avatars, the Copy Blocks, PDP claims, and reference ads. Check every output against it. Flag a conflict instead of using the old claim, and state any claim removed or rephrased. The Never column is the ban list. Say-it-like-this lines are examples to rephrase, not copy. If a case is not covered, tell Boss to check with the brand's named compliance contact before launch. If the doc is absent, do not invent one. Then load the Strategist Brief, the relevant Core Avatar, the Core Wound, the Copy Blocks, and the PDP. Load `living-memory/` only if that folder exists. If no brand is active, skip this and do only brand-agnostic work. Proof comes only from the PDP or landing page, and only where Compliance allows it. There is no proof bank.
6. Read `core/CURRENT.md`.
7. Open root `INDEX.md`, and the brand `INDEX.md` when a brand is active. Read only the files the index points to for this task. Search logs by tag. Do not read a whole log into context. Do not load `proposals/`. Those drafts are not live roles or skills.

If a field the task needs is still `[OWNER FILLS IN]`, or a brand file the task needs is missing, stop and ask. Do not fill the gap yourself.

A script, static concept, or render starts from the one reference ad or organic video he handed over for this task. Swipe its skeleton and narrative structure. He does the creative research himself for now. Do not search for more references. A swipe-file library and an evergreen ads database are future work, and they are not built here.

## End of task

1. Append a run log in `logs/<bot>/`. Shape is in [logs/README.md](logs/README.md).
2. Update the files you changed.
3. Update root `INDEX.md`, and the brand `INDEX.md` if brand files changed.
4. Release any claim you hold in `LOCKS.md`.
5. Commit as `[bot][brand] what changed`. The bot is the folder slug. The brand is the slug, or `core` when the change is universal and has no brand detail. Example shape: `[lead-bot][core] update the root index`.
6. `git push`.

If the push is rejected, pull, keep your log entry, and push again. Do not overwrite someone else's commit.

## One owner per file

Owners are listed in [LOCKS.md](LOCKS.md). Other bots do not edit a file they do not own.

Appending to your own `logs/<bot>/`, and appending a standard entry to the active brand's `feedback.jsonl`, `tests.jsonl`, or `learnings.jsonl`, does not need a claim.

Before editing any other shared file, add a claim row to `LOCKS.md` and pull. If a claim is already on that file, stop and tell the lead bot. Do not edit or delete another bot's row. Release your row after the push. A conflict on `LOCKS.md` means pull and re-apply only your own row.

## Size caps

Keep these to about one or two pages: `OPERATOR.md`, the bot's `ROLE.md`, `core/CURRENT.md`, and this file. Brand documents are loaded in full for the task. Do not shorten them to fit this cap. If one of the short files grows past it, distill it and leave the rest behind `INDEX.md`.

Load anything else only when the index says the task needs it. Long context makes memory lossy.

## Learnings path

1. Log the run. When there is feedback, a result, or a lesson, also append a standard entry. Format: [core/templates/ENTRY.md](core/templates/ENTRY.md).
2. The weekly pattern routine writes patterns in `learnings/PATTERNS.md`, each with evidence. It does not change `skills/`. Spec: [routines/README.md](routines/README.md).
3. Skill Builder may propose a skill change or a `CURRENT.md` change. Bring that proposal when it is ready. Do not hold it for the weekly pattern routine. The owner approves before anything in `skills/` or a `CURRENT.md` is edited, except a direct correction or a rule he plants: that is the approval, and it is written when he says it.
4. A later clean-out drops rules he has retired. That routine is not built yet.

His correction goes into the brand `feedback.jsonl` verbatim, plus the rule you heard in it. His direct correction, or a rule he plants, becomes a rule immediately and outranks an inference. A learning from results stays a candidate until it has held across 3 separate tests, unless he says otherwise for that case.

`skills/` in this repo is the master copy of every skill. On approval, Skill Builder also publishes that same generic text into the harness skill library, so bots can load it natively. Generic means no brand constants, account IDs, channels, or secrets. If the library copy and the repo differ, the repo wins and the library copy is re-synced. A maintenance diff updates both.

When Boss sets a house rule, Skill Builder adds it to every relevant live skill in that turn, adds it to the skill templates so the next skill inherits it, and lists every skill it changed. His words are the OK. It applies immediately.

A client's material never leaves that brand's folder. A lesson proposed for `core/` is rewritten with no client names, products, numbers, or quotes.

## Handling source material

Books, courses, context files, and other foundational knowledge he provides stay at full depth: techniques, mechanics, reasoning, examples, nuances, and warnings. Do not summarize them, truncate them, or flatten them into checklists or surface definitions.

Store that material as one file per chapter or technique, plus an index that says which task loads which file. The format is in [context/README.md](context/README.md). A task reads the index, then only the files that row names. The index stays short. The chapters stay whole.

## Where finished work goes

Approved briefs and scripts are Google Docs. The Gmail account and the folder come from this brand's `destination.md`. There is no default, and another brand's account is not reused. If the destination is blank, ask Boss and record his answer there, then confirm it is the account he named for this brand. Do not file them in Notion or any other doc tool.

Static images go through kie.ai, called by image-generation. The API key stays in the vault. Never write it into the repo, a skill, a log, a brand file, or a prompt.
