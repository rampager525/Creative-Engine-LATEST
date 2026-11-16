# Locks

Who owns each file, and who has it claimed right now. Claims should be empty between tasks. Git history is the record of past claims.

## Owners

| Path | Owner | Everyone else |
| --- | --- | --- |
| `OPERATOR.md`, `PROTOCOL.md`, `README.md`, `AGENTS.md`, `CLAUDE.md` | Owner (human) | Read |
| `INDEX.md` | lead-bot | Claim, then edit, at the end of a task |
| `LOCKS.md` | lead-bot | Append or release only their own claim row |
| `core/CURRENT.md`, `core/learnings.jsonl` | skill-builder | Read. A write waits for the owner's approval |
| `skills/` | skill-builder | No writes until he approves a proposal. Then skill-builder writes |
| `agents/<bot>/ROLE.md` | Owner (human) | Skill-builder may propose in its run log. It does not edit the file until he approves |
| `learnings/PATTERNS.md` | skill-builder | Read |
| `logs/<bot>/` | That bot | Append only inside their own folder |
| `brands/<brand>/BRAND_PROFILE.md`, `profile.md`, `brand-files/` | Owner (human), with lead-bot during onboarding | Read. Stop when a field is blank |
| `brands/<brand>/CURRENT.md` | skill-builder | Read. A write waits for his approval |
| `brands/<brand>/feedback.jsonl`, `tests.jsonl`, `learnings.jsonl` | lead-bot | Any bot that did the work may append one standard entry |
| `brands/<brand>/problems/` | Owner (human) | A script bot may record the one reference he just handed over, and nothing else |
| `brands/<brand>/statics/register.md` | image-generation | Read. Append a row only after a render he approved |
| `brands/<brand>/INDEX.md` | lead-bot | Claim, then edit, at the end of a task |
| `brands/_template/` | Owner (human) | Read. Never put a real brand's facts here |

`_template` is not a brand.

## Active claims

| File | Bot | Started (UTC) | Task |
| --- | --- | --- | --- |
| — | — | — | — |

## How to claim

Add one row, commit, and pull before editing the file. If the file already has a row, stop. Release your row in the same commit as the work when you can, or in the next commit. Do not leave a claim sitting. Do not edit another bot's row.
