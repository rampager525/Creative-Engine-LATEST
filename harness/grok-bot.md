# Grok Bot

Grok Bot is one harness. The brain is this repo. Losing the account should not lose the system: clone the repo and follow [docs/SETUP-NEW-HARNESS.md](../docs/SETUP-NEW-HARNESS.md).

## What the bot loads

- [PROTOCOL.md](../PROTOCOL.md) at the start and end of every task.
- Its [agents/](../agents/INDEX.md) `ROLE.md`.
- A skill from `skills/` only when the task calls for it, and only after that skill exists. None exist yet.
- When a bot has `agents/<bot>/HARNESS.md`, that note is how to spin that one bot up. It is written only after Boss approves the bot. Do not load `proposals/`.

Do not paste those files into Grok Bot's built-in memory. Memory holds pointers: this repo, the active brand slug, and the active role mode. On "switch to brand `<slug>`", set the pointers from `brands/<slug>/BRAND_PROFILE.md` and confirm them back to him.

## Tools

Roles name generic actions. Map them to Grok Bot connectors in the harness, not in the role file.

- Repo: git pull, commit, push.
- Approved briefs and scripts: Google Docs, in the Drive folder that brand's Destinations names.
- Static renders: kie.ai. The key is a vault secret. The model name comes from that brand's `brand-files/`.

GetHookd is the only ad spy, and he uses it himself for now. Do not connect a second spy. Do not call GetHookd from a bot until he asks.

## Prompting

One bot, one job. He talks to lead-bot. Load the short L1 files, then only what `INDEX.md` names. A long paste of the repo makes the memory lossy.

A later weekly check should diff the live Grok Bot setup against this repo and flag drift. The repo wins. That check is not built.
