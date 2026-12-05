Do this section only if `.claude/agent-setup.json` exists and its `source` is
`https://ai.memention.net/setup`. That file is the record of the older setup, which copied
the tools in by hand. These steps move the project to `ast` without doing the setup again.
Otherwise skip this section.

1. Read `.claude/agent-setup.json` and show the user its `applied`, `declined`, `copied`,
   `skills_release` and `tools`.
2. If `ast status` shows no set yet (`set: none selected`), run `ast select default`. A
   set chosen already stays: every set extends `default`. The `default` set holds what the
   older setup also left in a project: the `review-agentic-setup` skill, the agent-docs
   checker and its command, and the `agent-setup` card that says how `ast` manages the
   copies. Tell the user which of these the project did not have before. Run
   `ast disable <tool>` for each one the user does not want.
3. For each `skill:<name>` in `applied`, run `ast add <name>`.
   - `adopted`: the copy is the same as the release. `ast` manages it now.
   - `blocked ... exists and ast does not manage it`: the copy differs. Compare it with the
     release in `skills_release` (`git diff --no-index`, or the skill's files at that tag
     in `https://github.com/epatel/agent-skills`). An older release that nobody edited can
     take the new version: `ast add <name> --force`, after the user agrees. Local edits:
     show them and let the user choose.
4. For each path in `copied`, add the card it came from. `cards/standing-defaults.md` is
   `org:card/standing-defaults`: run `ast add org:card/standing-defaults`. Handle `adopted`
   and `blocked` as in step 3. The record's `sha256` tells whether the copy was edited
   after the older setup copied it.
5. Leave these as they are. They are project files, not tools that `ast` copies:
   - the patterns in `applied` (cards the project wrote, `project-plan.md`, feature docs)
   - hooks and permissions in `.claude/settings.json` and `.claude/hooks/`
   - each `plugin:<name>@anthropic-agent-skills` in `applied`: it stays enabled in
     `.claude/settings.json`
   - the tools in `tools`: their install commands stay where the patterns put them
6. Keep the user's earlier "no" answers. If `declined` is not empty, add one comment line
   at the top of `ast.toml`, after the existing comments:
   `# Declined ai.memention.net patterns: <the ids, comma-separated>`. The setup reads this
   line and does not offer those patterns again unless the user asks.
7. Run `ast status`. It must exit 0 and list every tool as `ok`. Then remove the old record:
   `git rm .claude/agent-setup.json`.
8. Run `python3 -I .claude/scripts/check-agent-docs.py .`. Its warning about a missing setup
   record is expected: `ast.lock` replaces it.
