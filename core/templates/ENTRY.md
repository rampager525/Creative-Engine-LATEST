# Standard entry

One JSON object per line. No comments and no blank lines in the `.jsonl` files. Feedback quotes the owner. Do not polish his words.

```json
{"date":"YYYY-MM-DD","bot":"bot-slug","brand":"brand-slug-or-core","tags":["angle","format","messaging-style","funnel-stage"],"type":"feedback","what_happened":"His words, verbatim, in one or two lines.","evidence":"What supports it: a doc link, a revision count, spend and CPA, or a source he gave. No secrets.","proposed_rule":"The rule this suggests, or null.","status":"candidate"}
```

| Field | What to put |
| --- | --- |
| `date` | ISO date |
| `bot` | Folder slug of the bot writing |
| `brand` | Brand slug, or `core` when the lesson has no client detail |
| `tags` | Angle, format, messaging style, funnel stage. Omit a tag you do not have. Do not invent one |
| `type` | `feedback`, `revision`, `test-result`, `research-finding`, or `learning` |
| `what_happened` | One or two lines |
| `evidence` | Test ids, spend, CPA, revision count, or a source link |
| `proposed_rule` | The rule, or `null` |
| `status` | `candidate`, `confirmed`, `promoted`, or `retired` |

`candidate` is the default. A result-based entry is `confirmed` only after it holds across the number of tests set in `OPERATOR.md`. `promoted` means he approved it into a `CURRENT.md` or a skill. `retired` means he dropped it.

A `core` entry must already be stripped of client names, products, numbers, and quotes. Write the brand-level entry first. Propose the core entry separately.
