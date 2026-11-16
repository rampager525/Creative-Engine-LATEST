# Tools

Adapters will live here, one file per tool: what it does, how to set it up on any harness, and environment variable names only. No adapter is written yet. Do not call a tool from a guessed API.

Core files name the action (file a Google Doc, render an image). They do not name a harness's connector. The harness note maps the action to its own tools.

## In use, once that brand's INDEX says so

| Tool | Role | Secret |
| --- | --- | --- |
| Google Docs and Drive | Approved briefs, scripts, and static renders, in the Gmail account and folder in that brand's `destination.md` | Vault label in the brand `INDEX.md`. No default account |
| kie.ai | Renders static images for image-generation. The model is pinned in the image-generation skill | `KIE_API_KEY` in the vault. Never in the repo |
| GetHookd | The only ad spy in this engine | Vault label per brand. Bots do not call it yet. He does the research himself |
| git | Pull, commit, push. The changelog | The harness's own GitHub access |

## Not part of the engine

GetHookd is the only ad spy. Do not add Vantage or any other spy beside it.

Do not file briefs or scripts in Notion. Google Docs is the doc tool.

## Later, not built

A local compositor for 9:16 statics (center the 1:1 master; do not outpaint). Video assembly. Meta, Shopify, and survey or review sources, each only if that brand's profile lists them.
