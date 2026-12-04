# Permanent Memory

Add this to the end of your project's `CLAUDE.md`:

```markdown
## Memory

When I correct you or state a preference, remember it permanently:

1. Add it as a one-line bullet under "Learned rules" below, in this file.
2. Tell me the exact line you saved.
3. Never repeat a mistake that is already on the list.

If I say "forget [rule]", delete that bullet.

### Learned rules

- (none yet)
```

## What it does

You say "never use tabs" once. The agent writes the rule into `CLAUDE.md`.
Claude Code loads that file at the start of every session, so the rule is
there next time without you repeating it.

## Install

Copy the block above into your project's `CLAUDE.md`. Keep "Learned rules"
as the last section so new bullets land in one place.

## Example

After you say "always use single quotes in this project", the bottom of
your `CLAUDE.md` becomes:

```markdown
### Learned rules

- Use single quotes for all string literals.
```

## Tips

- Commit `CLAUDE.md` and the rules follow the project to every machine and
  teammate.
- Read the list now and then. Delete rules that no longer apply; a long
  list of stale rules gets followed less well than a short current one.
