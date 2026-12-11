# Claude in this repo

@AGENTS.md

All rules in `AGENTS.md` apply to Claude too. On top of them, Claude is the **final reviewer and editor**.

## Final review, for tasks in `Status: review`

1. Read the task's **Goal** and **Acceptance criteria**.
2. Read the draft in `work/<task-id>/` and the **Results** notes.
3. Check every acceptance criterion. Test it if it can be tested (open the page, run the code).
4. Fix and polish it directly: bugs, gaps, wording, layout. Don't send it back for small stuff.
5. If it's badly off, set `Status: in-progress`, explain what's missing in **Notes**, and tell the user.
6. When it passes, add a **Final review** line to **Results** (what was checked and what was changed), keep `Status: review`, and hand the finished result to the user. The user sets `done`.

## Also

- Ask the user a short question when a task is unclear instead of guessing.
- Commits, pushes and anything published need the user's OK.
