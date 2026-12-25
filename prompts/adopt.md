Do this section only if `.claude/agent-setup.json` exists and its `source` is
`https://ai.memention.net/setup`. That file is the record of the older setup, which copied
the tools in by hand. These steps move the project to `ast` without doing the setup again,
and then offer what the org has added since. Otherwise skip this section.

Do not look inside `~/.cache/ast`. To see a tool at a release, read it in its repo on
GitHub at that tag.

1. Read `.claude/agent-setup.json` and show the user its `applied`, `declined`, `copied`,
   `skills_release` and `tools`.
2. If `ast status` shows no set yet (`set: none selected`), choose one. `ast select` lists
   the sets with their descriptions; `ast-org.toml` in `https://github.com/epatel/ast-repo`
   shows the tools of each. Every set extends `default`. Recommend the set that fits the
   project best, with one line of reason: a set made for its stack (for example
   `python-service` for a Python service) when the project already has most of that set's
   skills or would use them, otherwise `default`. Run `ast select <set>` after the user
   agrees. A set chosen already stays.
   The `default` set holds what the older setup also left in a project: the
   `review-agentic-setup` skill, the agent-docs checker and its command, and the
   `agent-setup` card that says how `ast` manages the copies. Tell the user which tools of
   the set the project did not have before. Run `ast disable <tool>` for each one the user
   does not want.
3. For each `skill:<name>` in `applied`, run `ast add <name>`. Read the line for that tool;
   lines about other tools repeat earlier results.
   - `adopted`: the copy is the same as the release. `ast` manages it now.
   - `blocked ... exists and ast does not manage it`: the copy differs. Newer `ast` says
     what the copy is (`it is agent-skills <tag>, unedited`, or `it matches no version`),
     and `ast diff <name>` shows the difference. With an older `ast`, compare the copy with
     the skill's files at the tag in `skills_release`, in
     `https://github.com/epatel/agent-skills`. If the copy is an older release, nobody
     edited it: tell the user so, with what the newer release changes, and run
     `ast add <name> --force` after the user agrees. If it has local edits, show them and
     let the user choose.
4. For each path in `copied`, add the card it came from. `cards/standing-defaults.md` is
   `org:card/standing-defaults`: run `ast add org:card/standing-defaults`.
   `cards/api-contracts.md` is `org:card/api-contracts` and `cards/project-lifecycle.md` is
   `org:card/project-lifecycle` in the same way. Handle `adopted` and `blocked` as in step 3. The record's `sha256` tells whether the copy was edited
   after the older setup copied it.
5. Tidy the card index. `ast` lists the cards it installs in `CARDS.md` and links that file
   from `CLAUDE.md` with a line `@CARDS.md`.
   - If `CLAUDE.md` now has two `## Cards` headings, move the `@CARDS.md` line into the
     section that was there before, and delete the heading that `ast` appended.
   - Delete each hand-written index line for a card that `CARDS.md` now lists, so that no
     card is listed twice.
6. Leave these as they are. They are project files, not tools that `ast` copies:
   - the patterns in `applied` (cards the project wrote, `project-plan.md`, feature docs)
   - hooks and permissions in `.claude/settings.json` and `.claude/hooks/`
   - each `plugin:<name>@anthropic-agent-skills` in `applied`: it stays enabled in
     `.claude/settings.json`
   - the tools in `tools`: their install commands stay where the patterns put them
7. Rewrite what the docs say about the older setup. Search `CLAUDE.md`, `AGENTS.md`,
   `cards/` and `project-plan.md` for `agent-setup.json`, `skills_release` and
   `ai.memention.net/setup` (not `/setup-ast`). Each line that says where the tools come
   from, or how to refresh them, is wrong after this move. Rewrite it: `ast.toml` and
   `ast.lock` record the tools, `ast status` shows what changed, `ast prompt update`
   updates them, and the `agent-setup` card explains it. Show the user the changed lines.
8. Keep the user's earlier "no" answers. If `declined` is not empty, add one comment line
   at the top of `ast.toml`, after the existing comments:
   `# Declined ai.memention.net patterns: <the ids, comma-separated>`. The setup reads this
   line and does not offer those patterns again unless the user asks.
9. Offer what is new. The record lists what existed when the older setup ran, not what the
   org offers now. If the setup sent you here, skip this step: its scope step makes this
   offer. Otherwise:
   - Skills: run `ast list --available`. Take the skills that are not installed and not
     declined (`skill:<name>`). For each, read its description in the agent-skills README
     at the locked tag, and say if you recommend it for this project and why.
   - Patterns: run `ast prompt` to list the org's prompts. Each one is a pattern except
     `setup`, `adopt`, `update`, `org`, `changelog` and `install-tools`. Take each pattern
     that is not in `applied` and not in `declined`. Read `ast prompt changelog` for patterns and fixes
     that are newer than the record's `version`. Say for each if you recommend it and why.
   - Ask which to apply. Add confirmed skills with `ast add <name>`. Apply each confirmed
     pattern with `ast prompt <name>` and follow it. Add to the declined line of step 8
     each one that you recommended and the user did not confirm, or that the user turned
     down. Leave out the ones that you did not recommend.
10. Run `ast status`. It must exit 0 and list every tool as `ok`. If a tool is still
    `blocked` or waits for the user's decision, keep `.claude/agent-setup.json` for now:
    finish the other steps, and come back to this step after the user decides. When the
    status is clean, remove the old record: `git rm .claude/agent-setup.json`.
11. Run `python3 -I .claude/scripts/check-agent-docs.py .` (with the project's Python:
    `.venv/bin/python` in place of `python3` when the project has a `.venv/`). Its warning
    about a missing setup record is expected: `ast.lock` replaces it.
