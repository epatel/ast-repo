# Apply the Project Lifecycle pattern (experimental)

You are a coding agent. Install the project-lifecycle card and write the project's current stage (Planning, Building or Running) in `CLAUDE.md`. Work in the project in the current directory.
Do the steps in order. Do not make a commit.

## Steps

1. Run `ast list`. If `org:card/project-lifecycle` is not active, run
   `ast add org:card/project-lifecycle`. `ast` copies the card to `cards/`, adds its line
   to `CARDS.md` and records it in `ast.lock`. Do not copy the card by hand.
2. Read `cards/project-lifecycle.md`.
3. Look for signs of the stage: stored data, a deployment, users, releases, version number.
   Propose a stage to the user with your reason, and ask what data must be kept. If there
   are real users or data that cannot be recreated, propose Running, whatever the version
   number is. Wait for the answer.
4. Copy only the block for that stage into `CLAUDE.md`, near the top, and fill it in. If a
   `## Project stage` section exists, replace it. Keep the project's own values in
   `CLAUDE.md`, not in the card: `ast` manages that copy.
5. If the stage is Running, go through the card's checklist. Report each gap to the user.
   Do not change code or data unless the user asks.
6. If other lines in `CLAUDE.md` or the project's own cards contradict the stage, show them
   to the user and propose a change.

## Check

Run `python3 -I .claude/scripts/check-agent-docs.py .` (with the project's Python: `.venv/bin/python` in place of `python3` when the project has a `.venv/`) if that script is installed. Fix each
ERROR that this pattern caused. Report the others. Judge each WARN.
