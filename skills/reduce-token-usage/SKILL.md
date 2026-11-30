---
name: reduce-token-usage
description: Reduce token usage, API cost, and context-window bloat in AI coding agents (Claude Code, Codex, Cursor, OpenClaw) without sacrificing code quality. Enforces search-before-read, line-windowed file inspection, narrow verification commands, batch parallel tool calls, and compact diff-anchored replies.
---

# Reduce Token Usage (Token-Disciplined Agent Workflow)

Most token burn in coding agents comes from reading entire 1,500-line files blindly, dumping unbounded command logs into context, running full test suites on every tiny edit, and repeating file contents back in prose. Follow these operating habits to cut token consumption dramatically while moving faster.

## When to Use

- Working in large monorepos or long multi-step coding sessions
- Hitting rate limits, high API spend, or mid-task context compaction
- Pairing with Claude Code, Codex, Cursor, or autonomous subagents on focused tasks

## The 7 Token-Saving Rules

### 1. Search Before You Read
- Never open a file just to see if a symbol is inside it.
- Locate exact files and line numbers first with `rg -n` / `git ls-files` / symbol search, capped with `| head -n 40`.

### 2. Read in Line-Numbered Windows, Not Whole Files
- Read 80–200 lines around the matched anchor (`StartLine`/`EndLine` or `sed -n '120,240p'`).
- Only expand further when the surrounding control flow genuinely requires it.
- Never re-read a file you already inspected in the same session unless it was modified.

### 3. Bound Every Command's Output
- Pipe noisy commands (`npm test`, `git log`, `ls -R`, builds, API responses) through `| head -n 50` or `| tail -n 60`, or redirect full logs to a temp file and grep for `FAIL|ERROR`.
- Never dump lockfiles (`pnpm-lock.yaml`, `package-lock.json`), minified bundles, or massive JSON fixtures into context.

### 4. Batch Independent Reads & Checks in Parallel
- Combine independent lookups into one turn instead of 5 sequential round-trips (each extra turn re-sends the full conversation history!).

### 5. Scale Verification to Actual Diff Impact
- Start with the narrowest relevant check: single test file → changed tests → targeted typecheck/lint → broader suite only when shared contracts or dependencies changed.
- Stop at the first relevant failure and fix it before running heavier suites.

### 6. Edit Surgically, Never Rewrite Whole Files
- Use targeted patch/replace edits on the exact block that changed. Avoid regenerating unchanged sections of a large file.

### 7. Report Outcomes, Not Transcripts
- Do not paste back code the user can see in the diff.
- Report: what changed (`path/file.ts:42`), what checks ran and passed, and any remaining risk — in concise bullets.
