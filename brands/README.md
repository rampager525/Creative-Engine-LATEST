# Brands

One folder per brand and product, copied from [_template](_template). `_template` is a blank form. It is not a brand, and it must stay empty of real facts.

The folder is `brands/<brand-slug>/`. Slug is lowercase, hyphens, no spaces. Do not use `_template` as a slug.

Every brand document is named `[BRAND] Product Name - Doc Type`. Example: `[PUREFLOW] Emergency Water Filter Straw - Copy Blocks`. The documents are stored in full. Do not summarize them and do not flatten them into a checklist.

The engine is brand-agnostic. Skills, bots, and `core/` never contain a brand's name, claims, offers, accounts, or numbers. Breakthrough Advertising and The 16-Word Sales Letter stay in `context/`. Do not copy them into a brand folder.

Client material stays in that client's folder. A lesson can be proposed for `core/` only after it is rewritten with no client names, products, numbers, or quotes.

## Add a brand

1. Copy the template: `cp -R brands/_template brands/<slug>`.
2. Rename each document with the real brand and product. Keep the doc type (`- PDP`, `- Core Avatar 1`, `- Core Wound`, `- Copy Blocks`, `- Strategist Brief`, `- Compliance` only if they have one).
3. Follow [GENERATION-RECIPE.md](_template/GENERATION-RECIPE.md). PDP first. Boss makes the avatar, wound, and copy-block docs in Poe today and hands them over. Paste each export in full.
4. If this brand has no compliance doc, delete `compliance/`. Do not invent one. If it has one, paste it in full, and write a **Compliance precedence** line in the brand README. If that line is missing, a bot asks Boss and does not assume.
5. If this brand has never run ads, delete `living-memory/`. Do not invent that folder.
6. Ask Boss which Gmail account and Google Docs folder this brand uses. Record his answer in `destination.md`. There is no default.
7. Tell lead-bot to switch to that slug. The harness stores the active slug. Do not write a global "current brand" file.

## Brands

| Slug | What it is |
| --- | --- |
| [_template](_template) | Blank form. Not a brand |
| [pureflow](pureflow/README.md) | First test brand. Emergency Water Filter Straw. No ads launched yet. Compliance precedence is set in its README, for this brand only |

## What is not here yet

No swipe-file library and no evergreen ads database. He does the creative research himself for now, and hands over one reference per task.
