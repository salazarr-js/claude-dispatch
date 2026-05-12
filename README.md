# claude-dispatch

Internal web dashboard for managing Claude Code sessions across an engineering team.

`claude-dispatch` wraps the Claude Code CLI in a web UI: render markdown properly, autocomplete `@files` / `/skills` / `#agents`, run multiple sessions in parallel under isolated git worktrees, and surface diffs, notifications, and permission prompts visually — without giving up the CLI's auth, skills, MCP, or settings.

> **Status:** planning. See [`BRIEF.md`](./BRIEF.md) for the full scope, non-goals, and open technical questions.

---

## Why this exists

The Claude Code CLI is powerful but has friction:

- Console renders markdown poorly and tool calls are noisy.
- Single-line input, no autocomplete UI for `@files`, `/skills`, `#agents`.
- Hard to track parallel sessions across tickets.
- No visual diff, no notifications when a session needs attention.
- Manual worktree management accumulates orphans.
- No native JIRA / PR flow integration.

`claude-dispatch` keeps the CLI as the source of truth (it spawns `claude` as a subprocess) and layers a web UI on top.

## How it works (planned)

- Backend spawns the `claude` CLI as a subprocess — **not** the Agent SDK, **not** direct Anthropic API calls.
- Each dev runs `claude-dispatch` against their own machine. Auth is inherited from `~/.claude/.credentials.json`, so all usage charges to the dev's personal Claude Pro/Max subscription (zero API cost).
- Sessions are persisted by the CLI itself in `~/.claude/projects/<encoded-cwd>/<session-id>.jsonl`; the dashboard reads those files directly.
- Each session optionally lives in its own git worktree so filesystem changes are isolated.

See [`BRIEF.md`](./BRIEF.md) for the full architectural rationale and tradeoffs.

## Non-goals

- Replace the CLI for power users.
- Build an IDE (VS Code already exists).
- Be a public / multi-tenant SaaS product.
- Support users who don't have their own Claude Code subscription.

## Roadmap (abbreviated)

**MVP** — session list, create/resume, transcript with rendered markdown + collapsible tool calls, send-message streaming, diff viewer, worktree-per-session, desktop notifications.

**Phase 2** — JIRA integration, one-click PR flow, permission-approval queue, templates/presets, fork-from-message-N, full-text search across transcripts, quick actions (test/commit/push).

**Phase 3** — pre-flight checks, automatic worktree cleanup on PR merge, personal usage stats.

Full list (including explicitly rejected ideas) lives in [`BRIEF.md`](./BRIEF.md).

---

## Prior art / inspiration

These tools cover overlapping ground and are worth studying before we build. The short version: most existing options are **desktop apps** (Electron / Tauri / native Mac) optimized for a single dev. `claude-dispatch` is the same shape but web-delivered and tuned to a JIRA → branch → PR flow.

| Tool | Form factor | What to steal | Where we diverge |
|---|---|---|---|
| **[Conductor](https://www.conductor.build/)** | Native Mac app | Three-panel layout (sidebar of workspaces, chat in middle, live git diff + terminal on right). Worktree-per-agent. `@file` tagging and slash-command palette. | Mac-only; we want web so a dev can run it on Linux dev boxes and reach it from any browser. No JIRA-native flow. |
| **[Crystal / Nimbalyst](https://github.com/stravu/crystal)** (by Stravu) | Electron desktop app | "Run the same prompt across N worktrees and compare results" pattern. Strong worktree lifecycle: isolated dev, conflict prevention, auto-cleanup, branch management, diff visualization. Open-source — read their code. | They lean into "compare N approaches"; we lean into "manage many tickets in flight". Crystal was retired in Feb 2026 and continues as Nimbalyst. |
| **[Claudia](https://github.com/getAsterisk/claudia)** (by Asterisk, YC) | Tauri 2 + React + Rust desktop app | Session **checkpoints** with branching history, restore/fork from any point, diff viewer between checkpoints. OS-level sandboxing (Linux seccomp, macOS Seatbelt). Custom-agent management. AGPL, open source. | Desktop-only; checkpoint model is heavier than our "fork-from-message-N". |
| **[Claude Code Desktop](https://code.claude.com/docs/en/desktop)** | Anthropic's official desktop app | Reference for what Anthropic considers the canonical UI. Stay close where it makes sense, diverge where the team's workflow needs more. | First-party but not parallel-session-oriented and not extensible to a JIRA / PR flow. |

### Adjacent ideas worth borrowing from

- **Aider** — terminal-based pair programming, has a clean diff-and-confirm loop worth mimicking for the permission-approval queue.
- **OpenHands** (formerly OpenDevin) — web UI for autonomous agents; look at how they surface long-running tool calls without overwhelming the user.
- **Cursor / Continue.dev** — the autocomplete UX for `@file` / `@symbol` mentions is the bar to clear for our input box.

### Specific UX patterns we should copy

1. **Workspace sidebar with status pips** (Conductor): one row per session, color-coded for idle / running / waiting-permission / done.
2. **Side-by-side worktree + chat + diff** (Conductor, Crystal): three-panel default, collapsible.
3. **Permission prompt as a UI card with diff/command preview** (Claudia, Crystal): never `bypassPermissions`; surface the actual command/file and require a click.
4. **Fork from any message** (Claudia checkpoints): cheap, no CRDT needed — just spawn a new session with a truncated transcript.
5. **Worktree auto-cleanup on PR merge** (Crystal): the boring feature that determines whether the tool is actually usable after 6 months.

---

## Getting started

Project hasn't been scaffolded yet. See [`BRIEF.md`](./BRIEF.md) — *"Recommended first steps for next session"* — for the spike plan:

1. Decide stack (Vue 3 + Express? SvelteKit? Tauri?) and local-vs-server model.
2. Decide process model (long-lived PTY-managed `claude` per session vs. `claude --print` per message).
3. Scaffold `package.json`, basic server, basic frontend.
4. Spike: spawn `claude --print "hello"`, capture stdout, render in browser.
5. Spike: read `~/.claude/projects/` and list sessions for the current cwd.

## License

Internal team tool. Not licensed for external distribution.
