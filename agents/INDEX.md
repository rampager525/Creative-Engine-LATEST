# Agents

One job per bot. The owner talks only to lead-bot. Specialists wait until lead-bot asks. Specs are in each `ROLE.md`. They are not finished system prompts. A harness writes the prompt from the spec.

A bot's display name is its role. A skill's display name is the action. The slug is only the path, and the two slugs match. No skill file is live yet. The skill column is the name that file will carry. One bot, one skill. No skill-only playbook.

Phase 1 is words plus static renders. No bot here does market research. The owner brings the one reference himself.

## Phase 1

| Slug | Bot | Skill | One job |
| --- | --- | --- | --- |
| [lead-bot](lead-bot/ROLE.md) | Lead Bot | — | The bot he talks to. Routes, reviews, returns one answer. It has no craft skill. It points specialists at theirs |
| [skill-builder](skill-builder/ROLE.md) | Skill Builder | Building a bot from one skill | Bot factory. Also called Workflow Builder. Nothing goes live until Boss approves |
| [video-script-paid](video-script-paid/ROLE.md) | Paid Video Script Bot | Writing paid video scripts | Paid ad scripts, format taken from his reference |
| [video-script-organic](video-script-organic/ROLE.md) | Organic Video Script Bot | Writing organic short-form scripts | Organic short-form scripts, format taken from his reference |
| [static-script](static-script/ROLE.md) | Static Script Bot | Writing static ad concepts and copy | Static concepts and the copy on them |
| [image-generation](image-generation/ROLE.md) | Image Generation Bot | Rendering an approved static | Renders an approved static script through kie.ai |

## Later, not built

One line each. Do not invent a `ROLE.md` for these until he asks.

- research — sources, customer language, and competitor ads. He does this himself for now.
- video — turns an approved script into a finished video.
- landing-page — landing pages and product pages. Strategist mode delivers drafts. Founder mode may publish, once this bot exists, and only after he approves.
- media-buyer — reads results and, in founder mode, prepares paused launches. Client strategist mode never spends.
