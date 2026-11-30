---
name: diff-first-code-review
description: Run high-signal, diff-first code reviews focused on real bugs, security/authorization gaps, race conditions, silent truncation, and blast radius — citing exact file:line anchors and skipping formatting or style nitpicks. Use when reviewing pull requests, self-reviewing before merge, or auditing risky changes.
---

# Diff-First Code Review

Review changes like a sharp staff engineer: find bugs that break production, leak data, or corrupt state, and ignore formatting bikeshedding that linters already own.

## When to Use

- Reviewing a pull request or local diff before marking PR Ready
- Auditing high-risk changes touching auth, permissions, billing, migrations, or concurrency
- Doing a fast pre-commit sanity check on your own branch

## Review Order (Highest Risk First)

### 1. Scope & Blast Radius
- Inspect `git diff --stat` and read the PR intent first.
- Flag unrelated files, unintended lockfile/migration edits, or widened public APIs.

### 2. Trust Boundaries & Authorization
- Every new route, RPC, or server action: who can call it, what tenant/workspace scope is checked, and is authorization enforced server-side (not merely hidden in UI)?
- Check for privilege escalation, missing RLS/scope filters, secret leakage in logs, or unsafe raw SQL/HTML interpolation.

### 3. Data Integrity & Edge Cases
- **Silent truncation**: Queries with `.limit(1000)` or missing pagination over growing tables.
- **Partial failures & idempotency**: Retried webhooks, duplicate inserts, or non-atomic multi-step writes.
- **Boundary values**: Empty lists, `null`/`undefined`, zero/negative numbers, timezone/locale edge cases, stale caches.

### 4. Concurrency & Lifecycle
- Race conditions, missing locks/transactions, fire-and-forget promises, leaked timers/listeners, or abort handling.

### 5. Tests & Verification Evidence
- Does the diff include a test that **actually fails** if the bug is reintroduced?
- Flag mock-heavy tests that only assert mock call counts while bypassing real logic.

## Output Format

Group findings strictly by severity — never pad with fake nits if the diff is clean:
- **Blocker (Must Fix)**: `path/to/file.ts:123` — What breaks, exact trigger scenario, minimal fix.
- **Important (Should Fix)**: `path/to/file.ts:88` — Edge case, performance, or maintainability risk.
- **Checked & Clean**: Briefly name the risky areas you verified (e.g., authz, migration idempotency) so the author knows they were audited.
