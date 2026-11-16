# Set up a new harness

Rebuild from this repo. The account changes. The brain does not.

1. Clone the repo from the GitHub account he owns.
2. Open the matching note in [harness/](../harness/README.md), or write one from [PROTOCOL.md](../PROTOCOL.md). Root [AGENTS.md](../AGENTS.md) and [CLAUDE.md](../CLAUDE.md) are already pointers.
3. Create each live bot from its `agents/<bot>/ROLE.md`, and from `agents/<bot>/HARNESS.md` when that file exists. Load skills from `skills/` when any exist. There are none yet. Skip `proposals/` and `agents/_template/`. Those are not bots. The repo copy of a skill is the master. Publish that same generic text into this harness's skill system so bots can load it natively. If the two differ, the repo wins and you re-sync the harness copy.
4. Reconnect tools using [tools/README.md](../tools/README.md). Fill names from [.env.example](../.env.example) out of his password manager, into the harness vault. Do not commit the values.
5. Recreate routines from [routines/README.md](../routines/README.md) only after he has set the schedules. They are specs, not installed jobs.
6. Run one bot on a task he already knows the answer to, and compare. Fix the docs if the new harness could not follow them.

Identical results depend on the new harness having a strong enough model and the same tools. He re-enters credentials himself. The repo carries the know-how, not the logins.
