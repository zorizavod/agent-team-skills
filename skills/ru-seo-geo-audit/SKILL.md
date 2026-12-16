---
name: ru-seo-geo-audit
description: Audit technical SEO (Yandex and Google) and GEO (Generative Engine Optimization, llms.txt, AI crawler access) for Russian-language websites. Use when reviewing landing pages, documentation, or blogs for indexability, search intent fit, structured data, and LLM citation readiness.
license: MIT
metadata:
  author: zorizavod
  version: "1.0.0"
---

# RU SEO & GEO Audit

Run a practical, evidence-backed technical SEO and GEO (Generative Engine Optimization) audit tailored for Russian-language websites targeting **Yandex**, **Google**, and AI search engines (YandexGPT/Alice, Perplexity, ChatGPT Search, Gemini).

## 1. Crawlability & Technical Indexability (Yandex + Google)

Check live HTTP responses and HTML source (do not guess from client-side DOM alone):
1. **HTTP status & redirects:** Target URLs return `200 OK` directly (no redirect chains, no soft-404s, consistent trailing-slash and `https://` host normalization).
2. **`robots.txt`:**
   - Does not accidentally block CSS/JS/images or key sections (`/docs`, `/blog`, `/usecases`).
   - Declares `Sitemap: https://<domain>/sitemap.xml`.
   - Explicitly evaluates AI crawler directives (`OAI-SearchBot`, `GPTBot`, `PerplexityBot`, `ClaudeBot`, `YandexBot`, `Googlebot`) according to the site's GEO policy.
3. **`sitemap.xml`:**
   - Valid XML, HTTP `200`, contains only canonical `200` indexable URLs (no `404`, `301`, `noindex`, or UTM-parameterized duplicates).
   - `lastmod` reflects real content updates (not fake daily timestamps).
4. **Canonical & Meta Robots:**
   - Self-referencing `<link rel="canonical" href="...">` matches the exact final URL.
   - No accidental `noindex` / `X-Robots-Tag: noindex` on production pages.
5. **SSR / Pre-rendered HTML:** Core H1, main copy, pricing/tables, and internal links exist in initial server HTML (critical for Yandex and AI fetchers that skip heavy JS execution).

## 2. On-Page Semantics & Russian Search Intent

- **Title & Meta Description:**
  - Unique per URL, natural Russian phrasing, primary intent near the start.
  - Title ~50–65 chars, Description ~130–160 chars, no keyword stuffing.
- **Heading hierarchy:** Single `<h1>` matching page intent; logical `<h2>`/`<h3>` structure that answers real user queries directly.
- **Commercial & Regional Signals (Yandex RF):**
  - Clear RUB (`₽`) pricing or transparent terms where commercial intent applies.
  - Working contact/legal pages, fast mobile rendering (`390x844`), no intrusive popups blocking first-screen content.
- **Internal Linking & Orphan Check:**
  - Every new page receives at least 2–3 contextual internal links from related hubs/clusters (reduces Google `crawled - currently not indexed`).
  - No broken internal links (`4xx`/`5xx`).

## 3. GEO & `llms.txt` Readiness

Check how easily LLMs can parse, verify, and cite the site:
1. **`/llms.txt` (and optional `/llms-full.txt`):**
   - Accessible at `https://<domain>/llms.txt` with `200 OK` and `text/plain` or `text/markdown`.
   - Starts with `# <Brand/Product>` and a concise 1–2 sentence factual summary (`> ...`).
   - Lists canonical links to docs, pricing, key tools, and high-signal guides with one-line factual descriptions (no marketing fluff).
2. **Extractable Facts & Structured Data:**
   - JSON-LD (`Organization`, `SoftwareApplication`, `FAQPage`, `Article`, `BreadcrumbList`) matches visible page text.
   - Key definitions, comparison tables, limits, and dates are stated plainly in clean Markdown/HTML tables rather than trapped inside images.
3. **Freshness & Attribution:** Visible publication/update dates and verifiable numbers/sources increase citation probability in AI answers.

## 4. Audit Report Format

Group findings by impact so engineers and editors can act immediately:

```markdown
## RU SEO & GEO Audit — <domain or URL set>

### Critical (Blocks Indexing or Citations)
- **[Issue]** `<URL>` — <Observed fact: HTTP status / tag / robots line> -> <Exact fix>.

### High Impact (CTR, Ranking, Crawled-Not-Indexed)
- ...

### GEO / llms.txt Checklist
- `/llms.txt`: <Present (200) | Missing (404)>
- AI crawlers in `robots.txt`: <Allowed | Blocked | Unspecified>
- JSON-LD validity: <Pass | Issues>

### Priority Action Plan (Top 5)
1. <Highest-leverage fix first>
```

## Further Reading

Compare Russian-accessible LLM models and CLI agents in the [LLM & CLI Agents Matrix (RU)](https://otdano.ru/tools/llm-rf-matrix?utm_source=github&utm_medium=skills_sh) or automate recurring SEO checks with [Otdano CLI](https://otdano.ru/docs/cli?utm_source=github&utm_medium=skills_sh).
