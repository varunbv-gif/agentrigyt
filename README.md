# agent-rig

Config files that make Claude Code work for you instead of the other way around.

Every mod is free. Each one is a single file you copy into your project.

---

## Mods — 5 small changes

| # | Mod | What it does | File |
|---|-----|-------------|------|
| 01 | [Morning Briefing](mods/01-morning-briefing.md) | Session opens with a status report | CLAUDE.md rule |
| 02 | [Undo Button](mods/02-undo.md) | One word rolls back the agent's changes, and only its own | CLAUDE.md rule |
| 03 | [Proof Check](mods/03-proof-check.md) | Agent can't say "done" until tests pass | CLAUDE.md rule + optional hook |
| 04 | [Live Cost Meter](mods/04-live-cost-meter.md) | Watch every cent in real time | Status line |
| 05 | [Permanent Memory](mods/05-permanent-memory.md) | Tell it once, it remembers forever | CLAUDE.md rule |

**Want them all at once?** Copy [`mods/CLAUDE.md.example`](mods/CLAUDE.md.example) into your project root as `CLAUDE.md` (mods 01, 02, 03 and 05), then add the cost meter below.

---

## Quick start

Fastest path: copy the example file.

```bash
curl -o CLAUDE.md https://raw.githubusercontent.com/varunbv-gif/agentrigyt/main/mods/CLAUDE.md.example
```

Then set up the cost meter. Inside Claude Code, type:

```
/statusline show session cost in dollars, model name and context percentage
```

That's it. Next session, all five mods are active.

---

## Videos

| # | Video | What's in it |
|---|-------|-------------|
| 1 | 4 Claude Code Skills That Turn It Into A Completely Different Tool | hyperframes, figma, cso, ponytail |
| 2 | 6 Claude Code Skills That Replaced My Whole Workflow | 6 skills walkthrough |
| 3 | 5 Small Changes That Made My AI Run Itself | these 5 mods |

---

MIT
