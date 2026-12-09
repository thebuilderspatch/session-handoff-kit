# Session Handoff Kit — free edition

**Your agent forgot everything. Again.** New session, compacted context, a teammate's machine: you spend the start of every session re-explaining the project. This kit fixes that with three plain files and one habit.

## For teams

If your whole team keeps re-explaining the same repo to its agents, the **Team license (US$99)** covers up to 10 people in the same company:

- the full Bundle: Session Handoff Kit, Token Diet, and Promise Ledger + Send Guard;
- permission to keep the kits in your company repositories, used by everyone on the team (contractors on those repos included);
- 12 months of updates and a 14-day refund if it doesn't work for your setup.

**[Buy the team license · US$99](https://buy.polar.sh/polar_cl_goQ0NvOmacbQe52Sju7YMODnqzpoFTEym5R3m0Wxcm5?utm_source=github&utm_campaign=team)** (more than 10 people: one license per 10.)

## What's inside

| File | What it does |
|---|---|
| `CONTINUITY.md` | The project's memory: what is done, what is half-done, what broke and why. The agent rewrites it before every session ends. |
| `NEXT_ACTION.md` | One screen: the single next thing to do, and what must finish first. |
| `AGENT_START.md` | The startup order your agent follows. Point your instructions file to it. |

## Install (5 minutes)

1. Copy the three files into your repository root.
2. Add this line at the top of your agent instructions file (`CLAUDE.md`, `AGENTS.md`, `.cursorrules` or similar):
   ```
   Before anything else, follow AGENT_START.md.
   ```
3. Fill `CONTINUITY.md` once, by hand or by asking the agent: *"Read the repo and fill CONTINUITY.md with what you can verify. Mark anything you guessed as ASSUMPTION."*
4. End every session with: *"Close the session: update CONTINUITY.md and NEXT_ACTION.md."*

Next session, start with one line: *"Resume: follow AGENT_START.md."* That's it.

## The rules that make it work

- **Files, not chat history.** The chat is temporary; the repo is the memory.
- **Unfinished first.** Whatever was half-done gets finished before anything new starts.
- **Facts vs. guesses.** Anything not verified is marked `ASSUMPTION`, so the next session doesn't treat it as truth.
- **Small and current beats long and stale.** If `CONTINUITY.md` passes ~150 lines, move old sections to an `archive/` folder with the date.

## Full edition

The full kit adds a **startup hook** that injects the state into the agent automatically when the session opens, a **handoff checker** (a small script with tests) that refuses to close the session if the files are stale, a one-command installer, a handoff-message template for long tasks, and a guide with three worked examples.

It's at **[thebuilderspatch.com](https://thebuilderspatch.com)**, with two more kits: **Token Diet** (see where your usage goes) and **Promise Ledger + Send Guard** (no "done" without evidence, nothing sent without a check).

Free edition released under the MIT license (see `LICENSE`).

*Tested with Claude Code. The files are plain Markdown, so any agent that reads repository files can use them.*
