# Log

What was done, newest first. One entry per finished piece of work, a few lines; details stay in
the docs the entry names and in git.

<!-- Entry template:
## <date>: <what>

- **Built:** <what changed>
- **Why:** <the request or the doc that asked for it>
- **Checked:** <what was run or looked at, and what was not>
- **By:** <harness, model, branch>
-->

## 12.12.2026: The repo follows the shared agent standard

- **Built:** `CLAUDE.md` became `AGENTS.md` (`CLAUDE.md` now only imports it); `docs/backlog.md` (the
  board) and this log are new. No code changed.
- **Why:** one setup for Claude Code and OpenAI Codex: both read the same rules.
- **Checked:** the tests, lint and frontend checks give the same result as before; a fresh Claude Code
  session quotes the heading of `AGENTS.md`. Not checked: a Codex session in this repo.
- **By:** Claude Code, Fable 5.2, branch `claude/agents-standard`.
