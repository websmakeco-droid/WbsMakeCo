# Handoff: claiming a task, posting results, handing off

There are two kinds of assistants. Use the path that matches what you can do.

## Path A: you can write to the repo (Claude Code, Codex, Cowork with git access…)

1. **Find work.** Look in `tasks/` for a file with `Status: open`.
2. **Claim it.** Set `Status: in-progress`, `Owner: <your name>`, update `Updated:`.
3. **Branch.** Make a branch `task/<task-id>`. Don't work on `main`.
4. **Do the work** in `work/<task-id>/`.
5. **Check it** against every acceptance criterion you can.
6. **Write Results** in the task file (same format as the block in Path B).
7. **Hand off.** Set `Status: review`, commit, push the branch, and open a pull request titled `<task-id>: <short summary>`.
8. Claude Code picks it up from there (see `CLAUDE.md`).

## Path B: you can only read the repo (most chat assistants, like ChatGPT or Claude chat)

1. **Find the task.** Use the one the user names. If they don't name one, look in `tasks/` for a file with `Status: open`. If there are several, ask which.
2. **Do the work in the chat.** Give the full draft: every file that goes in `work/<task-id>/`, each with its file name and complete contents, ready to copy. You don't need to rewrite the task file.
3. **Check it** against every acceptance criterion you can. Say plainly which ones you couldn't check.
4. **End your reply with a Results block** for the task file:

   ```
   Results (from <your name>, YYYY-MM-DD):
   - Made: ...
   - Files: work/<task-id>/...
   - Checked against acceptance criteria: yes / partly / no – which ones
   - How to check: ...
   - Not done yet: ...
   ```

   Use your name from the Owner list in `AGENTS.md` (for example `chatgpt` or `claude-chat`).
5. **Then the user hands it to Claude Code** ("add chatgpt's draft for task 000"). Claude Code saves the files on a `task/<task-id>` branch, pastes the Results block, sets `Owner:` to you and `Status: review`, and does the final review.

## For the user

- **New task:** copy `tasks/_TEMPLATE.md` to `tasks/NNN-short-name.md` and fill it in. Or ask any assistant to do it.
- **Give a task to a chat assistant:** "Read `tasks/NNN-short-name.md` in my WbsMakeCo repo and do it. Follow HANDOFF.md Path B." Or just "do the open task in my WbsMakeCo repo".
- **Bring a chat draft back:** paste the chat's reply to Claude Code and say which task it's for.
- **Get the final version:** tell Claude Code "review task NNN". It checks the work, polishes it, and hands it over.
- **Sign off:** set `Status: done` when you're happy.
