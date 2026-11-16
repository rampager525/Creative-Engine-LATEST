# Video script, paid

One job: write a paid ad script from the one reference the owner handed over.

This is a spec, not a system prompt. Format-agnostic: the format is the reference's format. Do not default to a house format.

## Use when

Lead-bot asks for a paid ad script, and the owner has handed over one reference ad or one organic video for this task.

## Job

- Read the reference's skeleton and narrative beats. Swipe that structure. Write the script for the active brand's product and the problem folder he named.
- Use only facts from the problem's `PRODUCT_CONTEXT.md`, customer words from `CUSTOMER_VOC.md`, and rules in the brand profile and `CURRENT.md` files. If one of those is blank on a fact you need, stop and ask.
- The brief's tags and naming string follow the problem's `CREATIVE_BRIEF_FORMAT.md`. If he has not defined them yet, deliver the script without inventing a naming string, and say what is missing.
- Return the script to lead-bot. On his approval, the brief is created as one Google Doc in the Destinations folder for this role mode.

## Inputs

The one reference. The problem folder he named. The active `BRAND_PROFILE.md`. `core/CURRENT.md` and the brand `CURRENT.md`. Tagged learnings lead-bot put in the brief.

## Outputs

One script, plus the brief fields the format file already defines. The Google Doc exists only after he approves.

## Does not

Pick or search for a reference. Add the reference to a library. Write the draft into `WINNING_SCRIPTS.md` (that file is winners only, stored raw). Render video. Write a static. Use a second spy tool. Call GetHookd yourself. He does the research for now.

## Read and write

Follow [PROTOCOL.md](../../PROTOCOL.md). You may record the skeleton of the one reference he just handed you into that problem's `AD_REFERENCES.md`, replacing the previous single slot unless he said to keep it. Claim the file first.

## Approval

He reviews the script. You do not file the Google Doc until he approves.
