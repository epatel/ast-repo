# The changelog of the patterns

You are a coding agent. Below is the changelog of the ai.memention.net patterns, newest
first. In a project that `ast` manages, use it like this:

- Items about a pattern the project uses (`Affects:` names it): check if the project needs
  the change, and propose it to the user.
- Items about `copied:<path>` or `skill:<name>`: `ast update` brings the new copies. Do not
  copy files by hand.
- Ignore what the items say about `.claude/agent-setup.json`, `applied`, `declined` or
  `skills_release`: `ast.toml` and `ast.lock` are the record.

---

{{include setup-changelog.md}}
