---
description: Create a pull request with auto-filled title and summary from the commits on the current branch.
allowed-tools: [Bash, Read]
---

# Create PR

1. Run `git log main..HEAD --oneline` to see all commits on this branch.
2. Run `git diff main...HEAD` to see the full diff.
3. Read CLAUDE.md for PR conventions.
4. Draft:
   - Title: short, under 70 characters, describes the change
   - Summary: 2-3 bullet points of what changed and why
   - Test plan: how to verify this works
5. Create the PR using `gh pr create`.
6. Return the PR URL.
