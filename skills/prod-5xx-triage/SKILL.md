---
name: prod-5xx-triage
description: Triage production HTTP 5xx spikes and service outages with a stabilize-first incident workflow. Use when investigating 500/502/503/504 errors, post-deploy regressions, upstream timeouts, or writing an incident handoff for hotfix and postmortem.
license: MIT
metadata:
  author: zorizavod
  version: "1.0.0"
---

# Production 5xx Triage

Follow a **stabilize-first, investigate-second** protocol. Restoring service availability always takes priority over root-cause perfection.

## 1. Classify Blast Radius (First 2 Minutes)

Answer four questions immediately using health endpoints, reverse-proxy/edge logs, and metrics:
1. **Which status code?**
   - `500`: Application exception, unhandled panic, DB query/migration error, missing env/config.
   - `502`: Upstream app process crashed, OOM-killed, refused connection, or bad proxy target.
   - `503`: Service overloaded, circuit breaker open, health check failing, or zero healthy backends.
   - `504`: Upstream timeout (DB lock contention, slow external API, exhausted connection pool).
2. **Global or localized?** All routes vs. single endpoint/tenant/method.
3. **Timeline correlation:** Did the spike start within 30 minutes of a deploy, migration, config change, or traffic surge?
4. **Live SHA check:** Compare `/health/live` (or running container image/tag) against the last known-good release.

## 2. Stabilize-First Decision Tree

- **Started right after a deploy and rollback is safe?**
  -> **Rollback immediately** to the last known-good artifact/image. Verify 5xx rate drops to baseline before debugging the broken commit.
- **Caused by a bad feature flag / config toggle / runaway background worker?**
  -> Disable the flag or pause the worker queue first.
- **Caused by resource exhaustion (DB pool, disk 100%, OOM, stuck locks)?**
  -> Capture top offending queries/processes, relieve pressure (terminate runaway query / scale replicas / free disk), then stabilize.
- **Never** push an untested "quick fix" directly to production while an instant rollback is available.

## 3. Targeted Evidence Collection

Collect minimal, high-signal evidence without leaking secrets, tokens, cookies, or PII:
1. **Edge / proxy logs:** Top failing routes, status distribution, upstream response time, request IDs.
2. **App logs:** First occurrence of the stack trace/error message (not just downstream cascade errors).
3. **Host & dependency vitals:** CPU, memory/OOM events (`dmesg` / container exit code 137), disk free space (`df -h`), DB active connections & lock waits.
4. **Deploy diff:** `git log --oneline <good_sha>..<bad_sha>` to isolate suspect commits.

## 4. Incident Handoff Format

Deliver a concise handoff suitable for an incident channel, hotfix PR, or postmortem:

```markdown
## 5xx Triage Summary

- **Status:** Mitigated (rolled back to `<sha>`) | Ongoing (mitigation in progress)
- **Error Profile:** `<status code>`, `<affected routes>`, started at `<UTC timestamp>`
- **Blast Radius:** <Global | specific endpoints/users>
- **Most Likely Cause:** <1–2 sentences backed by log/metric evidence>
- **Immediate Action Taken:** <Rollback / flag off / query killed / none yet>
- **Next Step:** <Minimal hotfix scope + regression test required before re-deploy>
```

## Further Reading

Estimate on-call automation and agent runtime costs with the [AI Agents Cost Calculator](https://otdano.ru/tools/ai-agents-cost-calculator?utm_source=github&utm_medium=skills_sh) or explore incident-ready workflows in [Otdano Templates](https://otdano.ru/templates?utm_source=github&utm_medium=skills_sh).
