# Generation recipe

The order Boss uses to set up a brand. Do not skip ahead. Do not summarize a step's output. Paste it in full under the matching file name: `[BRAND] Product Name - Doc Type`.

Today Boss makes steps 2, 3, and 4 himself in Poe and hands the exports over. A later upgrade is for a bot to run those steps with his logins. He will provide the logins later. Do not build that now.

Breakthrough Advertising and The 16-Word Sales Letter are not part of this recipe. They stay in `context/`.

## 1. PDP / landing page

First. Add the PDF as `pdp/[BRAND] Product Name - PDP.pdf` and paste a full text extraction as `pdp/[BRAND] Product Name - PDP.md`.

This page is the product, the offer, and the only proof source. There is no separate proof bank.

## 2. Core Avatars

One file per core avatar, from the PDP.

Boss uses the Poe bot **Build a Buyer ELITE**. He uploads the PDP PDF and a standard prompt that names the product and the core avatars the data supports. An example of avatar names from data is a Mom avatar and The Prepper. Those names are an example, not avatars to create. He may also attach the generic docs `Avatar Awareness Stages` and `Target Avatar Segments` when he has them.

The prompt ends with this sentence, kept as written:

> Make sure that you consume, analyze, and synthesize all the files and screenshots attached.

The output is pasted into a Google Doc, exported, and stored in full as `avatars/[BRAND] Product Name - Core Avatar 1.md`, then Core Avatar 2, and so on.

## 3. Core Wound

From the PDP plus the Core Avatar docs.

Boss uses the Poe bot **Pain Matrix & Core Wound Set**. Store the export in full as `core-wound/[BRAND] Product Name - Core Wound.md`.

## 4. Copy Blocks

From the sales letter or the landing-page copy.

Boss uses the Poe bot **Copy Blocks Extract**. He pastes in the sales letter or lander copy. Store the export in full as `copy-blocks/[BRAND] Product Name - Copy Blocks.md`.

## 5. Strategist Brief

Last of the required docs. Start from `[BRAND] Product Name - Strategist Brief.md`. Swap only the brand, product, niche, avatar, and focus-angle markers. The rest of the skeleton stays. It is filled from the documents above, not from memory.

The brief may contain its own compliance section. That section points at the Compliance doc when the brand has one. It does not replace that doc, and it does not set precedence. Precedence is the Compliance precedence line in the brand README.

## Compliance, if the brand has one

Not part of the Poe sequence, and not universal. If the team has a "what we can and can't say" document, paste it in full as `compliance/[BRAND] Product Name - Compliance.md`. If they do not, delete `compliance/`. Do not invent it.

Write a **Compliance precedence** line in the brand README that says whether and how the doc takes precedence. If that line is missing, a bot asks Boss and does not assume.

## After the docs

Ask Boss which Gmail account and which Google Docs folder this brand uses. Record the answer in `destination.md`. There is no default account.

If the brand has already run ads, keep `living-memory/` and store tested ads, winners, losers, and learnings there in full. If it has not, delete that folder. Do not invent a history.
