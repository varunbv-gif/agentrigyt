# Proof Check

Add this to your project's `CLAUDE.md`:

```markdown
## Definition of done

You are not done until the tests pass. Every time you believe a task is
complete:

1. Run the full test suite (`npm test`, `pytest`, `go test ./...` — whatever
   this project uses).
2. If any test fails, fix it before reporting completion.
3. Only say "done" after every test is green.

Never skip this step. Never report partial success as done.
```

## What it does

The agent can no longer say "done" and walk away from broken code. It has to
prove the work is finished by running the tests itself. "Done" finally means
done.

## Install

Copy the block above into your project's `CLAUDE.md`.

## Going further

For an automated version that doesn't rely on the agent following rules, add
a Stop hook. Create `.claude/hooks/proof-check.sh` (swap `npm test` for your
project's test command):

```bash
#!/bin/bash
input=$(cat)
# Already continuing because of this hook? Let it stop, to avoid a loop.
if echo "$input" | grep -q '"stop_hook_active": *true'; then exit 0; fi

if ! out=$(npm test 2>&1); then
  echo "Tests are failing. Fix them before you finish:" >&2
  echo "$out" | tail -20 >&2
  exit 2
fi
```

Make it executable (`chmod +x .claude/hooks/proof-check.sh`), then add this
to `.claude/settings.json`:

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": ".claude/hooks/proof-check.sh"
          }
        ]
      }
    ]
  }
}
```

This runs the tests every time the agent tries to stop. Exit code 2 blocks
the stop and hands the failing output back to the agent, so it keeps
working. If the tests still fail after that retry, the hook lets it stop
rather than loop forever, and you will see the failure in its last message.
