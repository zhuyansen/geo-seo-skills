---
name: technical-seo-crawl-budget
description: Run an engineering-grade technical SEO and crawl-budget audit on Next.js, Astro, or programmatic SaaS sites. Catches canonical/hreflang mismatches, preview-domain indexing leaks, sitemap regressions, and zero-impression page bloat.
version: 1.0.0
author: Jason Zhu (Yansen Zhu) <https://jasonzhu.ai>
license: MIT
---

# Technical SEO & Crawl Budget Pre-Launch Audit

Use this skill before major releases or when Google Search Console shows rising *"Duplicate, Google chose different canonical"*, *"Crawled - currently not indexed"*, or flat impressions despite publishing new pages.

## 6 Engineering Gates

### Gate 1: Host & Preview Domain Consolidation
- Enforce a single `308 Permanent Redirect` from `www.<domain>` -> `<domain>` (or vice versa).
- Redirect default platform hosts (`*.vercel.app`, `*.pages.dev`) to the apex domain **and** emit `X-Robots-Tag: noindex, nofollow` on git preview deployments so Google and ChatGPT never cite preview URLs instead of production.

### Gate 2: Multilingual `canonical` & `hreflang` Hygiene
- Never submit untranslated fallback pages (e.g., Chinese text copied verbatim onto `/en/...`) in `sitemap.xml`—Google flags them as duplicate and strips canonical authority across the whole locale.
- Every localized page must self-canonicalize (`/en/foo` -> `canonical: /en/foo`) and declare reciprocal `zh`, `en`, and `x-default` alternates.

### Gate 3: Sitemap Count Regression Guard
Silent sitemap bugs can freeze indexation for months without breaking builds. Add a CI/post-deploy assertion script:
- Fetch live `/sitemap.xml`, count `<loc>` entries, and fail if `actual < expected_content_floor`.
- Confirm every `<loc>` returns `HTTP 200` (zero redirects, zero `404`, zero `noindex` URLs inside the sitemap).

### Gate 4: Prune Zero-Impression Programmatic Bloat
For directories or programmatic landing pages (>100 URLs):
- Audit 90-day GSC performance. Pages with `0 impressions` targeting generic head terms owned by official docs/apps waste crawl budget.
- Retire underperformers cleanly with `<meta name="robots" content="noindex, follow" />` (keep internal links passing equity, withdraw index request, remove from sitemap).

### Gate 5: Zero-JS SSR & Proper 404 Semantics
- Verify unknown routes return real HTTP `404` with full HTML (watch out for Next.js dynamic `[lang]` soft-404 edge cases; enable `experimental.globalNotFound` or explicit `notFound()`).
- Confirm core headings, tables, and structured data appear in `curl` raw HTML without JavaScript execution.

### Gate 6: Fast Indexation Loop
After every production deploy:
1. Verify live `HTTP 200` + canonical + JSON-LD on newly shipped routes.
2. Push changed sitemap URLs immediately via **IndexNow** (Bing / ChatGPT Search / Yandex).
3. Request Indexing in GSC for flagship new pillar/landing pages.
