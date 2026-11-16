# Routines

Harness-agnostic specs. A routine is a schedule plus the work below. Nothing here is installed. Cron is his to set. Do not assume a clock time.

The repo copy is the source. Recreate the schedule in a harness from this file. A weekly check that the live schedule still matches this file is future work.

## Weekly pattern routine

**Purpose.** Distill the week's logs into patterns with evidence. This pass writes the patterns down. It is not the approval meeting. His direct corrections are already rules and do not wait for it.

**Schedule.** [OWNER FILLS IN]. Example shape only, not a decision: `0 7 * * 1`.

**Reads.** `logs/` since the last run. Each active brand's `feedback.jsonl`, `tests.jsonl`, and `learnings.jsonl`. `core/CURRENT.md`. `learnings/PATTERNS.md`.

**Does.**

1. Group repeated corrections and repeated results. Quote his corrections verbatim.
2. Append patterns to `learnings/PATTERNS.md` with the evidence (which entries, which dates). A result-based pattern needs 3 separate tests, unless he set a different count for that case. His direct correction is already a rule. Record his words. Do not hold them for this run.
3. Sort each item: universal, rewritten with no client detail, or brand-specific, staying in that brand.
4. Propose skill or `CURRENT.md` changes in the "Proposed skill changes" section. Include the decision map: input, context, output, where it goes.
5. Write any new proposal into `learnings/PATTERNS.md` with the evidence. Bring it to him when it is ready, including mid-week. Do not save it for this pass.

**Does not.** Edit `skills/`, `core/CURRENT.md`, or a brand `CURRENT.md`. Inferred rules wait for his approval. A direct correction or a rule he planted is already approved and is written when he says it, not at this meeting. Skill Builder writes those files.

**Owner of the run.** skill-builder.

## Monthly brain audit

**Purpose.** Report whether the brain is getting sharper or just heavier.

**Schedule.** [OWNER FILLS IN]. Example shape only, not a decision: `0 7 1 * *`.

**Reads.** The index, `core/CURRENT.md`, each brand `CURRENT.md`, `skills/`, `learnings/PATTERNS.md`, and the last month of logs.

**Reports.**

- Files nothing points to, and index rows whose files are missing.
- Rules that contradict each other, or contradict a newer correction.
- Skills never loaded since the last audit.
- Whether revision rounds and, once test logs exist, win rate are moving. If the numbers are not in the logs, say they are missing. Do not estimate them.

**Does not.** Delete or rewrite rules. He decides what the clean-out will remove. The clean-out routine itself is not built.

**Owner of the run.** skill-builder, delivered through lead-bot as one answer.
