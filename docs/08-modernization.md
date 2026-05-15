---
sidebar_position: 9
title: Modernization Plan
description: "Prioritized backlog of upgrades — Tool Search, Memory Tool, taskBudget, sessionStore, sandboxing, and more."
slug: /08-modernization
---

# Modernization Plan

After the OpenClaw teardown, the new stack is solid but **conservative** — it uses the SDK as it existed in early April. Anthropic shipped a lot in the past 6 months. This is the prioritized backlog of upgrades that would make the most impact on this specific setup.

> Source: standalone research pass, 2026-05-14. Every claim cites a CHANGELOG line or docs page.

## Tier 1 — Quick wins (do these first)

### 1. Tool Search + Programmatic Tool Calling

**Problem:** ~40 MCP tools across `paperclip` + `convergekit-*` per-domain servers + slack are loaded into context for every Slack message. Tool definitions alone burn ~85% more tokens than necessary (Anthropic's own number).

**Fix:** Add `betas: ["advanced-tool-use-2025-11-20"]` in the bridge's SDK options. Mark `paperclip` and the active-domain MCP as `alwaysLoad: true`; let everything else defer behind the Tool Search Tool. Programmatic Tool Calling lets Claude write Python that orchestrates tools in a sandbox and returns only filtered results — kills round-trips for the digest jobs that fan out across N domains.

**Where:** `~/conductor/slack-bridge/src/session-manager.ts` `query()` options; `~/conductor/slack-bridge/src/config.ts` per-MCP `alwaysLoad` flags.

**Source:** [https://www.anthropic.com/engineering/advanced-tool-use](https://www.anthropic.com/engineering/advanced-tool-use)

### 2. Memory Tool — per-agent persistent learning

**Problem:** "main" and "angela" personas are file-backed, but cross-session learning depends on you (or them) editing `MEMORY.md` by hand. There's no autonomous accumulation of facts across Slack threads.

**Fix:** Wire the memory tool with `betas: ["context-management-2025-06-27"]` and a per-agent dir:

- `~/Work/clawd-workspace/memory/main/`
- `~/Work/clawd-workspace/angela/memory/`

The tool itself is client-side, so the storage is yours. ~84% token reduction in extended workflows per Anthropic.

**Source:** [https://docs.claude.com/en/docs/agents-and-tools/tool-use/memory-tool](https://docs.claude.com/en/docs/agents-and-tools/tool-use/memory-tool)

### 3. `taskBudget` for cron jobs

**Problem:** Launchd cron jobs (digest, gmail-triage, board-alerts) run with no token cap. A bug or an infinite-loop prompt could burn through the daily quota silently.

**Fix:** Migrate from `claude -p` shell-out to Agent SDK in `paperclip-dispatcher` (already half-done — `run-dispatch.sh` exists). Add `taskBudget: { input: 200_000, output: 100_000 }` per call so the model self-paces inside a fixed envelope.

**Where:** `~/Work/paperclip-dispatcher/src/index.ts` — `query()` options.

**Source:** TS SDK 0.2.84+ [https://github.com/anthropics/claude-agent-sdk-typescript/blob/main/CHANGELOG.md](https://github.com/anthropics/claude-agent-sdk-typescript/blob/main/CHANGELOG.md)

### 4. `startup()` pre-warm in the Slack bridge

**Problem:** First Slack message after bridge startup or after a long idle is ~20× slower than steady-state. Cold-start fork of the SDK runtime.

**Fix:** Call `startup()` once at boot in `src/index.ts` after Bolt connects. Costs nothing; new threads start instantly.

**Source:** TS SDK 0.2.89 [https://github.com/anthropics/claude-agent-sdk-typescript/blob/main/CHANGELOG.md](https://github.com/anthropics/claude-agent-sdk-typescript/blob/main/CHANGELOG.md)

### 5. `sessionStore` adapter — survive bridge restarts

**Problem:** Per-thread session continuity (`resume: threadSessionId`) lives in an in-memory Map. Restart the bridge, every thread loses its conversation history.

**Fix:** Implement a `SessionStore` adapter against Supabase (the Iaminawe-wide DB). Reference adapters for S3/Redis/Postgres exist in the Python SDK examples — copy the Postgres one. Then conversations survive across reboots and across machines.

**Where:** New file `~/conductor/slack-bridge/src/session-store-supabase.ts`. Wire via `query({ sessionStore: new SupabaseSessionStore(…) })`.

**Source:** TS SDK 0.2.113+, Python adapters at `claude-agent-sdk-python/examples/session_stores/` [https://github.com/anthropics/claude-agent-sdk-python/blob/main/CHANGELOG.md](https://github.com/anthropics/claude-agent-sdk-python/blob/main/CHANGELOG.md)

## Tier 2 — Behavioural improvements

### 6. Sandboxing for cron agents

Heartbeat-driven Paperclip cron agents currently run with full home-dir access. Enable `sandbox: { enabled: true, failIfUnavailable: true }` in the SDK call. macOS Seatbelt jails the filesystem to `cwd` and routes network through a proxy allowlist. 84% fewer permission prompts; meaningful blast-radius reduction.

**Source:** [https://www.anthropic.com/engineering/claude-code-sandboxing](https://www.anthropic.com/engineering/claude-code-sandboxing)

### 7. `/goal` for "drain the queue" jobs

Move open-ended cron jobs (gmail-triage, board-alerts) from "run a prompt once" to "run until queue is empty". `/goal` ships in Code 2.1.139+ and has an SDK equivalent (loop until condition).

**Source:** [https://code.claude.com/docs/en/agent-view](https://code.claude.com/docs/en/agent-view)

### 8. Worktree isolation for "main" vs "angela"

Today both agents run in the same `~/Work/clawd-workspace` (via different cwd subdirs but shared parent). If one of them touches a file the other is reading, weird things happen. Move each into a separate git worktree of the same repo. CLI flag `--worktree` plus SDK `EnterWorktree` / `ExitWorktree`.

**Source:** [https://code.claude.com/docs/en/worktrees](https://code.claude.com/docs/en/worktrees)

### 9. 1-hour prompt cache TTL

System prompt + CLAUDE.md + skills bundle are loaded on every Slack message. Default cache TTL is 5 min, so most messages miss. Set `cache_control.ttl: "1h"` on the static blocks. Costs 2× more to write, 0.1× to read — pays for itself after the third hit.

**Source:** [https://platform.claude.com/docs/en/build-with-claude/prompt-caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)

### 10. `excludeDynamicSections` for cache-friendly system prompt

Auto-memory inserts dynamic per-session content (cwd, git status, memory dir) into the system prompt, busting the cache. `excludeDynamicSections: true` keeps the static parts cacheable while still injecting the dynamic stuff out-of-band.

**Source:** TS SDK 0.2.119 [https://github.com/anthropics/claude-agent-sdk-typescript/blob/main/CHANGELOG.md](https://github.com/anthropics/claude-agent-sdk-typescript/blob/main/CHANGELOG.md)

## Tier 3 — Optional / nice-to-have

### 11. Plugins + marketplaces — package the 27 skills

Drop a `.claude-plugin/marketplace.json` at the root of `~/Work/clawd-workspace`. Get version pinning, the `/plugin` UI, and the "root-level SKILL.md surfaced as a skill" shortcut from Code 2.1.142.

**Source:** [https://code.claude.com/docs/en/discover-plugins](https://code.claude.com/docs/en/discover-plugins)

### 12. Remote Control — claude.ai from your phone

Take over an active local `claude` session from claude.ai/code or the iOS/Android app. Useful when the Slack bridge is down or a thread is too long for Slack's 4000-char limit.

**Source:** [https://code.claude.com/docs/en/remote-control](https://code.claude.com/docs/en/remote-control)

### 13. Hook event streaming — render tool calls in Slack

`includeHookEvents: true` emits PreToolUse/PostToolUse as `HookEventMessage` in the Agent SDK stream. Render these as collapsible Slack blocks ("🔧 Read paperclip://issue/PAP-39 …") so users see what the agent is doing.

**Source:** TS SDK 0.2.79+ [https://github.com/anthropics/claude-agent-sdk-typescript/blob/main/CHANGELOG.md](https://github.com/anthropics/claude-agent-sdk-typescript/blob/main/CHANGELOG.md)

### 14. OTEL trace propagation through Paperclip

SDK 0.2.113+ propagates OTEL spans from Slack message → bridge → SDK → CLI. If you run Paperclip with an OTEL collector, you get a real call graph per Slack thread, including subagent fan-out. `agent_id` / `parent_agent_id` headers on API calls (Code 2.1.139+) make it easy to attribute spend.

**Source:** Code 2.1.139 changelog

### 15. `strict_mcp_config: True` for "angela"

Guarantees Angela can't accidentally inherit dev-domain MCP servers from `~/.claude/settings.json`. She has a narrower scope — let the SDK enforce it.

**Source:** Python 0.1.74 (TS equivalent landing same wave)

## Tier 4 — Watch / wait

### 16. `claude agents` flag suite

Promising replacement for the launchd `claude -p` pattern (`--add-dir`, `--mcp-config`, `--effort`, `--dangerously-skip-permissions` all on one command), but it's brand new (2.1.142, May 2026) and the lifecycle/retry semantics are still evolving. Current `run-task.sh` works fine — revisit after a few more point releases.

### 17. Skills in claude.ai (web/mobile)

If you start using the claude.ai web app for the same personas, the same SKILL.md files work there for Pro/Max subscribers. Org-wide management for Team/Enterprise. Skip until you have a use-case.

## Summary table

| #   | Item                              | Effort  | Impact   | When     |
| --- | --------------------------------- | ------- | -------- | -------- |
| 1   | Tool Search + PTC                 | 2h      | High     | This week |
| 2   | Memory Tool                       | 3h      | High     | This week |
| 3   | `taskBudget` in dispatcher        | 1h      | Medium   | This week |
| 4   | `startup()` pre-warm              | 15min   | Medium   | This week |
| 5   | `sessionStore` adapter            | 4h      | High     | Next week |
| 6   | Sandboxing                        | 1h      | Medium   | Next week |
| 7   | `/goal` for drain jobs            | 2h      | Medium   | Next week |
| 8   | Worktree isolation main/angela    | 2h      | Medium   | Later    |
| 9   | 1-hour cache TTL                  | 30min   | Medium   | This week |
| 10  | `excludeDynamicSections`          | 30min   | Medium   | This week |
| 11  | Package skills as plugin          | 3h      | Low      | Later    |
| 12  | Remote Control                    | 5min    | Low      | Whenever |
| 13  | Hook event streaming → Slack      | 4h      | Low      | Later    |
| 14  | OTEL through Paperclip            | 6h      | Medium   | Later    |
| 15  | `strict_mcp_config` for angela    | 15min   | Medium   | Next week |

## Estimated total: ~30 hours for everything in tiers 1-3

Tier 1 alone (~12 hours) gets you most of the value: smaller context per Slack message, persistent learning, capped runaway agents, faster cold-starts, and conversations that survive restarts.

## Adoption checklist

When you start any of these:

- [ ] Bump SDK version in `~/conductor/slack-bridge/package.json` and `~/Work/paperclip-dispatcher/package.json`
- [ ] Add the relevant `betas: [...]` array if it's a beta feature
- [ ] Test with one agent ("angela") before rolling to "main"
- [ ] Update the relevant tutorial article in this folder
- [ ] Note adoption in `~/Work/clawd-workspace/MEMORY.md`
