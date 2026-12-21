---
name: release-preflight
description: Run a pre-release verification gate and generate a structured changelog before tagging or deploying. Use when preparing a release branch, auditing commits since the last tag, validating rollback readiness, or drafting release notes.
license: MIT
metadata:
  author: zorizavod
  version: "1.0.0"
---

# Release Preflight

Verify that a release candidate is reproducible, reversible, and clearly documented before deploying to production or cutting a version tag.

## 1. Collect Release Range & Diff Inventory

1. Identify the last deployed production SHA or release tag (`git describe --tags --abbrev=0`).
2. List all commits in the release window:
   ```bash
   git log --oneline --no-merges <last_tag>..HEAD
   ```
3. Categorize changed surfaces:
   - Public API / schema / webhook payloads
   - Database migrations
   - Environment variables / secrets / feature flags
   - Background jobs / cron schedules / queues
   - Client/CLI compatibility

## 2. Go / No-Go Preflight Checklist

Block the release (`NO-GO`) if any mandatory check fails:

- **Clean working tree & linear history:** No uncommitted files, no merge-conflict markers, target branch up to date with `main`.
- **Green CI on exact release SHA:** Build, unit/integration tests, linter, and typecheck passed on the exact commit being released (not an earlier commit).
- **Database migrations safe for rolling deploy:**
  - Schema changes are backward-compatible with the currently running production binary (expand-and-contract pattern).
  - No long-running table locks on high-traffic tables without explicit maintenance window.
- **Configuration & secrets synced:** Every new env var or secret referenced in the diff exists in production config before the new binary starts.
- **Rollback plan verified:**
  - Confirm previous image/artifact tag is still available.
  - Note whether rollback requires a down-migration or is code-only.
- **Post-deploy smoke plan ready:** Define 2–4 concrete checks to run immediately after rollout (e.g., `/health/live` SHA match, login/auth flow, critical write endpoint, error-rate check).

## 3. Generate Structured Changelog

Group user-visible and operator-visible changes strictly from verified commits in `<last_tag>..HEAD` (never invent changes):

```markdown
## Release <version-or-date> (`<short-sha>`)

### Highlights / Added
- <User-facing capability with PR/issue reference>

### Fixed
- <Bug fix with symptom and scope>

### Breaking / Operator Notes
- **Migrations:** <None | migration IDs and lock risk>
- **Env / Config:** <None | new/changed env vars>
- **Rollback:** <Code-only rollback via previous artifact | specific caveat>
```

## 4. Preflight Verdict Output

End with a crisp decision block:
- **Status:** `GO` or `NO-GO`
- **Release SHA:** `<commit-sha>` (compared against `<prev-tag-or-sha>`)
- **Blockers (if NO-GO):** Exact failing check and owner
- **Post-deploy verification commands:** Ready-to-run commands for the deployer/QA

## Further Reading

- [Copyable release preflight & changelog recipe (sample change list, RU)](changelog-preflight-recipe.md) — dry-run example with a fictional release diff and handoff to the [`release-changelog-prep`](https://otdano.ru/templates/release-changelog-prep?utm_source=github&utm_medium=recipe&utm_campaign=otda5348_res_preflight) template in Otdano.
- Connect local agents for release checks with [Otdano CLI](https://otdano.ru/docs/cli?utm_source=github&utm_medium=skills_sh).
