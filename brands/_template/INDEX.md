# Brand index — template

Blank map for one brand. After you copy this folder, replace this title with the brand slug and keep the map current. Do not put real brand facts in `brands/_template`.

Always loaded: [BRAND_PROFILE.md](BRAND_PROFILE.md). Everything else is loaded only when the task needs it.

| Path | What it is | Read when |
| --- | --- | --- |
| [BRAND_PROFILE.md](BRAND_PROFILE.md) | Role mode, voice, claims, destinations. Short on purpose | Every task for this brand |
| [profile.md](profile.md) | Tools, vault labels, CPA, kill rules, accounts, naming | A task needs a tool, a number, or an account |
| [CURRENT.md](CURRENT.md) | Brand rules in force | Every task, after the profile. Empty until he approves a rule |
| [feedback.jsonl](feedback.jsonl) | His corrections, verbatim | A correction, or the weekly review |
| [tests.jsonl](tests.jsonl) | Spend, CPA, verdict | A result exists. No buyer bot yet, so this stays empty until he logs one |
| [learnings.jsonl](learnings.jsonl) | Brand lessons with evidence | Writing a brief, or the weekly review |
| [problems/](problems/README.md) | One folder per core buyer problem | A script or static for that problem |
| [statics/register.md](statics/register.md) | Every static concept, for dedup | Static concepts or renders |
| [brand-files/](brand-files/README.md) | Colors, product refs, claims file, banned words | A render, or a claim check |

Entry shape for the three `.jsonl` files: [core/templates/ENTRY.md](../../core/templates/ENTRY.md).

## Problems

| Folder | Core buyer problem |
| --- | --- |
| [_template-problem](problems/_template-problem/INDEX.md) | Replace with a real problem slug when this brand is copied |
