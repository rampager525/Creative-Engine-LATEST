# Context

Universal craft context from the owner. Brand-agnostic. A brand's own voice, claims, and offers stay in that brand's profile, not here.

Nothing is here yet. He will add it when he is ready. Do not draft it for him, and do not create empty files and fill them with a guessed philosophy.

Until a body of material exists, bots do not assume its contents. A task that needs it asks him, or proceeds from the brand profile and `core/CURRENT.md` only.

## Required format

Source material he provides — books, courses, context files, and other foundational knowledge — is stored here at full depth. This is the required shape for everything in `context/`.

- One file per chapter or technique. The file keeps the techniques, mechanics, reasoning, examples, nuances, and warnings.
- Do not summarize that file, truncate it, or flatten it into a checklist or a surface definition.
- One `INDEX.md` beside those files. The index is the only short file in the set. Each row names the file and which task loads it.
- A task reads the index, then only the files that row names. It does not load the whole body, and it does not substitute a summary for the file.

```
context/<topic>/INDEX.md
context/<topic>/<chapter-or-technique>.md
```

Planned bodies, not created until he provides the material:

- `creative-philosophy/` — how he thinks about direct-response creative
- `copywriting-frameworks/` — frameworks he actually uses
- `writing-voice/` — his voice when a brand voice is not the one speaking

Each of those is a folder in the shape above, not one flattened file.
