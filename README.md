# Cursor + Claude Code Dual Setup

The setup I use daily. Cursor for typing. Claude Code for delegating.
$40/month for both. Here's the switching framework + starter config.

## What's Inside

```
├── CLAUDE.md                      ← project context file (Claude Code reads this every session)
├── .claude/
│   └── commands/
│       ├── commit.md              ← /commit: stages + writes conventional commit message
│       ├── create-pr.md           ← /create-pr: opens PR with auto-filled summary
│       └── review-pr.md          ← /review-pr: reads diff, flags issues, scores confidence
├── switching-cheatsheet.md        ← when to use Cursor vs Claude Code (one-page framework)
├── .gitignore
├── LICENSE
└── README.md
```

## The Framework: Accelerator vs Delegator

| | Cursor | Claude Code |
|---|---|---|
| **Role** | Accelerator | Delegator |
| **You are** | Writing code | Describing tasks |
| **Best for** | Tab completion, inline diffs, single-file edits | Multi-file refactors, test loops, PRs |
| **Feels like** | Fast copilot beside you | Junior dev working in the background |
| **Cost** | $20/mo (Pro) | $20/mo (Pro) |
| **Wins at** | Best autocomplete in 2026 | 67% blind quality tests won |

## The Switch Point

One question: **"Am I typing or delegating?"**

- Typing a component → Cursor
- Refactoring 12 files → Claude Code
- Styling a page → Cursor
- Running tests and fixing failures → Claude Code
- Writing a function → Cursor
- Creating a PR with summary → Claude Code

## Quick Setup

### 1. Install both
```bash
# Cursor
# Download from cursor.com — $20/mo Pro plan

# Claude Code
npm install -g @anthropic-ai/claude-code
# $20/mo Pro plan via Anthropic
```

### 2. Copy CLAUDE.md to your project root
```bash
cp CLAUDE.md /path/to/your/project/CLAUDE.md
```
Edit it with your project's conventions, file structure, and rules.
This file loads every Claude Code session. It's what makes autonomous work accurate.

### 3. Copy the 3 commands
```bash
cp -r .claude/ /path/to/your/project/.claude/
```

### 4. Try the daily workflow
- Morning: Open Cursor. Build features. Accept tab suggestions.
- Midday: Hit a multi-file task. Switch to terminal. Use Claude Code.
- End of day: Run `/review-pr`, `/commit`, `/create-pr` in Claude Code.

## The 3 Commands

### /commit
Stages changes, reads the diff, writes a conventional commit message.
Follows your project's commit conventions from CLAUDE.md.
Saves ~3 minutes per commit.

### /create-pr
Opens a PR with title and summary auto-filled from the commits.
Reads the full diff and writes a description a reviewer can actually use.
Saves ~5 minutes per PR.

### /review-pr
Reads the current diff and checks for:
- Security issues (hardcoded secrets, missing auth)
- Logic errors (inverted conditions, missing edge cases)
- Style violations (based on CLAUDE.md conventions)
Returns findings with confidence scores (high/medium/low).
Catches things you miss after staring at code all day.

## Why Not Just Use One Tool?

| Task | Cursor only | Claude Code only | Both |
|---|---|---|---|
| Write a component | Fast (tab complete) | Slow (overkill) | **Use Cursor** |
| Refactor 12 files | 40 min (manual) | 8 min (autonomous) | **Use Claude Code** |
| Quick one-line fix | Instant | Overkill | **Use Cursor** |
| End-of-day PR | Manual | 3 min automated | **Use Claude Code** |
| Daily cost | $20/mo | $20/mo | **$40/mo total** |

Cursor Ultra alone is $200/mo. This combo gives you better autonomous
capability at 80% less cost.

## Author

**Mohammad M.** — Full-stack developer. Uses Cursor + Claude Code daily.
7 custom commands. 60 minutes saved per day.

- [LinkedIn](https://linkedin.com/in/fadaeixlii)
- [GitHub](https://github.com/fadaeixlii)

---

Star this repo if it saved you time. Follow for more.
