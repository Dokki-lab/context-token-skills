---
name: diff-first-code-review
description: Run diff-first code reviews focused on real bugs, authorization gaps, race conditions, silent truncation, and blast radius. Reports line-anchored findings and skips formatting nits that linters already catch.
---

# Diff-First Code Review

Focus code reviews on bugs that break production, leak tenant data, or corrupt state. Leave formatting and taste to the linter.

## When to Use

- Reviewing a pull request or self-reviewing your own branch before marking it ready
- Auditing changes that touch auth, permissions, billing, migrations, or concurrency
- Doing a fast risk check before committing

## Review Order

### 1. Scope & Blast Radius
- Check `git diff --stat` against the stated goal first.
- Flag unrelated files, accidental lockfile or migration edits, and widened public APIs.

### 2. Trust Boundaries & Authorization
- For every new route, RPC, or server action: who can call it, what tenant or workspace scope is checked, and is that check enforced on the server?
- Look for privilege escalation, missing RLS or scope filters, secrets in logs, and unsafe raw SQL or HTML interpolation.

### 3. Data Integrity & Edge Cases
- **Silent truncation**: queries with `.limit(1000)` or missing pagination on growing tables.
- **Retries & idempotency**: duplicate webhooks, double inserts, or partial multi-step writes.
- **Boundary inputs**: empty lists, `null`/`undefined`, zero or negative counts, timezone and locale edges, stale caches.

### 4. Concurrency & Cleanup
- Race conditions, missing transactions or locks, unawaited promises, leaked timers or listeners, and missing abort handling.

### 5. Real Test Coverage
- Does the test actually fail if you revert the fix?
- Flag mock-heavy tests that assert call counts while skipping the real logic.

## Output Format

Group by severity and do not invent nitpicks when a diff is clean:
- **Blocker**: `path/to/file.ts:123` — what breaks, how to trigger it, smallest fix.
- **Important**: `path/to/file.ts:88` — edge case, scaling, or maintenance risk.
- **Checked & Clean**: list the risky areas you actually audited (authz, migration idempotency, pagination) so the author knows they were checked.
