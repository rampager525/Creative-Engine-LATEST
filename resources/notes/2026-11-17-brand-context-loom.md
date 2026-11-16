# Brand-specific context setup in Claude

Reference notes from Boss's Loom, as he described the setup. The method as built is `brands/_template/` and `brands/_template/GENERATION-RECIPE.md`. This note does not replace those files.

Loom: https://www.loom.com/share/13754cc5c90c408094ca5c34f9e9fac4

Shared: 2026-11-17.

## Naming

Every brand file is named `[BRAND] Product Name - Doc Type`. Example: `[PUREFLOW] Emergency Water Filter - Copy Blocks`.

One brand folder per brand and product: `brands/<brand-slug>/`.

## What each document is

1. **PDP / landing page.** A PDF, plus a markdown text extraction for bots. This is the product, the offer, and the only proof source. There is no separate proof bank. Bots use only proof that appears on the PDP or lander. They do not invent proof.

2. **Core Avatar docs.** One per core avatar (`- Core Avatar 1`, `- Core Avatar 2`, and so on). These are very comprehensive buyer profiles. Boss makes them with his Poe bot **Build a Buyer ELITE**. He uploads the PDP PDF plus a standard prompt naming the product and the core avatars from data. An example of names taken from data is a Mom avatar and The Prepper. Those names are an example, not avatars to create. He may also attach the generic docs `Avatar Awareness Stages` and `Target Avatar Segments`. The prompt ends: "Make sure that you consume, analyze, and synthesize all the files and screenshots attached." The output is pasted into a Google Doc and exported.

3. **Core Wound / Pain Matrix** (`- Core Wound`). An intelligence doc on the avatars' underlying psychology. It has a Core Wound Matrix per avatar: Source psychological or physical, Causal Clarity from low to high, Visibility from low to high. Made with the Poe bot **Pain Matrix & Core Wound Set**, from the PDP plus the Core Avatar docs.

4. **Copy Blocks** (`- Copy Blocks`). The emotional drivers, proof appeals, and exact customer phrases. Segmented per core avatar and sub-avatar, with an awareness stage (for example Unaware > Problem-Aware) and numbered PAIN and PROMISE quotes. Made with the Poe bot **Copy Blocks Extract** by pasting in the sales letter or lander copy. Proof appeals still have to appear on the PDP or lander. This file is not a second proof source.

5. **Brand strategist brief** (`- Strategist Brief`). Boss's Claude project instructions for the brand. Built from one skeleton. Only the brand, product, niche, avatar, and angle parts are swapped per brand.

   The skeleton's role is Elite Marketing Strategy Advisor, specialized in DTC e-commerce and the brand's market. The task is to analyze the market to develop strategies, positioning, and USPs for the brand's flagship product, analyze every core avatar and sub-avatar doc, consume and synthesize all attached files and flag anything missing, build frameworks for overcoming the deep objections, and name the focus angle. A name in that style is "The False Backup". That phrase is an example of how an angle is named, not the angle for a brand.

6. **Living memory** (`living-memory/`). Tested ads, winners, losers, and learnings. Conditional. It exists only for brands that have already run ads. New brands, and founder-led brands with no data, skip it. Bots must not invent it. A draft is not a tested ad.

7. **Destination.** There is no default. The bot asks Boss which Gmail account and Google Docs folder to use for that brand, because each brand uses a different Gmail account. The answer is recorded in the brand folder once he gives it. It is still confirmed per brand. Another brand's account is not reused.

## Order he builds them

PDP first. Then the Core Avatars, from the PDP. Then the Core Wound, from the PDP plus the avatars. Then Copy Blocks, from the lander copy. Then the Strategist Brief, from the skeleton plus everything above.

Today Boss makes the avatar, wound, and copy-block docs himself in Poe and hands them over. A later upgrade is for a bot to run those steps with his logins. He will provide the logins later. That bot is not built.

## What is not in the brand folder

Breakthrough Advertising and The 16-Word Sales Letter are not copied into brand folders. Every brand loads them from the shared `context/` brain.

Each of these documents is stored in full. They are not summarized and they are not flattened into checklists.
