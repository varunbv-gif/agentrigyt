# Morning Briefing

Add this to your project's `CLAUDE.md`:

```markdown
## Session start

At the beginning of every session, before doing anything else, give me a
brief morning report:

1. Run `git log --oneline --since="24 hours ago"` — summarise what changed.
2. Run `git status` — flag uncommitted work.
3. Check for open PRs with `gh pr list` — note CI status.
4. Run the test suite — report pass/fail count.
5. Suggest the single highest-priority next task based on what you find.

Keep the report under 10 lines. No pleasantries.
```

## What it does

Every time you start a Claude Code session, the agent opens with a status
report instead of waiting for you to ask "where was I?" Saves 5–10 minutes
of context-switching every morning.

## Install

Copy the block above into the `CLAUDE.md` at the root of your project.
That's it — the next session picks it up automatically.
