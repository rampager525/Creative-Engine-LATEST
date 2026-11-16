# Brands

One folder per brand, copied from [_template](_template). `_template` is a blank form. It is not a brand, and it must stay empty of real facts.

The engine is brand-agnostic. Skills, bots, and `core/` never contain a brand's name, claims, offers, accounts, or numbers. Those live only in `brands/<slug>/`.

Client material stays in that client's folder. A lesson can be proposed for `core/` only after it is rewritten with no client names, products, numbers, or quotes.

## Add a brand

1. Copy the template: `cp -R brands/_template brands/<slug>`. Slug is lowercase, hyphens, no spaces. Do not use `_template` as a slug.
2. Rename `problems/_template-problem` to the core buyer problem, one folder per problem. Not one folder per hook, and not one folder for the whole brand.
3. Fill every `[OWNER FILLS IN]` he actually knows. Leave the rest blank.
4. Tell lead-bot to switch to that slug. The harness stores the active slug. Do not write a global "current brand" file in the repo.

## What is not here yet

No real brand folders. No `library/` of winners and losers. No `research/` archive. No swipe-file library and no evergreen ads database. He does the creative research himself for now, and hands over one reference per task.
