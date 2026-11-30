---
name: reduce-token-usage
description: Cut wasted token usage, API spend, and context bloat in coding agents (Claude Code, Codex, Cursor, OpenClaw). Enforces search-before-read, line-windowed file reads, bounded command logs, batched parallel calls, and narrow test runs.
---

# Reduce Token Usage

Most wasted tokens in coding agents come from four habits: reading entire 1,500-line files blindly, dumping unbounded test or build logs into context, running the full test suite after tiny edits, and pasting code back in prose. Use these rules to spend tokens only on what moves the task forward.

## When to Use

- Working inside large monorepos or long multi-file tasks
- Trying to stay under rate limits, trim API costs, or avoid mid-task context compaction
- Running Claude Code, Codex, Cursor, or subagents on focused engineering work

## 7 Rules

### 1. Search Before You Read
- Never open a whole file just to see whether a symbol lives there.
- Find exact paths and line numbers first with `rg -n` or `git ls-files`, capped with `| head -n 40`.

### 2. Read in Line Windows
- Read 80–200 lines around the matched anchor (`StartLine`/`EndLine` or `sed -n '120,240p'`).
- Expand only if surrounding control flow actually requires it.
- Skip re-reading files you already inspected in this session unless they changed.

### 3. Cap Noisy Command Output
- Pipe verbose commands (`npm test`, `git log`, builds, API dumps) through `| head -n 50` or `| tail -n 60`, or send full output to a temp file and grep for `FAIL|ERROR`.
- Never load lockfiles (`pnpm-lock.yaml`, `package-lock.json`), minified bundles, or huge JSON fixtures into context.

### 4. Batch Independent Lookups
- Group independent reads or searches into one turn instead of five round-trips. Every extra turn resends the entire conversation history.

### 5. Run the Narrowest Check First
- Start with the single affected test file, then changed tests, then lint/typecheck, and run the broader suite only when shared behavior or dependencies changed.
- Stop at the first real failure and fix it before kicking off heavier jobs.

### 6. Patch Only What Changed
- Make targeted edits to the exact block that needs to change instead of rewriting whole files.

### 7. Keep Replies Tight
- Skip pasting back diffs the user can already read.
- Summarize what changed (`path/file.ts:42`), which checks ran and passed, and any remaining risk.
