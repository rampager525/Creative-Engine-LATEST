# Logs

L2 memory. Dated, append-only run logs. One folder per bot. Not a dump of raw chats.

Each bot writes only in its own folder. Create `logs/<bot>/YYYY-MM-DD.md` on the first entry of that day, then append headings.

## Entry

```markdown
## HH:MM UTC — <task in a few words>

- Brand: `<slug>` or `core`
- Ask:
- Sources read:
- Output:
- Approval:
- Why:
- Proposed rule, if any:
```

Keep it to what the next bot needs. A full script can live here as the output of that run. This is not a swipe library and not an evergreen ads database. Do not index these files for browsing, and do not load them whole. Search by brand and tag when the weekly routine runs.

Phase 1 folders: `lead-bot`, `skill-builder`, `video-script-paid`, `video-script-organic`, `static-script`, `image-generation`.
