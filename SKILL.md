---
name: boris-cherny-claude-code
description: All 58 Boris Cherny Claude Code tips — 42 from his 5 official threads (Jan–Feb 2026) + 16 additional from changelog v2.1.74–2.1.81, standalone posts, and the Pragmatic Engineer interview. Use this skill to answer questions about Claude Code setup, team patterns, customisation, worktrees, parallel execution, hooks, MCP, and verification workflows.
version: 1.1.0
source: "@bcherny on X · howborisusesclaudecode.com · Claude Code changelog · Pragmatic Engineer interview"
updated: 2026-03-23
---

# Boris Cherny's Claude Code Tips — Complete Collection (58 tips)

Boris Cherny is the creator of Claude Code. This skill captures all tips across his 5 official threads (Jan–Feb 2026), standalone posts, changelog releases v2.1.74–2.1.81, and the Pragmatic Engineer interview.

**Reading order matters.** These tips form a stack, not a menu. Thread 1 is the foundation. Thread 5 (/batch) only makes sense after Thread 4 (worktrees), which only makes sense after Thread 2 (team patterns). Implement in order.

---

## Thread 1 — Personal Setup
*Jan 2, 2026 · Tips 1–13*

### Tip 1 — Run 5 Claudes in parallel in your terminal
Number your tabs 1–5 and use system notifications to know when a Claude needs input, so you can context-switch without polling. Use 5 separate git checkouts to prevent collisions.
Setup: `code.claude.com/docs/en/terminal-config#iterm-2-system-notifications`

### Tip 2 — Also run 5–10 Claudes on claude.ai/code in parallel
Run these alongside your local terminal sessions. Hand off local sessions to web using `&`, or manually kick off sessions in Chrome. Use `--teleport` to move back and forth between terminal and web. Also start a few sessions from the Claude iOS app every morning and check in on them later throughout the day.

### Tip 3 — Use Opus 4.5 with thinking for everything
It's the best coding model available. Even though it's bigger and slower than Sonnet, because you have to steer it less and it has better tool use, it is **almost always faster** in the end.

### Tip 4 — Share a single CLAUDE.md with your whole team — in git
Check it into the repo. The whole team contributes multiple times a week. Any time you see Claude do something incorrectly, add it to `CLAUDE.md` so Claude knows not to do it next time. Other teams maintain their own `CLAUDE.md`s.

### Tip 5 — Tag @claude on coworkers' PRs during code review (GitHub only)
Use it to add something to `CLAUDE.md` as part of the PR itself. Uses the Claude Code GitHub Action (`/install-github-action`). This is Boris's version of **"Compounding Engineering"** — every review cycle makes Claude better on the next one. Note: GitHub-only feature.

### Tip 6 — Start most sessions in Plan mode
Shift+Tab twice to enter Plan mode. Iterate with Claude until you like its plan. Then switch into auto-accept edits mode — Claude can usually 1-shot it from a good plan.
> A good plan is really important.

### Tip 7 — Use slash commands for every "inner loop" workflow
Use them for anything you do many times a day. Commands are checked into git and live in `.claude/commands/`. Use inline bash to pre-compute git status and other info so commands run quickly and avoid back-and-forth with the model.
Example: `/commit-push-pr` — used dozens of times every day.

### Tip 8 — Use subagents for common PR workflows
- `code-simplifier` — simplifies the code after Claude is done working
- `verify-app` — detailed instructions for testing Claude Code end to end

Think of subagents as automating the most common workflows you do for most PRs.

```
.claude/agents/
  build-validator.md
  code-architect.md
  code-simplifier.md
  oncall-guide.md
  verify-app.md
```

### Tip 9 — Use a PostToolUse hook to auto-format code
Claude generates well-formatted code ~90% of the time. The hook handles the last 10% to avoid formatting errors in CI later.

```json
"PostToolUse": [{
  "matcher": "Write|Edit",
  "hooks": [{ "type": "command", "command": "bun run format || true" }]
}]
```

### Tip 10 — Don't use --dangerously-skip-permissions
Instead, use `/permissions` to pre-allow common bash commands you know are safe. Check into `.claude/settings.json` and share with the team.

