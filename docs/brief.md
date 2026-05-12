# claude-dispatch

Internal web dashboard to manage Claude Code sessions for an engineering team.

## Why

The Claude Code CLI is powerful but has UX friction:
- Console renders markdown poorly
- Input is single-line text, no autocomplete UI for `@files`, `/skills`, `#agents`
- Hard to track multiple parallel sessions across tickets
- No visual diff, no notifications when sessions need attention
- Worktree management is manual and accumulates orphans
- No native JIRA / PR flow integration

`claude-dispatch` brings the same Claude Code experience to a web UI, with parallel-session orchestration on top.

## Non-goals

- Replace the CLI for power users (the CLI stays the source of truth)
- Build an IDE (we have VS Code)
- Be a public/multi-tenant product (internal team tool only)
- Support users without their own Claude Code license

## Authentication & cost model

- Each dev runs `claude-dispatch` against their own machine, authenticated with their own Claude Code OAuth (`~/.claude/.credentials.json`)
- All sessions consume the dev's personal Claude Pro/Max subscription, not Anthropic API credits
- Implementation: spawn the `claude` CLI binary as a subprocess - inherits the user's auth automatically

This is the explicit reason we chose the spawn-CLI approach over the Anthropic Agent SDK.

## Core architecture decision

**Backend spawns `claude` CLI as subprocess** (not Agent SDK, not direct Anthropic API).

Tradeoffs accepted:
- Pro: identical to CLI behavior, all skills/commands/agents/MCP/settings work as-is, uses existing OAuth
- Pro: zero API cost, charges to existing subscription
- Con: more fragile (parsing CLI output, no stable API contract)
- Con: PTY required for interactive permission prompts (`node-pty`)

Sessions are persisted by the CLI itself in `~/.claude/projects/<encoded-cwd>/<session-id>.jsonl`. The dashboard reads these directly for transcript history.

## Features

### MVP (must have to be useful)

1. **Session list** - all sessions grouped by project/cwd, with status (idle/running/waiting-input/waiting-permission/done/failed)
2. **Create session** - choose cwd, optional initial prompt, spawns `claude --session-id <uuid>`
3. **Transcript view** - render the session's JSONL with proper markdown, syntax-highlighted code, collapsible tool calls
4. **Send message** - input box that resumes the session and streams response
5. **Diff viewer** - file changes made during a session, with side-by-side or inline view
6. **Worktree per session** - auto-create a git worktree on session start, isolating filesystem changes
7. **Notifications** - desktop notification when a session finishes or requests permission

### Phase 2 (makes it indispensable)

8. **JIRA integration** - create session from a ticket: pulls description/comments as initial context, names branch/worktree after the ticket
9. **PR flow** - one-click `/create-pr` skill invocation with ticket context pre-filled
10. **Permission approval queue** - surface tool approvals as UI prompts (with diff/command preview) instead of `bypassPermissions`
11. **Templates / presets** - "review PR", "fix bug", "add tests" with predefined system prompt + permission mode + skills
12. **Fork from message N** - take a session, fork at any point in the transcript, try a different approach
13. **Full-text search** - across all session transcripts ("which session did we touch X?")
14. **Quick actions** - test/commit/push buttons that both execute directly and feed the result back into the session

### Phase 3 (nice to have)

15. **Pre-flight checks** - before session start: branch clean, master up to date, deps installed, with auto-fix
16. **Worktree cleanup** - when a session's PR merges, delete the worktree automatically
17. **Personal usage stats** - tokens used, sessions per day, time-to-done

### Explicitly rejected (low ROI / scope creep)

- Real-time multi-user collaboration on a single session (CRDT complexity, edge case)
- Embedded code editor (use VS Code)
- RBAC / per-user permissions (each dev runs their own instance)
- Custom plugin system (Claude Code already has skills/MCP)
- Voice / TTS / mobile app (novelty, no real use)
- Team-wide leaderboards / surveillance-style analytics
- Branching tree of "alternative timelines" (fork-from-N covers 90% of value)

## Open technical questions to resolve next session

1. **Stack choice** - Vue 3 + Express is one natural option. Alternatives: SvelteKit, Next.js, Tauri (desktop app)?
2. **Local app vs server** - is this a per-dev local app (run `claude-dispatch` on your laptop) or a shared server? Local is simpler (no auth/multitenancy, OAuth lives where the user is). Server complicates auth but enables central management.
3. **Streaming protocol** - SSE vs WebSocket for transcript streaming
4. **Process model** - one `claude` process per active session (PTY-managed), or `claude --print` invocations per message
5. **Storage** - read JSONL directly each request, or index into SQLite for fast list/search?
6. **Worktree strategy** - one per session always, or opt-in? Where to put them (`.dispatch-worktrees/` next to repo)?

## What's already decided

- Name: `claude-dispatch`
- Auth: OAuth via spawned `claude` CLI (per-user license)
- Approach: spawn CLI subprocess, not Agent SDK
- Audience: internal engineering team only
- License model: each dev brings their own subscription

## Recommended first steps for next session

1. Decide stack + local-vs-server question (see Open technical questions #1, #2)
2. Decide process model (see #4)
3. Scaffold project: `package.json`, basic Express server, basic Vue/whatever frontend
4. Spike: spawn `claude --print "hello"` from the backend, capture stdout, render in browser
5. Spike: read `~/.claude/projects/` and list sessions for the current cwd
6. Then iterate toward MVP features in order

## Reference: where Claude Code stores things

- Sessions (transcripts): `~/.claude/projects/<url-encoded-cwd>/<session-id>.jsonl`
- OAuth credentials: `~/.claude/.credentials.json`
- User-level settings/skills/agents: `~/.claude/`
- Project-level overrides: `<project>/.claude/`
- Per-line JSONL events: `{ type: 'user' | 'assistant' | 'tool_use' | 'tool_result' | ... }`
