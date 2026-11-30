---
name: context-window-hygiene
description: Keep coding agents accurate across long multi-step sessions using progressive disclosure, scratchpad files, subagent isolation for noisy searches, and 7-part handoffs that survive context compaction.
---

# Context Window Hygiene & Handoffs

Agent accuracy drops when dead-end searches, huge log dumps, and stale file contents pile up in the prompt. Keep active context focused on what the current step actually needs.

## When to Use

- Running multi-hour engineering, research, or migration tasks
- Offloading broad codebase exploration or noisy log triage to a subagent
- Pausing, switching owners, or handing off work before compaction

## Habits

### 1. Load Progressively
- Read the directory map or index first, then open only the specific sections or reference files needed for the active step.
- Keep durable instructions modular: short `SKILL.md`, heavy tables or templates in `references/`.

### 2. Isolate Noisy Exploration
- Hand broad grep sweeps, multi-file audits, or verbose test triage to a subagent or script that returns a short summary with `file:line` anchors instead of raw output.

### 3. Externalize Working State
- Save intermediate artifacts (manifests, harvested JSON, verification tables) to a scratch file rather than repeating large tables across turns.

### 4. Re-Check Remote Truth
- After long gaps or concurrent merges, verify `git status`, remote branch SHAs, and live CI status directly instead of trusting earlier turns.

### 5. Hand Off in 7 Parts
When pausing or passing work to another session, leave a short 7-part handoff:
1. **State & boundary**: what is committed, pushed, live, or still local.
2. **Why stopped**: finished, blocked, or waiting on a choice.
3. **Completed items**: listed by real IDs (PR #, commit SHA, URL).
4. **Old → New**: behavior delta per item.
5. **Line-anchored references**: `path/to/file.ts:123`.
6. **Checked & left unchanged**: and why.
7. **Side effects & blast radius**: anything shared or live that was touched.
