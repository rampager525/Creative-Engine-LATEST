# Skills

Portable skills, in the open Agent Skills shape. This folder is the source copy. A harness may sync from it. It does not get its own version of a skill.

No skills are written yet. The only file to copy from is [_template/SKILL.md](_template/SKILL.md).

## How a skill gets here

One bot, one skill, same slug.

1. Skill Builder writes the full package under `proposals/<slug>/`. That folder is not live.
2. Boss approves the package.
3. Skill Builder adds `skills/<slug>/SKILL.md` and `agents/<slug>/`, registers the bot, and the commit says he approved it.

Until that yes, this folder does not change. A direct correction is the yes for a live skill that already exists: the diff is written when he says it. Editing a skill here and "syncing later" is not allowed. The repo changes when he approves, not after the live harness does.

A skill holds no brand constants. It reads the active brand profile for facts. It follows [PROTOCOL.md](../PROTOCOL.md) instead of restating the whole start and end routine.

## Planned, not written

Named so they are not forgotten. Do not create them until he approves a proposal.

- `concept-extraction` — one reference in, its structure, and a first draft
- `concept-extraction-optimize` — a beat-by-beat pass on a draft he has seen
- `brief-to-gdoc` — an approved brief becomes one Google Doc in that brand's Destinations
- Static prompt and QA skills, for image-generation, once he wants renders in production
- `onboard-operator` and `onboard-brand` — fill `OPERATOR.md` and a brand folder from his answers

A swipe-file skill and an evergreen-ads skill are out of scope until he asks. He supplies the one reference himself.
