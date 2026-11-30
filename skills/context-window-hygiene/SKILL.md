---
name: context-window-hygiene
description: Keep AI coding agents sharp across long multi-step tasks using context engineering practices — progressive disclosure, scratchpad offloading, subagent isolation for noisy exploration, and crisp 7-part handoffs so context compaction never loses critical state.
---

# Context Window Hygiene & Session Handoffs

Agent accuracy drops as irrelevant logs, dead-end explorations, and stale file dumps accumulate in context. Treat the context window as scarce working memory, not an append-only log.

## When to Use

- Starting a complex multi-hour engineering, research, or migration task
- Delegating noisy codebase exploration or log triage to subagents
- Pausing, switching owners, or handing off work before or after compaction

## Operating Practices

### 1. Progressive Disclosure
- Load only the index/map first, then open only the specific sections or reference files required for the active step.
- Keep durable instructions modular (`SKILL.md` concise + heavy tables/templates in `references/`).

### 2. Isolate Noisy Work
- Offload broad codebase searches, multi-file audits, or verbose test triage to a dedicated subagent or script that returns a **structured summary + file:line anchors**, keeping raw output out of the main thread.

### 3. Externalize Working State
- Write structured intermediate artifacts (manifests, harvested JSON, verification tables, checklists) to a scratch file instead of repeating large tables across turns.

### 4. Re-Anchor on Remote Truth
- After long intervals or parallel merges, re-check `git status`, remote branch SHAs, and live CI status rather than relying on earlier turns in memory.

### 5. Hand Off in 7 Parts
Whenever pausing or transferring ownership, write a compact 7-part handoff so the next session never re-derives state from scratch:
1. **State & boundary** — what is committed, pushed, live, or still local.
2. **Why stopped** — finished, blocked, or awaiting decision.
3. **Completed items** — numbered by real IDs (PR #, commit SHA, URL).
4. **Old → New** — concise behavior delta per item.
5. **Line-anchored references** — `path/to/file.ts:123`.
6. **Checked & intentionally unchanged** — with the reason.
7. **Side effects & blast radius** — anything shared or live touched.
