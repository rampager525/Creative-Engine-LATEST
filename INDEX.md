# Index

Root map. Update it when a file is added, moved, or retired. Load a file only when this map, or the active brand's index, says the task needs it.

Always read, every task: [PROTOCOL.md](PROTOCOL.md), your `agents/<bot>/ROLE.md`, [OPERATOR.md](OPERATOR.md), and [core/CURRENT.md](core/CURRENT.md). When a brand is active, read its `INDEX.md`, then the brand documents the task needs, in full, in the order that index gives.

## Root

| Path | What it is | Read when |
| --- | --- | --- |
| [README.md](README.md) | What this repo is and where to start | A person is new, or a bot is unsure what the repo is |
| [OPERATOR.md](OPERATOR.md) | Owner, role modes, principles, approvals | Every task |
| [PROTOCOL.md](PROTOCOL.md) | Start of task, end of task, locks, size, learnings | Every task |
| [LOCKS.md](LOCKS.md) | File owners and live claims | Before editing a shared file |
| [AGENTS.md](AGENTS.md) | Pointer for harnesses that read it | Never as a second protocol |
| [CLAUDE.md](CLAUDE.md) | Pointer for Claude Code | Never as a second protocol |
| [.env.example](.env.example) | Variable names only | Setting up a harness |
| [.gitignore](.gitignore) | Blocks secrets | — |

## Folders

| Path | What it is | Read when |
| --- | --- | --- |
| [agents/](agents/INDEX.md) | Phase 1 bot specs, the new-bot blueprint, and a one-line list of later bots | Routing work, or editing a role |
| [skills/](skills/README.md) | Skill template only. No live skills yet. One bot, one skill | A skill is proposed or, later, run |
| [proposals/](proposals/README.md) | Draft bot packages. Not live | Skill Builder is drafting, or Boss is reviewing a package |
| [core/](core/README.md) | Universal rules and client-free lessons | Every task reads `core/CURRENT.md` only |
| [core/templates/ENTRY.md](core/templates/ENTRY.md) | Standard log entry | Writing feedback, tests, or learnings |
| [context/](context/README.md) | Craft context. Start at [context/INDEX.md](context/INDEX.md), then only the chapter it names | A script, static, or other writing task |
| [brands/](brands/README.md) | Brand folders. `_template`, plus [pureflow](brands/pureflow/README.md) | Onboarding, or a named brand |
| [logs/](logs/README.md) | Run logs per bot | End of task, or a weekly review |
| [learnings/PATTERNS.md](learnings/PATTERNS.md) | Weekly patterns with evidence | Writing a brief, or the weekly routine |
| [routines/](routines/README.md) | Weekly pattern routine and monthly audit, as specs | Running or changing a routine |
| [tools/](tools/README.md) | Tool list. No adapters yet | A task needs GetHookd, Google Docs, or kie.ai |
| [harness/](harness/README.md) | Per-harness pointer notes | Setting up or moving harness |
| [workflows/](workflows/README.md) | Phase 1 handoff | Lead bot is routing a script or static |
| [docs/](docs/README.md) | Architecture and the rebuild runbook | Changing the system, or moving harness |
| [resources/](resources/README.md) | Learning links Boss has shared. References, not instructions | He shares a link, or someone is looking up where a tutorial was used |

## Context

Two book sets, full depth. Load [context/INDEX.md](context/INDEX.md) and only the files it names for this task. Do not load either book whole.

- `context/breakthrough-advertising/` — Breakthrough Advertising
- `context/16-word-sales-letter/` — The 16-Word Sales Letter

## Brands in the repo

`brands/_template` is a blank form, not a brand. Do not log work against it.

[brands/pureflow](brands/pureflow/README.md) is the first test brand: Emergency Water Filter Straw. No ads have launched. Its README sets compliance precedence for this brand only: the compliance doc overrides the foundational docs on claims and wording, and the other docs still stand for strategy, psychology, avatars, and angles. The harness still has no brand selected until Boss says to switch. Do not treat PureFlow as the global current brand.

## Not built yet

Swipe-file library. Evergreen ads database. Any real skill. Scheduled routines (the specs exist). Research, video-production, landing-page, and media-buyer bots. Per-brand `library/` and `research/` archives. The image compositor and other files under `tools/`.
