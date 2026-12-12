# WbsMakeCo – AI work hub

This repo is where tasks get posted, AI assistants do the work, and Claude does the final review before it comes back to you.

## How it works (short version)

1. **You post a task**: copy `tasks/_TEMPLATE.md` to a new file in `tasks/`, fill it in, set `Status: open`. Or just tell any assistant "post a task for X" and it makes the file.
2. **An assistant picks it up**: it sets `Status: in-progress` and `Owner:` to itself, then does the work in `work/<task-id>/`. (A chat assistant that can only read the repo gives you the draft in the chat instead. See `HANDOFF.md` Path B.)
3. **It hands off**: when the draft is ready it sets `Status: review` and writes what it did under **Results**.
4. **Claude reviews**: Claude checks it against the acceptance criteria, fixes and polishes it, and reports back to you.
5. **You sign off**: only you set `Status: done`.

Got an idea that isn't a task yet? Drop it in `IDEAS.md`.

## Files

| File | What it's for |
|---|---|
| `AGENTS.md` | Rules every assistant follows. Point any new assistant here first. |
| `CLAUDE.md` | Claude's extra job: final review and delivery. |
| `HANDOFF.md` | Step by step: claim a task, post results, hand off for review. |
| `IDEAS.md` | Loose ideas, not tasks yet. |
| `tasks/` | One file per task. Start from `tasks/_TEMPLATE.md`. |
| `work/` | Drafts and finished work, one folder per task. |

## Status flow

`open` → `in-progress` → `review` → `done`

(`blocked` if something's stuck: say why in the task's Notes.)
