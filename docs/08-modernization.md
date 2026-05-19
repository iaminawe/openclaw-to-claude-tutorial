---
sidebar_position: 9
title: Modernization Plan
description: "What's shipped since the original migration, what's still on the backlog, and the integration gaps that surfaced from running it for real."
slug: /08-modernization
---

# Modernization Plan

The original post-OpenClaw stack used the SDK as it existed in early April 2026. This file tracks what's been adopted since, what's still pending, and the integration gaps that only became visible after running the stack for a few months.

> Source: re-audited 2026-05-19 against the live bridge (`~/conductor/slack-bridge/src/`) and dispatcher (`~/Work/paperclip-dispatcher/src/`).

## Shipped (already live)

| Item | Where | Notes |
| --- | --- | --- |
| **Tool Search + Programmatic Tool Calling** | `slack-bridge/src/session-manager.ts:30` | `betas: ["advanced-tool-use-2025-11-20"]`. Paperclip is `alwaysLoad: true`; per-domain ConvergeKit MCPs are deferred behind Tool Search and only attached when the channel maps to a tenant. |
| **`taskBudget` in dispatcher** | `paperclip-dispatcher/src/agent-options.ts` | Split-budget (input + output) folded into the SDK's `taskBudget.total`. Defaults from `TASK_BUDGET_INPUT`/`TASK_BUDGET_OUTPUT` env. Budget-exceeded detected via `terminal_reason === "blocking_limit"` or `stop_reason === "max_tokens"`. |
| **Supabase `sessionStore` adapter** | `slack-bridge/src/session-store-supabase.ts` + `migrations/0001_slack_bridge_sessions.sql` | Soft-fails on outage so the bridge stays startable when Supabase is unreachable. |
| **Deterministic thread → session ID** | `slack-bridge/src/session-manager.ts:84` | SHA-256 of `<channelId>:<threadTs>` → UUID-format. Replaces the old in-memory `Map`; threads survive bridge restarts and don't need the old `resume:` field. |
| **`excludeDynamicSections`** | `slack-bridge/src/session-manager.ts:391` | Keeps the cached system-prompt prefix actually static. Dynamic parts (cwd, auto-memory path, git status) are re-injected as the first user message instead of poisoning the cache prefix. |
| **Cache-aware system-prompt assembly** | `slack-bridge/src/session-manager.ts:356` | Static blocks concatenated into the preset's `append: string`; dynamic blocks routed to the user prompt. Platform applies its own TTL to the preset prefix. |
| **Per-channel tenant domain override** | `slack-bridge/src/session-manager.ts:177` | `buildMcpServers()` reads `~/.claude/settings.json` MCP transports, overrides `CONVERGEKIT_DOMAIN_ID` env per-message based on channel → domain mapping. Same transport script, different tenant. |
| **`startup()` pre-warm** | `slack-bridge/src/index.ts:235` | Pre-warms the SDK runtime after `app.start()` so the first Slack message doesn't pay cold-start. Logs elapsed ms; soft-fails on error. |
| **`strictMcpConfig` for Angela** | `slack-bridge/src/config.ts` + `session-manager.ts` | Per-agent MCP allowlist via `AgentConfig.allowedMcpServers`. Angela = `["paperclip"]` only + `strictMcp: true` so she can't inherit anything from `~/.claude/settings.json`. |
| **Per-thread cost cap** | `slack-bridge/src/config.ts` + `session-manager.ts` | `PER_THREAD_TOKEN_CAP` (env-overridable, default 5M) caps cumulative tokens per Slack thread since bridge boot. Captures usage from each `result` message; rejects new queries on capped threads with a friendly "start a new thread" reply. |

## Still on the backlog

### 1. Memory Tool (`context-management-2025-06-27`)

**Why it matters:** `main` and `angela` personas accumulate facts only when *you* edit `MEMORY.md`, or via Honcho if you opt in. There's no client-side memory tool wired into the SDK call, so cross-thread learning isn't automatic.

**Fix:** add the memory tool with `betas: ["context-management-2025-06-27"]` and per-agent dirs:

- `~/Work/clawd-workspace/memory/main/`
- `~/Work/clawd-workspace/angela/memory/`

Storage is client-side. Note: this overlaps with Honcho — pick one as the primary or split responsibilities explicitly (see *Honcho vs auto-memory* in [Identity and Memory](./03-identity-memory)).