Pre-allowed examples from Boris's setup:
- `Bash(bq query:*)`
- `Bash(bun run build:*)`
- `Bash(bun run test:*)`
- `Bash(bun run typecheck:*)`
- `Bash(find:*)`

### Tip 11 — Let Claude use all your tools — check .mcp.json into git
Claude searches and posts to Slack (via MCP), runs BigQuery queries (bq CLI), grabs error logs from Sentry. The `.mcp.json` is checked into the repo and shared with the team — so every engineer gets the same tool surface without individual setup.

```json
{
  "mcpServers": {
    "slack": { "type": "http", "url": "https://slack.mcp.anthropic.com/mcp" }
  }
}
```

### Tip 12 — For long-running tasks: verify with hooks or ralph-wiggum
Three options:
- **(a)** Prompt Claude to verify with a background agent when done
- **(b)** Use an agent Stop hook for deterministic verification
- **(c)** Use the **ralph-wiggum plugin** (by @GeoffreyHuntley)

Also use `--permission-mode=dontAsk` in sandboxes so Claude runs unblocked.

### Tip 13 — Give Claude a way to verify its work ← Most important
> "Probably the most important thing to get great results out of Claude Code. If Claude has that feedback loop, it will 2–3x the quality of the final result."

Verification looks different per domain: bash command, test suite, browser, phone simulator. **Invest in making this rock-solid.**

---

## Thread 2 — Team Tips
*Jan 31, 2026 · Tips 14–23*

### Tip 14 — Do more in parallel with git worktrees
Spin up 3–5 git worktrees at once, each running its own Claude session. It's the single biggest productivity unlock. Maintain a dedicated "analysis" worktree for logs and queries.

### Tip 15 — Pour your energy into the plan
Start every complex task in plan mode. Some engineers have Claude write the plan, then spin up a **second Claude to review it "as a staff engineer"** before implementation begins.

### Tip 16 — Invest in your CLAUDE.md ruthlessly
After every correction, end with: *"Update your CLAUDE.md so you don't make that mistake again."* Edit it over time until Claude's mistake rate measurably drops. Maintain project-specific notes directories referenced by `CLAUDE.md`.

### Tip 17 — Create your own skills and commit them to git
Examples from Boris's team:
- `/techdebt` — eliminates duplication across the codebase
- Context-dump commands for syncing multiple tools
- Analytics-engineer agents for data work

### Tip 18 — Let Claude fix bugs by itself
Wire in Slack MCP, paste bug threads and say "fix." Direct Claude at docker logs for distributed system troubleshooting — Claude pattern-matches across noisy log files. Stop micromanaging.

### Tip 19 — Level up your prompting
- Challenge Claude as a peer: make it justify its changes
- Ask it to scrap a mediocre solution and rewrite elegantly after gaining context
- Write detailed specs to minimise ambiguity before delegating

### Tip 20 — Optimise your terminal and environment
- Use **Ghostty** for rendering and color support
- Customise `/statusline` to show context usage, model, git branch
- Use **tmux** for task organisation
- Use **voice dictation** (fn+fn on macOS) for richer, faster prompts

### Tip 21 — Use subagents for harder problems
Append "use subagents" for harder problems — offloads tasks to keep the main agent's context clean. Route permission requests to Opus 4.5 as a **security gate** rather than primary worker.

### Tip 22 — Use Claude for data and analytics
Use the `bq` CLI to pull and analyse metrics on the fly. Maintain reusable database skills (BigQuery, Postgres, SQLite) checked into the codebase.

### Tip 23 — Use Claude Code for learning
- Enable "Explanatory" or "Learning" output style in `/config`
- Have Claude generate a **visual HTML presentation** explaining unfamiliar code
- Request ASCII diagrams of protocols
- Build spaced-repetition learning skills to capture understanding gaps

---

## Thread 3 — Customisation
*Feb 11, 2026 · Tips 24–35*

