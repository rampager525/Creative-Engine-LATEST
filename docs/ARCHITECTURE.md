# Architecture

The repo is the source of truth. A harness stores pointers only: which repo, which brand is active, which role mode. Pages or Obsidian, if he ever wants them, are views generated from the repo. They are not edited as the source.

## Four layers

| Layer | What | Where |
| --- | --- | --- |
| L1 Identity | Who he is, and what each bot does | `OPERATOR.md`, `agents/<bot>/ROLE.md` |
| L2 Runs | What was asked, which sources, what came out, what he approved and why | `logs/<bot>/` |
| L3 Patterns | Recurring lessons with evidence, and skill proposals | `learnings/PATTERNS.md` |
| L4 Documents | The rest of the brain, loaded through an index | This repo. Root `INDEX.md` and each brand `INDEX.md` |

L1 stays about one or two pages. L4 is read only when an index points at it.

## How a lesson moves

Run log, then a pattern with evidence, then a skill or `CURRENT.md` change he has approved. Skill Builder proposes. He decides. Git keeps the old version.

## Brands

One folder per brand, copied from `brands/_template`. The brand documents are the Strategist Brief, the Core Avatars, the Core Wound, the Copy Blocks, and the PDP, loaded in full. A Compliance doc is optional. Whether it takes precedence is the Compliance precedence line in that brand's README. Skills stay generic. Client material stays in that folder. `core/` receives only lessons rewritten with no client detail. The shared books stay in `context/`.

The active brand is not written into a global file. The harness session holds it, so the repo itself stays brand-agnostic.
