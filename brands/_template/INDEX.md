# Brand index — template

Blank map. After you copy this folder, retitle it with the brand slug. Do not put real brand facts in `brands/_template`.

Document names are `[BRAND] Product Name - Doc Type`. Store each document in full. Do not summarize it.

Breakthrough Advertising and The 16-Word Sales Letter are not in this folder. Load them from `context/`.

## Load order for brand work

Read these in full, in this order. Load the avatar file for the avatar this task is writing to. Skip nothing that exists, and do not replace a file with a recap.

1. `[BRAND] Product Name - Compliance.md`, only if `compliance/` exists. Load it first.
2. `[BRAND] Product Name - Strategist Brief.md`
3. The relevant `[BRAND] Product Name - Core Avatar N.md`
4. `[BRAND] Product Name - Core Wound.md`
5. `[BRAND] Product Name - Copy Blocks.md`
6. `[BRAND] Product Name - PDP.md` (open the PDF when the original page is needed)
7. `living-memory/` only if that folder exists

If the Compliance doc exists, it is binding. It overrides the Strategist Brief, the avatars, the Copy Blocks, PDP claims, and reference ads. Check every output against it. Flag a conflict and do not use the old claim. State any claim removed or rephrased. The Never column is the full ban list. Say-it-like-this lines are examples to rephrase, not copy. If a case is not covered, tell Boss to check with the brand's named compliance contact before launch. If the file is absent, do not invent one.

Proof comes only from the PDP or landing page, and only where the Compliance doc allows it. There is no proof bank. Do not invent proof.

## Brand documents

| Path | What it is |
| --- | --- |
| [pdp/](pdp/README.md) | The page. Product, offer, and the only proof |
| [avatars/](avatars/README.md) | One full buyer profile per core avatar |
| [core-wound/](core-wound/README.md) | Underlying psychology, one matrix per avatar |
| [copy-blocks/](copy-blocks/README.md) | Emotional drivers, proof appeals, customer phrases |
| [compliance/](compliance/README.md) | Optional. Binding when present. What the brand can and cannot say |
| [[BRAND] Product Name - Strategist Brief.md](<[BRAND] Product Name - Strategist Brief.md>) | Boss's strategy instructions. Swap only the marked parts. It may point at the Compliance doc |
| [living-memory/](living-memory/README.md) | Tested ads. Only if this brand has already run ads |
| [destination.md](destination.md) | This brand's Gmail account and Docs folder. No default |
| [GENERATION-RECIPE.md](GENERATION-RECIPE.md) | The order the docs are made |

## Engine files

Not brand documents. Do not treat them as a summary of the docs above.

| Path | What it is |
| --- | --- |
| [CURRENT.md](CURRENT.md) | Brand rules in force, after Boss approves them |
| [feedback.jsonl](feedback.jsonl) | His corrections, verbatim |
| [tests.jsonl](tests.jsonl) | Spend, CPA, verdict, when a test exists |
| [learnings.jsonl](learnings.jsonl) | Brand lessons with evidence |
| [statics/register.md](statics/register.md) | Static concepts, for dedup |

## Operating facts

Not a brand document.

- Role mode: [OWNER FILLS IN: client-strategist or founder-operator]. What each mode may do is in `OPERATOR.md`.
- Hard CPA line: [OWNER FILLS IN]
- Kill rules: [OWNER FILLS IN]
- Static credit cap per run: [OWNER FILLS IN]
- Layout cooldown, in workdays: [OWNER FILLS IN]
- Vault labels, names only: [OWNER FILLS IN]
