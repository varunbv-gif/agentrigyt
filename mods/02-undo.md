# Undo Button

Add this to your project's `CLAUDE.md`:

```markdown
## Undo

Before your first edit in any task, run `git status --porcelain` and note
which files already have uncommitted changes. Those are mine.

Keep a running list of every file you create or modify during the task.

When I say "undo", roll back only your own changes from the current task:

1. Files you modified that were clean before you touched them:
   `git checkout -- <file>` for each one.
2. Files you created: delete each one by name.
3. Files that already had my uncommitted changes before you edited them:
   do not touch them. List them and ask me what to do.
4. Report what was rolled back (file count and names).

Never run `git checkout -- .`, `git reset --hard` or `git clean`. Undo only
the files on your list.
```

## What it does

One word undoes what the agent just did. No digging through git, no
figuring out which files it touched. Say "undo" and its changes are gone.

It only reverts the agent's own files. Anything you had uncommitted before
the task started is left alone.

## Install

Copy the block above into your project's `CLAUDE.md`.

## Built-in alternative

Claude Code also has `/rewind` (or press Esc twice on an empty prompt),
which restores files the agent edited with its own editing tools. It does
not track files that only shell commands changed, which is where this rule
helps.

## Safety note

Undo restores files to the last commit, so commit often. If the agent
edited a file that already had your uncommitted changes, it will stop and
ask instead of guessing, because git cannot separate your edits from its
own in that file.
