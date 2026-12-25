These steps add the documentation patterns of ai.memention.net to the tools that `ast`
installed. Everything you need is in these steps and the `ast prompt` commands they name:
do not fetch https://ai.memention.net/setup, which is the older process. `ast.lock` records
the installed tools. Do not write `.claude/agent-setup.json`.

### A. Assess the project

1. Read the `CLAUDE.md` of the project (if any), the `README.md`, and the manifest
   (`package.json`, `pubspec.yaml`, `Cargo.toml`, `go.mod`, `pyproject.toml` or similar).
2. Walk the top-level directory structure.
3. Note the language and framework, the approximate size (files, modules), and if the
   project has a `cards/` directory or a `CLAUDE.md` in each feature.
4. If the project has agent docs, run `python3 -I .claude/scripts/check-agent-docs.py .` (with the project's Python: `.venv/bin/python` in place of `python3` when the project has a `.venv/`)
   now (it is read-only) and use its output.
5. Decide the mode:
   - **setup**: little or no agent structure exists.
   - **update**: the project already has agent structure: `CLAUDE.md` with cards, skills
     in `.claude/skills/`, a project plan, or similar.
6. In update mode, be careful. The structure holds decisions and project knowledge.
   - Do not apply patterns over it or replace whole files. Extend and refresh.
   - Treat each file as intentional until you can show that it is not.
   - Run the `review-agentic-setup` skill in report-only mode
     (`/review-agentic-setup --report-only`). It writes nothing. Put the changes that it
     proposes in the scoping summary.
   - Run `ast prompt changelog`. Use its items as a checklist of known fixes for the
     patterns that you can see in the project.
   - If `.claude/agent-setup.json` exists, the older setup at ai.memention.net/setup ran
     here and copied tools in by hand. Tell the user. With the user's yes, run
     `ast prompt adopt epatel/ast-repo` and follow it now: it moves those tools and the
     user's earlier choices to `ast`. Then continue here.

### B. Present the scope

Show the user a summary, and ask which patterns to apply:

- the mode (setup or update), and why
- two or three sentences about what you found: stack, size, state of the docs
- for each pattern in the table: if you recommend it, with one line of reason. If
  `ast.toml` has a line `# Declined ai.memention.net patterns: ...`, the user said no to
  those before: list them as declined, and do not recommend them unless the user asks
- for each recommended pattern that needs tools (the `## Requires` table of its pattern):
  what detection found. Detection is read-only (`ast prompt install-tools`, step 1).
  Install nothing yet. A pattern without a `## Requires` section needs no tools.

| Pattern | Prompt | What it does | Best for |
|---|---|---|---|
| Known Stack ⚗️ | `ast prompt known-stack` | Names the standard frameworks and patterns in one line each in `CLAUDE.md` | Projects built mostly from mainstream frameworks used the standard way |
| Context Cards | `ast prompt context-cards` | Small cards that load on demand, indexed from `CLAUDE.md` | A project where `CLAUDE.md` grows large or agents need domain context |
| Feature-First Architecture ⚗️ | `ast prompt feature-first` | Documents code organised per feature as a pipeline of named nodes with hooks | Code that already has an explicit pipeline, middleware or hook engine |
| Feature-First Advanced ⚗️ | `ast prompt feature-first-advanced` | Peer features in both directions, hooks bound at runtime, full middleware model | Feature-first projects where features hook into each other |
| Two-Tier CLAUDE.md | `ast prompt two-tier` | Splits a feature `CLAUDE.md` into a slim overview and a full contract on demand | Feature-first projects with features of 3 or more nodes |
| Shared Project Plan | `ast prompt project-plan` | One `project-plan.md` with the goal and live state that every agent reads first | Work spread over subagents, worktrees, or autonomous runs |
| Standing Defaults | `ast prompt standing-defaults` | Python venv always, and a migration path for stored data | A project that runs Python or stores data |
| API Contracts ⚗️ | `ast prompt api-contracts` | One definition file per API or data format, generated code, shared example messages, and version rules | Two separately built programs that exchange data |
| Project Lifecycle ⚗️ | `ast prompt project-lifecycle` | Records the stage (Planning, Building, Running) in `CLAUDE.md`, so agents know if data is disposable and when backups and migrations start | A project that stores data or will have users, most of all a new one |
| Hooks Over Prose | `ast prompt hooks-over-prose` | Moves mechanical "always/never" rules into settings and hooks | Instruction files with rules that a script can check |
| Code Health Feedback ⚗️ | `ast prompt code-health` | Installs aihealth, pinned, and wires it into hooks and MCP | Projects where agents regularly change code |
| Agent Skills | (see below) | Adds skills from `epatel/agent-skills` beyond the set, or turns off set skills that do not apply | Any project: refactoring, planning, discovery, reviews, writing |
| Anthropic's skills | `ast prompt anthropic-skills` | Enables plugins from Anthropic's skills marketplace for the project | Web frontends, office documents, work on the Claude API |

For the Agent Skills row:

- The skills of the chosen set are installed already. Name them.
- Recommend skills outside the set from the agent-skills README, which has one line per
  skill. Read it at the tag in `ast.lock`: `ast status` shows it next to `agent-skills`
  (for example `v2026.12.05`), and the README is at
  `https://raw.githubusercontent.com/epatel/agent-skills/<tag>/README.md`. Recommend from
  that list, not from memory. `ast list --available` shows which skills are not installed.
- Name set skills that clearly do not apply to this project.
- If the user already settled extra skills in step 5 of the ast steps, list them as done.
- Use only `agent-skills:skill/...` tools. Ignore `agent-skills:card/standing-defaults`:
  it is that repo's own copy of `org:card/standing-defaults`.

Do not continue until the user confirms the scope.

### C. Apply the confirmed patterns

For each pattern that the user confirmed, run its prompt command and follow the output.

- Agent Skills: run `ast add <skill>` for each skill that the user confirmed, and
  `ast disable <skill>` for each set skill that the user turned off. `ast` keeps the record
  in `ast.toml` and `ast.lock`.
- Apply Known Stack before Context Cards.
- Apply Feature-First before Feature-First Advanced and Two-Tier.
- When a pattern needs a tool, follow `ast prompt install-tools`. Never install anything
  without the user's yes, and let the user choose where.
- The patterns document code that exists. They do not restructure or refactor it.
- In update mode, apply also the changes from the review report that the user confirmed.

Then do these two steps, also when no pattern was confirmed:

1. **Makefile targets.** If the project has a `Makefile` without `ast` targets (also one
   that this session made), offer two, and add them after a yes: `tools` runs
   `ast status`, and `tools_update` runs `ast update` and then `git diff --stat`. Each
   first checks `command -v ast` and, if it is missing, prints that `ast` is not installed
   and where to get it (`https://epatel.github.io/ai-setup-tool/`). If the Makefile has a
   numbered menu, add both to it. The `makefile-actions` skill has the same targets.
2. **Declined patterns.** Record what the user said no to, so that the next setup does not
   offer it again. Keep one comment line at the top of `ast.toml`, after the existing
   comments: `# Declined ai.memention.net patterns: <ids, comma-separated>`. An id is the
   pattern's prompt name (`project-plan`, `context-cards`, ...) or `skill:<name>` for a
   skill from `epatel/agent-skills`. A pattern or skill is declined when you recommended
   it and the user did not confirm it, or when the user turned it down. One that you did
   not recommend and the user did not pick is not declined: leave it out, so that a later
   setup can recommend it when the project grows into it. If the line exists, keep its
   ids, add the new ones, and drop the ones that the user applied now. Write no line if
   nothing was declined.

### D. Verify

1. Run `python3 -I .claude/scripts/check-agent-docs.py .` (with the project's Python: `.venv/bin/python` in place of `python3` when the project has a `.venv/`). Fix each ERROR that the
   confirmed scope covers. Report the ERRORs that stay, and do not fix them unasked. Judge
   each WARN. The warning about a missing setup record is expected: `ast.lock` replaces it.
2. Open each new file cold and confirm that it can be read on its own.
3. Confirm that the index entries in `CLAUDE.md` name the situation that must trigger the
   card, not only its topic.
4. Put in your final report: the files created and the patterns applied, the tools used or
   installed and where, the tools skipped and what stays inactive because of them, and the
   checker output.

### Notes

- If the project also serves other agents that read `AGENTS.md`, keep the shared content
  (overview, commands, card index) in `AGENTS.md`, and add a thin `CLAUDE.md` that imports
  it with `@AGENTS.md` only if you need lines for Claude alone.
- Extend cards, feature docs and skills that exist. Never overwrite them.