**Source:** [https://docs.claude.com/en/docs/agents-and-tools/tool-use/memory-tool](https://docs.claude.com/en/docs/agents-and-tools/tool-use/memory-tool)

**Effort:** ~3h

### 2. Sandboxing for cron agents

**Why it matters:** heartbeat-driven Paperclip cron agents run with full home-dir access. `sandbox: { enabled: true, failIfUnavailable: true }` jails them to `cwd` and routes network through a proxy allowlist.

**Where:** `paperclip-dispatcher/src/agent-options.ts`. Test on `gmail-triage` first (lowest-stakes job).

**Source:** [https://www.anthropic.com/engineering/claude-code-sandboxing](https://www.anthropic.com/engineering/claude-code-sandboxing)

**Effort:** ~1h

### 4. `/goal` for drain-the-queue jobs

**Why it matters:** `gmail-triage` and `board-alerts` are "run once" today. A drain pattern ("keep going until the queue is empty") would let them clear backlogs in one launchd tick instead of waiting 30 min for the next one.

**Effort:** ~2h

### 5. Worktree isolation main ↔ angela

**Status:** prototyped in `paperclip-dispatcher/src/worktree-dispatch.ts` but not yet wired into the bridge for the two interactive agents.

**Why it matters:** today both agents run in subdirs of the same workspace; if one touches a file the other is reading, results are undefined. Worktrees fix that without splitting repos.

**Effort:** ~2h to wire into bridge

### 6. Hook event streaming into Slack (`includeHookEvents: true`)

Renders PreToolUse / PostToolUse as collapsible Slack blocks ("🔧 Read paperclip://issue/PAP-39 …") so the user sees what the agent is doing in real time.

**Effort:** ~4h

### 9. OTEL trace propagation

Slack message → bridge → SDK → MCP → Paperclip → ConvergeKit MCP has no shared trace ID. SDK 0.2.113+ propagates spans; `agent_id` / `parent_agent_id` headers (Code 2.1.139+) let you attribute spend.

**Effort:** ~6h

### 10. Plugins / marketplaces — package the skills

Drop a `.claude-plugin/marketplace.json` at the root of `~/Work/clawd-workspace`. Get version pinning, the `/plugin` UI, and root-level `SKILL.md` surfaced as a skill.

**Effort:** ~3h

## Integration gaps surfaced by running the stack

These weren't on the original modernization plan but became visible after months of real use.

### 11. PR descriptions don't reach Paperclip

PRs sometimes contain literal text like *"⚠️ Board approval required before applying migrations to production"* (e.g. `ConvergeKit#76`) — but nothing files a corresponding Paperclip approval. The request never reaches `#board`, never appears in `board-alerts`, and can't be actioned via `approve PAP-XX`.

**Two possible fixes:**

- A GitHub PR-opened webhook → Paperclip API that auto-files an approval when the body matches a phrase, OR
- A CLAUDE.md rule that tells the agent opening such PRs to file the Paperclip approval explicitly via the `paperclip` MCP

The second is cheaper and gets us 80% of the value. The first is the "right" answer if PRs are sometimes opened by humans.

**Effort:** 1h either way

### 12. Stale BOARD-prefixed issues

BOARD pings are messages, not persistent tasks (per the 2026-04-03 protocol). But spot-checks still find BOARD issues left in `in_progress` or `blocked` for days. The board-alerts heartbeat should call them out, not just new approvals.

**Fix:** add a "BOARD issues older than 24h still in_progress/blocked" check to `prompts/board-alerts-v2.md`.

**Effort:** 30min

### 13. PR check status is invisible to agents

`engineering-lead` heartbeat doesn't poll `gh pr checks` so a stuck PR (failing Vercel build, failing E2E) doesn't show up anywhere except GitHub. Add a `gh pr checks` poll to the engineering-lead prompt, or a small GitHub MCP that surfaces status.

**Effort:** ~1h

### 14. No PR ↔ Paperclip issue link surfaced in the UI

CON-XX is mentioned in PR titles but Paperclip doesn't display the related PR back in the issue view. The relationship is one-way text. Adding a `paperclip__link_pr` MCP tool + a renderer in the Paperclip UI closes the loop.

**Effort:** ~3h

### 15. CHANGELOG.md is 2.3 MB

Semantic-release feeds it unbounded. Either bucket by year, switch to `gh release` notes, or compact. Maintainability, not agents — but it's the kind of thing that bites later.

**Effort:** ~1h

## Suggested order

1. (2min) Fix `MEMORY.md:9` stale `~/.openclaw` path ✓ *done*
2. (30min) Update this file ✓ *done*
3. (30min) Add stale-BOARD audit to `board-alerts-v2.md`
4. (1h) CLAUDE.md rule for PR-description → Paperclip approval (gap #11)
5. (1h) Per-thread cost cap (item #7)
6. (15min) `strict_mcp_config` for Angela (item #6)
7. (15min) `startup()` pre-warm (item #2)
8. (3h) Memory Tool with Honcho coordination (item #1)
9. Bigger pieces: sandboxing, OTEL, worktree wiring, hook streaming

Tier-1 of the *new* list (1–7) is ~3h total and closes the highest-value integration seams.

## Adoption checklist

When you ship any of these:

- [ ] Bump SDK version if needed
- [ ] Add the relevant `betas: [...]` array if it's a beta feature
- [ ] Test with one agent (Angela) before rolling to main
- [ ] Update this file to move the item from "backlog" to "shipped"
- [ ] Note adoption in `~/Work/clawd-workspace/MEMORY.md`
