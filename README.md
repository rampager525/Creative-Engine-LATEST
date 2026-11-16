# Brain

A private, brand-agnostic brain for a team of single-job bots that write ad scripts and static ads for e-commerce brands. The repo is the source of truth. A harness (Grok Bot, Claude Code, Hermes, or another) only runs it.

The owner is a direct-response creative strategist. He works client brands in **client strategist** mode and his own brand in **founder / operator** mode. The first test brand is [PureFlow](brands/pureflow/README.md): Emergency Water Filter Straw, no ads launched yet. Its own README sets how the compliance doc takes precedence. That rule is not universal.

## Start here

1. Read [PROTOCOL.md](PROTOCOL.md). That is how every bot starts and ends a task.
2. Read [OPERATOR.md](OPERATOR.md). It is filled. Brand folders still have `[OWNER FILLS IN]` lines. Leave a line blank rather than guess.
3. When a brand is ready, copy [brands/_template](brands/_template) to `brands/<slug>` and fill it. Keep real brand facts out of `_template`.
4. Point the harness at this repo: [harness/grok-bot.md](harness/grok-bot.md), [AGENTS.md](AGENTS.md), or [CLAUDE.md](CLAUDE.md). They all follow the same protocol.
5. Talk to the lead bot. It does simple work itself and pulls a specialist only when the job needs one.

The map of every file is [INDEX.md](INDEX.md).

## How a task runs

Pull the repo. Read the bot's role, the operator file, the active brand's index, and only what that index points to. Do the job. Append a run log, update the index, commit as `[bot][brand] what changed`, and push.

Scripts start from one reference ad or organic video the owner hands over. The bot swipes that skeleton and narrative structure. He does the creative research himself for now.

Approved briefs and scripts go to Google Docs, in the Gmail account and folder in that brand's `destination.md`. Static images are rendered with kie.ai. Keys stay in a vault he owns.

## What lives where

| Path | Holds |
| --- | --- |
| [OPERATOR.md](OPERATOR.md) | Who he is to the bots, role modes, founding principles, approval rules |
| [agents/](agents/INDEX.md) | One spec per bot |
| [skills/](skills/README.md) | Portable skills. None live yet. One bot, one skill. Changes need his approval |
| [core/](core/README.md) | Universal rules in force, and lessons with no client detail |
| [context/](context/README.md) | His universal craft docs, when he adds them |
| [brands/](brands/README.md) | One folder per brand. Template, plus PureFlow as the first test brand |
| [logs/](logs/README.md) | Append-only run logs, one folder per bot |
| [learnings/](learnings/PATTERNS.md) | Weekly patterns, with evidence |
| [routines/](routines/README.md) | Planned weekly pattern routine and monthly audit |
| [tools/](tools/README.md) | Tool adapters. Readme only for now |
| [harness/](harness/README.md) | How each harness loads this repo |
| [resources/](resources/README.md) | Appendix of learning links Boss has shared. Not the method |

## Not in this repo

Secrets, API keys, personal machine paths, and brand facts. Credentials live in a password manager he owns and, when a bot must use one, in that harness's vault. The brand `INDEX.md` stores the vault label, never the secret.
