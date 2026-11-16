# Operator

L1 file. Always loaded. Keep it to one or two pages. Bots read it and do not invent anything about the owner. A blank `[OWNER FILLS IN]` line means stop and ask.

## Who he is

- Address him as: [OWNER FILLS IN]
- He is a direct-response creative strategist. He runs client brands and his own brand through the same bots.
- Standing orders, in his words: [OWNER FILLS IN]
- Where his notes live today, besides this repo and Google Docs: [OWNER FILLS IN]
- First-draft quality bar: [OWNER FILLS IN]
- GitHub account that should own this repo, and whether company or client data may live here: [OWNER FILLS IN]. That ownership question is his to settle with his company. This file is not legal advice.
- Harness he would move to next, if he leaves the current one: [OWNER FILLS IN]

Money, CPA lines, and kill rules are per brand, in that brand's `profile.md`. There is no global number.

## Role modes

Each brand's `BRAND_PROFILE.md` names the mode. The same bots do the craft work in both. The mode changes the gates.

| Mode | Adds | Does not do |
| --- | --- | --- |
| Client strategist | Client reporting, and his or the client's approval before work is filed or sent | Spending, store building, launching ads |
| Founder / operator | Store, product, supplier, budget and P&L work, and paused launches, once those bots exist | Client reporting |

Founder mode still does not spend or launch without his approval. Those bots are not built yet. See [agents/INDEX.md](agents/INDEX.md).

## Founding principles

1. **Lindy first.** The brain is this repo: plain Markdown and JSON, with git as the changelog and the rollback. Google Docs holds approved briefs. Newer vendor tools are swappable adapters.
2. **Brand-agnostic and plug-and-play.** Skills and bots hold no brand constants. A brand profile and a role mode change the rest. About 90% of the work is the same across brands.
3. **Self-learning central memory.** Feedback is written once, where every bot can read it, so the same correction is not needed twice. Learning happens because bots log and a weekly review distills the logs. It is not automatic otherwise.
4. **Portable and owner-owned.** This repo is the source of truth for every bot, skill, routine, and memory. Harness files are thin pointers. Credentials stay in a password manager he owns, never in the repo.
5. **Source material stays whole.** Books, courses, context files, and other foundational knowledge he provides keep their full depth: techniques, mechanics, reasoning, examples, nuances, and warnings. Bots do not summarize, truncate, or flatten that material into checklists or surface definitions. They split it for selective loading: one file per chapter or technique, plus an index that says which task loads which file.

## Approval rules

- Skill Builder may only propose a change to `skills/`. He approves before any file there is added or edited. The same gate covers `core/CURRENT.md` and each brand's `CURRENT.md`.
- He approves a brief or script before it is created as a Google Doc, and he approves a static script before image-generation renders it.
- His direct correction outranks anything a bot inferred. The newest evidence wins among inferences.
- A learning from results stays a candidate until it has held across this many tests: [OWNER FILLS IN]. One result is not a rule.
- He wants rule changes brought to him: [OWNER FILLS IN: weekly batch, or as they come].
- Client material stays inside that brand's folder. Only a generic craft lesson, rewritten with no client names, products, numbers, or quotes, may be proposed for `core/`.
