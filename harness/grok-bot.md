# Grok Bot

Grok Bot is one harness. The brain is this repo. Losing the account should not lose the system: clone the repo and follow [docs/SETUP-NEW-HARNESS.md](../docs/SETUP-NEW-HARNESS.md).

## What the bot loads

- [PROTOCOL.md](../PROTOCOL.md) at the start and end of every task.
- Its [agents/](../agents/INDEX.md) `ROLE.md`.
- A skill from `skills/` only when the task calls for it, and only after that skill exists. None exist yet. GitHub is the master copy. On Boss's approval, Skill Builder also publishes that generic text into the Grok Bot shared skill library so every bot can load it natively. No brand constants, account IDs, channels, or secrets in that copy. If the library and the repo differ, the repo wins and the library is re-synced.
- When a bot has `agents/<bot>/HARNESS.md`, that note is how to spin that one bot up. It is written only after Boss approves the bot. Do not load `proposals/`.

Do not paste those files into Grok Bot's built-in memory. Memory holds pointers: this repo, the active brand slug, and the active role mode. On "switch to brand `<slug>`", set the pointers from `brands/<slug>/INDEX.md` and confirm the role mode and the destination back to him.

## Tools

Roles name generic actions. Map them to Grok Bot connectors in the harness, not in the role file.

- Repo: git pull, commit, push.
- Approved briefs and scripts: Google Docs, in the Gmail account and folder in that brand's `destination.md`. There is no default account.
- Static renders: kie.ai. The key is a vault secret. The model is the one pinned in the image-generation skill.

GetHookd is the only ad spy, and he uses it himself for now. Do not connect a second spy. Do not call GetHookd from a bot until he asks.

## Prompting

One bot, one job. He talks to lead-bot. Load the short L1 files, then only what `INDEX.md` names. A long paste of the repo makes the memory lossy.

## Group chat setup

Paste one of these when the bot is created in a Grok Bot group. Lead gets the first. Every other bot gets the second. Do not paraphrase them.

Lead bot:

```
You're the lead for this team. Boss talks to you instead of the whole group. Handle simple tasks yourself. Bring in another bot only when its expertise is needed. Give it the context and a clear task. Review what comes back, then bring Boss one answer. Don't ask every bot for an opinion on every task.
```

Any other bot:

```
Wait until the lead or Boss asks you for something. No need to reply to every message.
```

## First message

After a bot is spun up, send this once. Fill the brackets. Do not paraphrase it. The same block is in each bot's `HARNESS.md`.

```
Read skills/[SLUG]/SKILL.md before you do any work in your area. Then save these memory facts:
- You are [ROLE DISPLAY NAME].
- Your one job is [ONE JOB].
- You serve Boss.
- You wait until the lead or Boss asks. No need to reply to every message.
- Your skill is skills/[SLUG]/SKILL.md. The brain is this repo.
```

A later weekly check should diff the live Grok Bot setup against this repo and flag drift. The repo wins. That check is not built.
