# Boris Cherny's Claude Code Tips — Complete Collection

**58 tips** across Boris Cherny's 5 official threads (Jan–Feb 2026), the Claude Code changelog (v2.1.74–2.1.81), standalone posts, and the Pragmatic Engineer interview.

> Boris Cherny is the creator of Claude Code.

The [original collection](https://howborisusesclaudecode.com) covers 42 tips from the 5 threads. This repo extends it with **16 additional tips** (Tips 43–58) from changelog releases and interviews that haven't been widely compiled.

---

## Install

```bash
mkdir -p ~/.claude/commands
curl -L -o ~/.claude/commands/boris-cherny.md \
  https://raw.githubusercontent.com/YOUR_USERNAME/boris-cherny-claude-code/main/SKILL.md
```

Then in any Claude Code session:

```
/boris-cherny
```

Ask questions like:
- *"What's the most important tip?"* → Tip 13 (verification)
- *"How do I set up parallel sessions?"* → Tips 1–2, 14, 36–38
- *"What goes in CLAUDE.md?"* → Tips 4, 16, 52
- *"How do I run /batch safely?"* → Tips 36–42

---

## What's in here

| Tips | Thread | Date | Topic |
|------|--------|------|-------|
| 1–13 | Thread 1 | Jan 2, 2026 | Personal setup — parallelism, plan mode, CLAUDE.md |
| 14–23 | Thread 2 | Jan 31, 2026 | Team patterns — worktrees, skills, prompting |
| 24–35 | Thread 3 | Feb 11, 2026 | Customisation — output styles, agents, sandboxing |
| 36–40 | Thread 4 | Feb 20, 2026 | Native worktree support |
| 41–42 | Thread 5 | Feb 27, 2026 | /simplify and /batch |
| 43–58 | Changelog + interviews | Mar 2026 | --bare, effort frontmatter, StopFailure hook, rate_limits, sparse worktrees, and more |

---

## The key insight

These tips are not a menu. They are a **stack**. Thread 5 (`/batch`) only makes sense once you have native worktree support (Thread 4), which only makes sense once you have team CLAUDE.md patterns in place (Thread 2). Implement in order.

---

## Tips 43–58 — What's new beyond the 42

| Tip | Description |
|-----|-------------|
| 43 | Disable auto-generated terminal titles (`CLAUDE_CODE_DISABLE_TERMINAL_TITLE=1`) |
| 44 | Code Review managed service + `REVIEW.md` (GitHub only) |
| 45 | Claude Code Channels — Telegram/Discord bridge |
| 46 | Remote Control full details — 3 modes, `--spawn worktree`, QR code spacebar |
| 47 | `--bare` flag for CI/scripted use |
| 48 | `effort` frontmatter in skills and agents |
| 49 | Declare plugin marketplaces inline in `settings.json` |
| 50 | `rate_limits` field in statusline scripts |
| 51 | 1M context window default on Max/Team/Enterprise |
| 52 | Memory file timestamps — newer entries win |
| 53 | `/context` with actionable suggestions |
| 54 | `/rename` — name sessions mid-conversation |
| 55 | `worktree.sparsePaths` for large monorepos |
| 56 | `StopFailure` hook for API error handling |
| 57 | Glob and grep beats RAG (Pragmatic Engineer interview) |
| 58 | Always finish migrations (Pragmatic Engineer interview) |

---

## Sources

- [@bcherny on X](https://x.com/bcherny) — 5 threads, Jan–Feb 2026
- [howborisusesclaudecode.com](https://howborisusesclaudecode.com) — compiled by @CarolinaCherry
- Claude Code changelog v2.1.74–2.1.81
- Pragmatic Engineer interview
