# Live Cost Meter

This one is not a `CLAUDE.md` rule. It is a status line: a line at the
bottom of Claude Code that updates while the agent works.

## Install (one command)

Inside Claude Code, type:

```
/statusline show session cost in dollars, model name and context percentage
```

Claude Code writes a small script into `~/.claude/` and updates your
settings for you. The meter appears straight away.

To remove it: `/statusline delete`.

## Install by hand

If you would rather see exactly what runs, create `~/.claude/statusline.sh`:

```bash
#!/bin/bash
input=$(cat)
cost=$(echo "$input" | jq -r '.cost.total_cost_usd // 0')
model=$(echo "$input" | jq -r '.model.display_name')
ctx=$(echo "$input" | jq -r '.context_window.used_percentage // 0')
printf '$%.2f | %s | context %.0f%%' "$cost" "$model" "$ctx"
```

Make it executable (`chmod +x ~/.claude/statusline.sh`), then add this to
`~/.claude/settings.json`:

```json
{
  "statusLine": {
    "type": "command",
    "command": "~/.claude/statusline.sh"
  }
}
```

The script needs `jq` installed. On Windows, use the one-command install
above instead.

## What it does

Claude Code passes session data to the script as JSON, and whatever the
script prints becomes the status line. You watch the cost climb while the
agent works — no more month-end surprises.

## What the number means

- It is an estimate, worked out on your machine at list price. It can
  differ from your actual bill.
- It resets to $0.00 when you start a new session with `/clear`.
- On a Pro or Max subscription you are not billed per token, so treat it
  as a measure of how heavy a session is, not as money owed. `/usage`
  shows how much of your plan you have used.

## Tip

Pair this with mod 01 (Morning Briefing). The briefing tells you what the
agent plans to do; the meter tells you what it is costing.
