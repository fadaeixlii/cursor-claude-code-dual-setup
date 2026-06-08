---
description: Stage changes, read the diff, and write a conventional commit message following project conventions.
allowed-tools: [Bash, Read]
---

# Smart Commit

1. Run `git status` and `git diff --staged` to see what's changed.
2. If nothing is staged, stage all modified files (not untracked).
3. Read CLAUDE.md for commit message conventions.
4. Write a conventional commit message:
   - Type: feat / fix / refactor / docs / test / chore
   - Scope: the area of code changed (optional)
   - Subject: what changed and why, under 72 characters
   - Body: only if the "why" isn't obvious from the subject
5. Show the proposed message. Ask for confirmation.
6. Commit with the message.
