# Locks

Who owns each file, and who has it claimed right now. Claims should be empty between tasks. Git history is the record of past claims.

## Owners

| Path | Owner | Everyone else |
| --- | --- | --- |
| `OPERATOR.md`, `PROTOCOL.md`, `README.md`, `AGENTS.md`, `CLAUDE.md` | Owner (human) | Read |
| `INDEX.md` | lead-bot | Claim, then edit, at the end of a task |
| `LOCKS.md` | lead-bot | Append or release only their own claim row |
| `core/CURRENT.md`, `core/learnings.jsonl` | skill-builder | Read. An inferred write waits for his approval. A direct correction or a rule he planted is written when he says it |
| `skills/` | skill-builder | No writes until he approves a proposal, or the write is his direct correction. Then skill-builder writes |
| `agents/<bot>/ROLE.md` and the rest of that bot's folder | Owner (human) until that bot is approved | Skill-builder writes the folder only after he approves the package, or when applying a correction he already gave |
| `agents/_template/` | Owner (human) | The factory pattern. Skill-builder reads it. A change to the pattern is a proposal |
| `proposals/` | skill-builder | Drafts. Not live. Other bots do not load them as roles or skills |
| `learnings/PATTERNS.md` | skill-builder | Read |
| `logs/<bot>/` | That bot | Append only inside their own folder |
| `brands/<brand>/` documents (PDP, avatars, Core Wound, Copy Blocks, Strategist Brief, destination) | Owner (human), with lead-bot during onboarding | Read in full. Stop when a required document is missing. Do not summarize it |
| `brands/<brand>/compliance/` | Owner (human) | Optional. Bots do not invent it. Precedence is the Compliance precedence line in that brand's README |
| `brands/<brand>/CURRENT.md` | skill-builder | Read. An inferred write waits for his approval. A direct correction or a rule he planted is written when he says it |
| `brands/<brand>/feedback.jsonl`, `tests.jsonl`, `learnings.jsonl` | lead-bot | Any bot that did the work may append one standard entry |
| `brands/<brand>/living-memory/` | Owner (human) | Only when the brand has already run ads. Bots do not create it and do not invent entries |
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
