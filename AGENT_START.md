# Agent start

Follow this order at the start of every session. Don't ask the user what's going on before doing it.

1. Read `CONTINUITY.md` completely.
2. Read `NEXT_ACTION.md`.
3. If something is listed under **Half-done**, that is your first task. Finish it before starting anything new.
4. Tell the user in at most 3 lines: where things stand, what you'll do first, and anything blocked that needs them.
5. Do the work.

## Closing the session

When the user says "close the session" (or before you run out of context):

1. Update `CONTINUITY.md`: move finished work to **Done** with its evidence, keep **Half-done** exact (where it stopped and what's missing), add any new trap or decision.
2. Rewrite `NEXT_ACTION.md` so the next session can start without asking anything.
3. Mark every guess as `ASSUMPTION`.
4. Update the date line at the top of both files.

## Rules

- Never claim something is done without evidence (a commit, a passing test, a file, a link).
- Never delete history; archive it with the date.
- Never write secrets, keys or personal data into these files.