### Tip 24 — Configure your terminal
Run `/config` for themes (light/dark, 35+ themes). Run `/terminal-setup` to enable Shift+Enter for newlines. Run `/vim` for vim mode. Enable iTerm2 notifications or set a custom notifications hook.

### Tip 25 — Adjust effort level
Run `/model` to select Low, Medium, High, or Max effort levels. Boris personally uses **High** for everything.

### Tip 26 — Install plugins, MCPs, and skills
Run `/plugin` to browse the official Anthropic plugin marketplace. Create your own company-wide marketplace. Check `settings.json` into your codebase so team members auto-get the marketplaces on clone.

### Tip 27 — Create custom agents
Drop `.md` files in `.claude/agents/` with custom names, colors, tool sets, and permission modes. Invoke with the `--agent` flag or set a default agent. Use for code review, PR workflows, or any specialised task.

### Tip 28 — Pre-approve common permissions with wildcards
Use `/permissions` with wildcard syntax — e.g., `Bash(bun run *)`, `Edit(/docs/**)` — and check the resulting `settings.json` into git for the team.

### Tip 29 — Enable sandboxing
Run `/sandbox` to opt into Claude Code's open-source sandbox runtime for file and network isolation on macOS and Linux. Reduces permission prompts while improving safety.

### Tip 30 — Add a status line
Use `/statusline` to display model, directory, context usage, and cost below the composer. Everyone's status line looks different based on their workflow priorities.

### Tip 31 — Customise your keybindings
Run `/keybindings` to remap any key. Settings live-reload without restarting. Config stored in `~/.claude/keybindings.json`.

### Tip 32 — Set up hooks
Hooks can:
- Route permission requests to Slack for your team
- Nudge Claude at turn end to continue
- Pre/post-process tool calls
- Log tool calls deterministically

### Tip 33 — Customise your spinner verbs
Ask Claude to make the spinner verbs themed — e.g., Star Trek-style. Check into `settings.json` to share with your team.

### Tip 34 — Use output styles
Run `/config` and select "Explanatory," "Learning," or a custom output style to adjust Claude's tone, verbosity, and format per task. **Not just cosmetic — different styles activate different cognitive modes.**

### Tip 35 — Customise all the things — check settings.json into git
`settings.json` supports **37 settings** and **84 environment variables** via the `"env"` field. Check it into git so your whole team benefits automatically.

---

## Thread 4 — Git Worktree Support
*Feb 20, 2026 · Tips 36–40*

### Tip 36 — Use `claude --worktree` for isolation
Start Claude Code with `--worktree` to run in its own git worktree. Name it or have Claude name it. Add `--tmux` to launch in its own Tmux session. Worktrees are created at `<repo>/.claude/worktrees/<n>`.

### Tip 37 — Use worktree mode in the Desktop app
In the Claude Code Desktop app's Code tab, enable the **"☑ worktree mode"** checkbox.

### Tip 38 — Subagents now support worktrees
Ask Claude to "use worktrees for its agents." Especially powerful for large batched changes and code migrations. Available in CLI, Desktop, IDE extensions, web, and mobile.

Migration example:
> "Migrate all sync io to async. Batch up the changes, and launch 10 parallel agents with worktree isolation. Make sure each agent tests its changes end to end, then have it put up a PR."

### Tip 39 — Custom agents support git worktrees
Add `isolation: worktree` to your custom agent's frontmatter to make it **always run in its own worktree** automatically.

### Tip 40 — Worktree isolation without git
For Mercurial, Perforce, or SVN — define `WorktreeCreate` and `WorktreeRemove` hooks to get isolation benefits without using Git.

---

## Thread 5 — /simplify and /batch
*Feb 27, 2026 · Tips 41–42*

### Tip 41 — Use /simplify to improve code quality
Append `/simplify` after any code change. Runs parallel agents to review changed code for reuse opportunities, quality issues, and efficiency improvements in one pass.

> "hey claude make this change then run /simplify"

### Tip 42 — Use /batch for parallel code migrations
Interactively plan out a migration, then execute in parallel using dozens of agents. Each agent runs with full git worktree isolation and tests its work independently before opening a PR.

