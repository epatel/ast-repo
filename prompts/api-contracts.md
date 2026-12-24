# Apply the API Contracts pattern (experimental)

You are a coding agent. Install the api-contracts card and check the project against it: one definition for each format that separately built programs exchange, and version rules where the sides are released separately. Work in the project in the current directory.
Do the steps in order. Do not make a commit.

## Steps

1. Find the formats that two separately built programs exchange (HTTP, RPC, USB or serial,
   queues, files) and that the project controls on at least one side. If there are none,
   tell the user that the pattern does not fit, and stop.
2. Run `ast list`. If `org:card/api-contracts` is not active, run
   `ast add org:card/api-contracts`. `ast` copies the card to `cards/`, adds its line
   to `CARDS.md` and records it in `ast.lock`. Do not copy the card by hand.
3. Read `cards/api-contracts.md`.
4. For each format, note where it is defined today, which programs use it, and if they are
   released separately. Check it against the card. Apply the version rules only to sides
   that are released separately.
5. Report each gap to the user. Do not change code or formats unless the user asks. The
   exception is code that you wrote in this session: fix its gaps, and say what you fixed.
6. If the project already has notes about a format (paths, commands, how to add a version),
   keep them in the project's own card or docs. Do not add them to `cards/api-contracts.md`:
   `ast` manages that copy.

## Check

Run `python3 -I .claude/scripts/check-agent-docs.py .` (with the project's Python: `.venv/bin/python` in place of `python3` when the project has a `.venv/`) if that script is installed. Fix each
ERROR that this pattern caused. Report the others. Judge each WARN.
