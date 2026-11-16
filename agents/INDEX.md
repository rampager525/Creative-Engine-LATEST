# Agents

One job per bot. The owner talks only to lead-bot. Specialists wait until lead-bot asks. Specs are in each `ROLE.md`. They are not finished system prompts. A harness writes the prompt from the spec.

Phase 1 is words plus static renders. No bot here does market research. The owner brings the one reference himself.

## Phase 1

| Bot | One job |
| --- | --- |
| [lead-bot](lead-bot/ROLE.md) | The bot he talks to. Routes, reviews, returns one answer |
| [skill-builder](skill-builder/ROLE.md) | Bot factory. Also called Workflow Builder. One bot, one skill. Nothing goes live until Boss approves |
| [video-script-paid](video-script-paid/ROLE.md) | Paid ad scripts, format taken from his reference |
| [video-script-organic](video-script-organic/ROLE.md) | Organic short-form scripts, format taken from his reference |
| [static-script](static-script/ROLE.md) | Static concepts and the copy on them |
| [image-generation](image-generation/ROLE.md) | Renders an approved static script through kie.ai |

## Later, not built

One line each. Do not invent a `ROLE.md` for these until he asks.

- research — sources, customer language, and competitor ads. He does this himself for now.
- video — turns an approved script into a finished video.
- landing-page — landing pages and product pages. Strategist mode delivers drafts. Founder mode may publish, once this bot exists, and only after he approves.
- media-buyer — reads results and, in founder mode, prepares paused launches. Client strategist mode never spends.