> Example: `/batch migrate src/ from Solid to React`

---

## Feature Announcements (March 2026)
*Individual posts — not part of a numbered thread*

- **`/loop`** — Schedule recurring tasks for up to 3 days. Example: `/loop babysit all my PRs, auto-fix build issues` · `/loop every morning give me a Slack summary`
- **`/btw`** — Ask Claude a side-chain question mid-task without adding it to conversation history. Single-turn, full context, does not interrupt the main workflow.
- **`/effort max`** — Unlimited-token deep reasoning. Levels: low · medium · high · max
- **Remote Control** — Run `claude --remote-control` to bridge your terminal session to claude.ai/code, iOS app, or Android app. Your machine keeps running the session.
- **Voice Mode** — Speak to Claude instead of typing in Desktop and Cowork apps. Push-to-talk via spacebar. Configurable via `keybindings.json` (`key: voice:pushToTalk`).
- **Setup Scripts** — Bash scripts that run before Claude launches on cloud environments.
- **`claude --name`** — Give sessions human-readable names at startup.
- **`/color`** — Change prompt input color to visually distinguish multiple parallel sessions.
- **PostCompact hook** — Fires after context compression. Receives `compact_summary` field. Use to re-inject instructions or trigger automation after compaction.

---

## Additional Tips — Beyond the 42
*Sources: standalone posts · Claude Code changelog v2.1.74–2.1.81 · Pragmatic Engineer interview*

### Tip 43 — Disable auto-generated terminal titles
*Jan 4, 2026*

Set `CLAUDE_CODE_DISABLE_TERMINAL_TITLE=1` to stop Claude Code from overwriting your terminal tab title. Add it to the `"env"` section of `settings.json` to make it permanent — essential when running multiple numbered tabs.

```json
{ "env": { "CLAUDE_CODE_DISABLE_TERMINAL_TITLE": "1" } }
```

### Tip 44 — Code Review is a managed service with REVIEW.md (GitHub only)
*March 9, 2026*

Enable at `claude.ai/admin-settings/claude-code`, install the GitHub App, select repos.
- Three trigger modes: once per PR open · on every push · manual via `@claude review` comment
- Add a `REVIEW.md` to your repo root for review-specific rules, separate from `CLAUDE.md`
- Severity tags: red = fix before merge · yellow = nit · purple = pre-existing bug
- Each finding includes collapsible extended reasoning

### Tip 45 — Claude Code Channels — Telegram and Discord bridge
*March 20, 2026 · v2.1.80+*

Two-way bridges between your running local session and external platforms.

```bash
claude --channels plugin:telegram@claude-plugins-official
```

- Message `claude` from your phone via Telegram while it has your repo open
- Also works as a webhook receiver for CI/deploy events
- Unlike Remote Control (you drive), Channels let external events push in
- Lock to allowlist: `/telegram:access policy allowlist`

### Tip 46 — Remote Control — full details
*Feb 24, 2026*

Three modes beyond the basic announcement:
- `claude remote-control` — server mode, waits for remote connections
- `claude --rc` — interactive with remote enabled, you can still type locally
- `/remote-control` — enable remote on an already-running session mid-conversation

Press spacebar to toggle a QR code for quick phone connection. Use `/mobile` to show QR code for the app. Add `--spawn worktree` so each incoming connection gets its own isolated git worktree. Enable permanently via `/config`.

### Tip 47 — `--bare` flag for scripted and CI use
*March 20, 2026 · v2.1.81*

`claude --bare` skips hooks, LSP, plugin sync, and skill directory walks for scripted `-p` calls. Use when invoking Claude Code programmatically in CI pipelines. Auto-memory fully disabled.

```bash
claude --bare -p "run the test suite and summarise failures" > ci-report.txt
```

### Tip 48 — `effort` frontmatter in skills and agents
*March 19, 2026 · v2.1.80*

Add `effort: high` (or `low` / `medium` / `max`) to a skill or agent's frontmatter. When invoked, it overrides the session's current effort level — so your `code-simplifier` always runs at high effort without the user setting it manually.

