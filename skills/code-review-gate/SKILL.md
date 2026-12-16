---
name: code-review-gate
description: Perform a strict, evidence-based pull request code review and acceptance gate. Use when reviewing a PR diff, auditing changes before merge, verifying security and database migrations, or issuing a structured APPROVE / REQUEST_CHANGES verdict.
license: MIT
metadata:
  author: zorizavod
  version: "1.0.0"
---

# Code Review Gate

Run a deterministic, signal-first review on a pull request or git diff before merge. Focus on correctness, data integrity, security, and maintainability — never nitpick style that a formatter or linter already owns.

## 1. Establish Scope & Diff Baseline

Before reading individual hunks:
1. Check PR metadata, target branch, and linked issue/task requirements.
2. Inspect the changed file list and diff size (`git diff --stat <base>...HEAD`).
3. Verify the PR solves one coherent problem. Flag unrelated refactors, debug artifacts, commented-out blocks, or unintended lockfile/generated-file churn.

## 2. Severity Rubric (Mandatory Classification)

Every finding must carry one severity tag:
- **P0 (Blocker — Merge Forbidden):** Data loss, security vulnerability (auth bypass, injection, secret leak, SSRF/IDOR), broken migration, crash on happy path, or broken build/CI.
- **P1 (High — Fix Before Merge):** Logic bug on common edge cases, race condition, missing permission check, API contract break without versioning, or missing test for a critical behavior change.
- **P2 (Medium — Fix or Track Explicitly):** Performance regression (N+1 query, unbounded memory/loop), unclear error handling, partial observability, or brittle coupling.
- **P3 (Low — Optional / Non-Blocking):** Minor naming clarity or local simplification that does not block merge.

## 3. Core Audit Checklist

### Correctness & Edge Cases
- Trace null/empty inputs, boundary values (0, negative, max length), timezone/UTC handling, and retry/idempotency behavior.
- Check error paths: are errors swallowed silently, mapped to the wrong HTTP status, or leaking internal stack traces?
- Confirm concurrent calls cannot corrupt state (missing transactions, non-atomic read-modify-write, missing unique constraints).

### Security & Access Control
- Verify authentication and authorization on every new or modified endpoint/handler (tenant isolation, role checks, object ownership).
- Check SQL/shell/template inputs for parameterization; reject string interpolation in queries or shell commands.
- Scan diff for hardcoded secrets, tokens, private keys, PII in logs, or overly permissive CORS/CSP rules.

### Database & Migrations
- Confirm migrations are additive or safe for zero-downtime rollout (avoid locking large tables with `ADD COLUMN ... NOT NULL` without default or unsafe `DROP COLUMN` while old code still reads it).
- Verify indexes match new `WHERE` / `ORDER BY` / foreign-key access patterns.
- Check rollback or forward-fix path if the deploy aborts mid-rollout.

### Tests & Verification
- Verify every bug fix includes a regression test that fails without the fix.
- Reject flaky patterns: arbitrary `sleep`, wall-clock assumptions, shared mutable global state, or order-dependent tests.
- Confirm CI / local checks (`lint`, `typecheck`, `test`, `build`) actually ran against the latest commit SHA.

## 4. Output Format

Produce a concise review report using this exact structure:

```markdown
## Verdict: APPROVE | REQUEST_CHANGES

**Scope:** <1-sentence summary of what the diff changes>
**Checked:** <tests/build/migration checks verified>

### Findings
- **[P0|P1|P2|P3] `path/to/file.ext:L42`** — <What is wrong and why it fails>.
  *Fix:* <Concrete minimal fix>.

### Residual Risks / Follow-ups
- <Any non-blocking risk or deferred item, or "None">
```

If there are zero P0 and zero P1 findings, issue `APPROVE` (even if P2/P3 suggestions exist). Never approve with unresolved P0/P1 items.

## Further Reading

For repository-level agent review rules, generate a tailored `AGENTS.md` with the [Otdano AGENTS.md Generator](https://otdano.ru/tools/agents-md-generator?utm_source=github&utm_medium=skills_sh) or connect automated review agents via [Otdano CLI](https://otdano.ru/docs/cli?utm_source=github&utm_medium=skills_sh).
