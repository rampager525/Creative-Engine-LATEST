# Brand index — template

Blank map. After you copy this folder, retitle it with the brand slug. Do not put real brand facts in `brands/_template`.

Document names are `[BRAND] Product Name - Doc Type`. Store each document in full. Do not summarize it.

Breakthrough Advertising and The 16-Word Sales Letter are not in this folder. Load them from `context/`.

## Load order for brand work

Read these in full, in this order. Load the avatar file for the avatar this task is writing to. Skip nothing that exists, and do not replace a file with a recap.

1. `[BRAND] Product Name - Compliance.md`, only if `compliance/` exists. Read it before writing. Whether it overrides anything is the Compliance precedence line in this brand's README. If that line is missing, ask Boss and do not assume.
2. `[BRAND] Product Name - Strategist Brief.md`
3. The relevant `[BRAND] Product Name - Core Avatar N.md`
4. `[BRAND] Product Name - Core Wound.md`
5. `[BRAND] Product Name - Copy Blocks.md`
6. `[BRAND] Product Name - PDP.md` (open the PDF when the original page is needed)
7. `living-memory/` only if that folder exists

If the Compliance doc is absent, do not invent one. If it is present, apply it only as the brand README's Compliance precedence line says. When that line says to apply it: the Never column is the ban list, Say-it-like-this lines are examples to rephrase and not copy, flag a conflict instead of using the old claim, and state any claim removed or rephrased. A case the doc does not cover: tell Boss to check with the brand's named compliance contact before launch.

Proof comes only from the PDP or landing page. There is no proof bank. Do not invent proof.

## Brand documents

| Path | What it is |
| --- | --- |
| [pdp/](pdp/README.md) | The page. Product, offer, and the only proof |
| [avatars/](avatars/README.md) | One full buyer profile per core avatar |
| [core-wound/](core-wound/README.md) | Underlying psychology, one matrix per avatar |
| [copy-blocks/](copy-blocks/README.md) | Emotional drivers, proof appeals, customer phrases |
| [compliance/](compliance/README.md) | Optional. Precedence is the Compliance precedence line in the brand README |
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
