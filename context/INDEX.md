# Creative Engine: Foundational Copy Context (Top-Level Map)

There are two brand-agnostic foundation books, and every brand or project loads from these. Each is stored as deep, chapter-by-chapter context files that keep the book's techniques, examples, nuances and warnings. Neither is a summary checklist. Every file ends with a labelled **"Adaptation for video and static ads"** section. Those sections are our extrapolation, not the authors'.

The chapter files are the primary load. Open `breakthrough-advertising/source/breakthrough-advertising-schwartz.pdf` or `16-word-sales-letter/source/16-word-sales-letter-evaldo.pdf` only when the original wording, a full example, or a detail missing from a chapter file is needed.

| Folder | Book | Role in the engine |
|---|---|---|
| `breakthrough-advertising/` (00-INDEX + 17 files) | Eugene M. Schwartz, *Breakthrough Advertising* (1966) | **Strategy and craft depth.** Mass desire, awareness and sophistication diagnosis, 38 headline methods, the seven body-copy techniques (intensification, identification, gradualization, redefinition, mechanization, concentration, camouflage), and verification, interweaving, structure, momentum and mood. |
| `16-word-sales-letter/` (00-INDEX + 13 files) | Evaldo Albuquerque, *The 16-Word Sales Letter* (2019) | **Sequencing and planning.** One belief + ten questions (not 16). A fast promo map. Proof in ABT, real problem, enemy, urgency, trust storylines, mechanism logic, offer, push-pull close. |

**How they fit:**
- 16-Word gives the **order and checklist**: what each beat must answer.
- BA gives the **diagnosis and depth**: which hook for which awareness or sophistication stage, and how to build desire, belief and identification inside each beat.
- Planning goes 16-Word 02 + 13 (one belief + map), then BA 02/03/04 (desire, awareness, sophistication). Writing pulls the relevant files from both.

## Load guidance by bot or task
Paths are relative to `context/`. "BA" means `breakthrough-advertising/` and "16W" means `16-word-sales-letter/`.

| Bot / task | Load first | Add as needed |
|---|---|---|
| **Any script bot, planning step** | 16W 02, 16W 13 (§4 briefing form), BA 03, BA 04 | BA 02 (mass desire), BA 06 (creative planning) |
| **Paid video script, 60–90s** | 16W 13 (§5 template), BA 07, BA 10 | 16W 03–12 per beat; BA 08, 12, 13, 15, 16, 17 |
| **Paid video script, 15–30s** | 16W 13 (§5 short templates), 16W 03, BA 03, BA 05 | 16W 06, 10, 11; BA 12 |
| **Hooks / headlines / on-screen text** | BA 03, BA 04, BA 05, 16W 03 | 16W 04, 16W 06 (real-problem hooks); BA 10 §4 |
| **Organic short-form** | BA 03 (unaware patterns), BA 14 (camouflage/native), 16W 03, 16W 06 | 16W 07, 09, 10; BA 08, 09, 17 |
| **Static ads (single, carousel)** | BA 03, BA 04, BA 05, 16W 13 (static section) | 16W 05, 11, 12; BA 12, 15 |
| **Image-gen / creative direction** | BA 09 (identification and visual personality), 16W 09 (authority symbols) | 16W 10 (mechanism visuals), 16W 05 (proof staging), 16W 07 (contrast visuals); BA 03 (what to show per awareness stage), BA 08 (in-action, black side) |
| **Mechanism / big idea / angle research** | 16W 02, BA 04, BA 12 | 16W 10; BA 02; use GetHookd for competitor ad research to place the market's sophistication stage |
| **Offer / landing page / VSL** | 16W 11, 16W 12, 16W 08 | BA 10, 11, 16; full 16W sequence |
| **Skill builder** | 16W 01, 16W 02, 16W 13, BA 00-INDEX, BA 01 | Each technique file as a module |
| **QA / review of drafts** | 16W 13 §6 checklist, BA 16 (structure), BA 15 (proof placement) | BA 06 (echo-ad guardrails) |

## Shared rules (apply to every bot)
- **No invented claims.** Every proof, stat, testimonial, credential, deadline, scarcity limit, reference price and guarantee must be real and substantiated.
- **No fake reviews, testimonials, press logos, or certifications.** No fabricated personas or backstories.
- **Attack categories, practices or old methods, never named brands or people.** No political, ethnic, religious or other protected-group "enemies," even though some source examples use them.
- **Regulated claims** (health, finance): no disease-treatment or guaranteed-income claims. The source books' newsletter examples are illustrations of technique, not models for claims.
- **Label adaptations.** When generating new guidance from these files, distinguish what the book says from our extrapolation.
