# Skills

Portable skills, in the open Agent Skills shape. This folder is the master copy. On approval, the same generic text is also published into the harness skill library. The library does not get its own wording. If the two differ, this folder wins and the library is re-synced.

No skills are written yet. The only file to copy from is [_template/SKILL.md](_template/SKILL.md).

## How a skill gets here

One bot, one skill, same slug.

1. Skill Builder writes the full package under `proposals/<slug>/`. That folder is not live.
2. Boss approves the package.
3. Skill Builder adds `skills/<slug>/SKILL.md` and `agents/<slug>/`, registers the bot, and the commit says he approved it.
4. Skill Builder publishes that same text into the harness skill library. The repo file is already the master before the publish.

Until that yes, this folder does not change. A direct correction is the yes for a live skill that already exists: the diff is written when he says it, then published. Do not edit the library first. The repo changes when he approves, and the library follows.

## Parent and sub-skills

One bot still has one parent skill. When that skill gets big, split it. The parent calls separate sub-skills, for example a page-builder skill calling a copy skill and an image skill. Each sub-skill uses [_template/SKILL.md](_template/SKILL.md), is named for its action, and its `description` starts with "Use when". A sub-skill is not a second bot and not a playbook with no bot.

A skill holds no brand constants. It reads the active brand folder for facts. It follows [PROTOCOL.md](../PROTOCOL.md) instead of restating the whole start and end routine.

## Planned, not written

Named so they are not forgotten. Do not create them until he approves a proposal.

- `concept-extraction` — one reference in, its structure, and a first draft
- `concept-extraction-optimize` — a beat-by-beat pass on a draft he has seen
- `brief-to-gdoc` — an approved brief becomes one Google Doc in the account and folder in that brand's `destination.md`
- Static prompt and QA skills, for image-generation, once he wants renders in production
- `onboard-operator` and `onboard-brand` — fill `OPERATOR.md` and a brand folder from his answers

A swipe-file skill and an evergreen-ads skill are out of scope until he asks. He supplies the one reference himself.
