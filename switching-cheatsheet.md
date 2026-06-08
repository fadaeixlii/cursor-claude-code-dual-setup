# Cursor + Claude Code Switching Cheatsheet

## The One Question

**"Am I typing or delegating?"**

Typing → Cursor
Delegating → Claude Code

---

## Use Cursor When:

- Writing a new component or function
- Styling / CSS work
- Quick one-line fixes
- Exploring code (jump to definition, find references)
- Frontend/UI iteration (need visual feedback fast)
- Writing tests for a single file
- Any task where you want suggestions AS you type

**Cursor's edge:** Tab autocomplete predicts entire logical blocks.
Inline diffs show changes in context. You stay in flow.

---

## Use Claude Code When:

- Refactoring across 3+ files
- "Update all X to Y throughout the codebase"
- Running tests, fixing failures, repeating until green (/loop)
- End-of-day workflow: /review-pr → /commit → /create-pr
- Debugging a complex issue (Claude reads the full codebase)
- Dependency upgrades with test verification
- Any task you'd describe in one sentence and walk away

**Claude Code's edge:** Reads your entire codebase via CLAUDE.md.
Works autonomously. 67% blind quality test wins. 5.5x fewer tokens.

---

## Daily Rhythm

| Time | Tool | Task |
|---|---|---|
| Morning | Cursor | Build features. Accept tab suggestions. Stay in flow. |
| Midday | Claude Code | Multi-file refactor or complex debugging. Delegate. |
| Afternoon | Cursor | Build on top of the refactor. Back to typing. |
| End of day | Claude Code | /review-pr, /commit, /create-pr. 3 minutes. Done. |

You'll switch 3-4 times per day. That's normal.

---

## Cost

| Tool | Plan | Price |
|---|---|---|
| Cursor | Pro | $20/month |
| Claude Code | Pro | $20/month |
| **Total** | | **$40/month** |

That's less than Cursor Ultra ($200/month) alone.
And you get better autonomous capability from Claude Code.

---

## Setup Priority

1. **CLAUDE.md** — the single most important file. Write it first.
2. **/commit** command — saves 3 min per commit, used 5+ times/day.
3. **/create-pr** command — saves 5 min per PR.
4. **/review-pr** command — catches bugs you miss after a long day.
