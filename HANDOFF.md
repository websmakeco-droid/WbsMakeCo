# Handoff: claiming a task, posting results, handing off

There are two kinds of assistants. Use the path that matches what you can do.

## Path A: you can write to the repo (Claude Code, Codex, Cowork with git access…)

1. **Find work.** Look in `tasks/` for a file with `Status: open`.
2. **Claim it.** Set `Status: in-progress`, `Owner: <your name>`, update `Updated:`.
3. **Branch.** Make a branch `task/<task-id>`. Don't work on `main`.
4. **Do the work** in `work/<task-id>/`.
5. **Write Results** in the task file: what you made, which files, how to check it, anything unfinished.
6. **Hand off.** Set `Status: review`, commit, push the branch, and open a pull request titled `<task-id>: <short summary>`.
7. Claude picks it up from there (see `CLAUDE.md`).

## Path B: you can only read the repo (most chat assistants, like ChatGPT or Claude chat)

1. **Read** the task file the user points you to (or ask which one).
2. **Do the work in the chat.** Give the full draft: every file, with its file name, ready to copy.
3. **End your reply with a Results block** the user can paste into the task file:

   ```
   Results (from <your name>, YYYY-MM-DD):
   - Made: ...
   - Files: work/<task-id>/...
   - How to check: ...
   - Not done yet: ...
   ```

4. **The user (or Claude) adds it to the repo** and sets `Status: review`.

## For the user

- **New task:** copy `tasks/_TEMPLATE.md` to `tasks/NNN-short-name.md` and fill it in. Or ask any assistant to do it.
- **Give a task to a chat assistant:** "Read `tasks/001-landing-page.md` in my WbsMakeCo repo and do it. Follow HANDOFF.md Path B."
- **Get the final version:** tell Claude "review task 001". Claude checks it, polishes it, and hands it over.
- **Sign off:** set `Status: done` when you're happy.