```yaml
---
name: code-simplifier
effort: high
---
```

### Tip 49 — Declare plugin marketplaces inline in settings.json
*March 19, 2026 · v2.1.80*

Use `source: 'settings'` to declare plugin marketplace entries directly in `settings.json` instead of pointing to git-hosted files. Enables fully self-contained team config — one file, zero external dependencies.

### Tip 50 — `rate_limits` field in statusline scripts
*March 19, 2026 · v2.1.80*

Statusline scripts now expose a `rate_limits` field with `used_percentage` and `resets_at` for both the 5-hour and 7-day windows. Build a status line that warns you before you hit limits across parallel sessions.

### Tip 51 — 1M context window is now default on Max / Team / Enterprise
*March 13, 2026 · v2.1.75*

Opus 4.6 defaults to a 1M context window on Max, Team, and Enterprise plans. No configuration needed — large repos and long sessions stay in context without compaction kicking in prematurely.

### Tip 52 — Memory file timestamps
*March 13, 2026 · v2.1.75*

`CLAUDE.md` and memory entries now include timestamps. Claude treats newer entries as more authoritative than older contradicting ones — corrections you add take precedence automatically.

### Tip 53 — `/context` with actionable suggestions
*March 12, 2026 · v2.1.74*

`/context` now surfaces actionable suggestions for context-heavy tools, memory bloat, and capacity warnings. Use it when approaching the context limit to understand what to trim before compaction kicks in.

### Tip 54 — `/rename` — name your session mid-conversation
*March 13, 2026 · v2.1.75*

`/rename <name>` sets a display name for the current session, visible on the prompt bar and in the Remote Control session list. Essential when running many parallel sessions.

### Tip 55 — `worktree.sparsePaths` for large monorepos
*March 14, 2026 · v2.1.76*

Set `worktree.sparsePaths` in settings to use git sparse-checkout with `claude --worktree`. Only the specified paths are checked out in each worktree — dramatically reduces disk usage when spinning up many parallel agents in a large monorepo.

```json
{ "worktree": { "sparsePaths": ["src/api", "src/shared"] } }
```

### Tip 56 — StopFailure hook for API error handling
*March 17, 2026 · v2.1.78*

New hook event `StopFailure` fires when a turn ends due to an API error. Use it to trigger alerts, retry logic, or fallback automations when Claude's turn fails — cleaner than polling.

```json
"StopFailure": [{
  "hooks": [{ "type": "command", "command": "notify-team.sh $SESSION_ID" }]
}]
```

### Tip 57 — Glob and grep beats RAG
*Pragmatic Engineer interview*

Claude Code's codebase search uses plain glob and grep driven by the model — and this outperformed local vector databases and recursive model-based indexing. Don't over-engineer context retrieval. Point Claude at your repo and let it search natively rather than building RAG pipelines.

### Tip 58 — Always finish migrations
*Pragmatic Engineer interview*

When you start a migration — framework upgrade, API change, refactor — always finish it before closing the session. Partially-migrated codebases confuse both humans and models. Claude will be less effective in future sessions if it encounters inconsistent patterns mid-migration.

---

## The Stack (Implementation Order)

These tips are not a menu. They are a stack. Each thread presupposes the previous.

```
Thread 1 (Tips 1–13)    → Foundation: parallelism, planning, CLAUDE.md
Thread 2 (Tips 14–23)   → Team layer: shared config, worktrees, skills
Thread 3 (Tips 24–35)   → Customisation: output styles, agents, sandboxing
Thread 4 (Tips 36–40)   → Native isolation: worktree support
Thread 5 (Tips 41–42)   → Compound ops: /simplify, /batch (requires Threads 1–4)
Tips 43–58              → Changelog and interview: surgical improvements
```

You cannot run `/batch` intelligently until you have burned through enough parallel worktree sessions to know where human checkpoints belong.

---

*Source: @bcherny on X · howborisusesclaudecode.com · Claude Code changelog v2.1.74–2.1.81 · Pragmatic Engineer interview*
*Compiled: March 2026 · Tips 43–58 extend the original 42*
