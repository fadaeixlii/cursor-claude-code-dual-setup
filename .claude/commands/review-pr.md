---
description: Review the current diff for bugs, security issues, and style violations before pushing.
allowed-tools: [Bash, Read]
---

# Review PR

1. Run `git diff` (unstaged) and `git diff --staged` (staged) to see all changes.
2. Read CLAUDE.md for project conventions and rules.
3. Check for:
   - **Security:** hardcoded secrets, API keys, missing auth checks, SQL injection
   - **Logic:** inverted conditions, off-by-one errors, missing edge cases, race conditions
   - **Style:** violations of conventions defined in CLAUDE.md
   - **Quality:** unused imports, dead code, missing error handling
4. For each finding, report:
   - File and line number
   - What the issue is
   - Confidence: HIGH / MEDIUM / LOW
   - Suggested fix (one line)
5. If no issues found, say "Looks good. No issues found."
6. End with a summary: X findings (Y high, Z medium, W low).
