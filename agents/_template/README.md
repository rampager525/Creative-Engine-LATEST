# New-bot blueprint

Not a bot. Do not register `_template` in `agents/INDEX.md`. Skill Builder copies this folder into `proposals/<slug>/`, fills it, and leaves it there until Boss approves.

On approval the filled files move to `agents/<slug>/` and `skills/<slug>/`. Until that commit they are not live.

| File | Becomes |
| --- | --- |
| [ROLE.md](ROLE.md) | `agents/<slug>/ROLE.md` |
| [WORKFLOW.md](WORKFLOW.md) | `agents/<slug>/WORKFLOW.md` |
| [QA.md](QA.md) | `agents/<slug>/QA.md` |
| [HARNESS.md](HARNESS.md) | `agents/<slug>/HARNESS.md` |
| [../../skills/_template/SKILL.md](../../skills/_template/SKILL.md) | `skills/<slug>/SKILL.md` |

Also copy `proposals/_template/NOT-LIVE.md` and write a `SUMMARY.md`. The checklist is [../skill-builder/APPROVAL.md](../skill-builder/APPROVAL.md).

One bot, one skill, one slug. Brand facts stay in the brand profile. Context chapters are linked, not copied.
