---
name: technical-seo-crawl-budget
description: Run an engineering-grade technical SEO and crawl-budget audit on Next.js, Astro, or programmatic SaaS sites. Catches canonical/hreflang mismatches, preview-domain indexing leaks, sitemap regressions, and zero-impression page bloat.
version: 1.1.0
author: Jason Zhu (Yansen Zhu) <https://jasonzhu.ai>
license: MIT
---

# Technical SEO & Crawl Budget Pre-Launch Audit

Use this skill before major releases or when Google Search Console shows rising *"Duplicate, Google chose different canonical"*, *"Crawled - currently not indexed"*, or flat impressions despite publishing new pages.

## 6 Engineering Gates

### Gate 1: Host & Preview Domain Consolidation
- Enforce a single permanent redirect (301 or 308; Google treats them the same) from `www.<domain>` -> `<domain>` (or vice versa).
- Redirect the production platform host (`<project>.vercel.app`, `*.pages.dev`) to the apex domain, and keep git preview deployments `noindex` (Vercel sends `X-Robots-Tag: noindex` on previews by default; check your host does too).
- Check that no production page's canonical, sitemap entry or internal link points at a preview or platform host.

### Gate 2: Multilingual `canonical` & `hreflang` Hygiene
- Never submit untranslated fallback pages (e.g., Chinese text copied verbatim onto `/en/...`) in `sitemap.xml`. Google may treat them as duplicates and choose another URL as canonical. Spot them by comparing each page's `<html lang>` and main-text language with the locale in its path.
- Every localized page must self-canonicalize (`/en/foo` -> `canonical: /en/foo`) and declare reciprocal alternates (`zh`, `en`, `x-default`) **for translations that exist**. A page with no translation needs only its self-canonical.

### Gate 3: Sitemap Count Regression Guard
Silent sitemap bugs can freeze indexation for months without breaking builds. Add a CI/post-deploy assertion script:
- Fetch live `/sitemap.xml`, count `<loc>` entries, and fail if `actual < expected_content_floor` (for example, the last release's count minus 5%).
- Confirm every `<loc>` is a real, indexable page: `HTTP 200` with no redirect, not a soft 404 (200 with "not found" content), no `noindex` in the meta tag or the `X-Robots-Tag` header, and a canonical pointing to itself.

### Gate 4: Prune Zero-Impression Programmatic Bloat
For directories or programmatic landing pages (>100 URLs):
- Audit 90-day GSC performance. Pages with `0 impressions` targeting generic head terms owned by official docs/apps waste crawl budget.
- Retire underperformers with `<meta name="robots" content="noindex" />` and remove them from the sitemap. Google eventually treats links on long-noindexed pages as nofollow, so also update the internal links that point to them.

### Gate 5: Zero-JS SSR & Proper 404 Semantics
- Request one made-up URL per locale folder and verify each returns a real HTTP `404` (not 200 with a "not found" page) (watch out for Next.js dynamic `[lang]` soft-404 edge cases; enable `experimental.globalNotFound` or explicit `notFound()`).
- Confirm core headings, tables, and structured data appear in `curl` raw HTML without JavaScript execution.

### Gate 6: Fast Indexation Loop
After every production deploy:
1. Verify live `HTTP 200` + canonical + JSON-LD on newly shipped routes.
2. Push changed sitemap URLs via **IndexNow** (Bing, Yandex and other participating engines; Google doesn't use IndexNow, and ChatGPT Search benefits only indirectly through Bing's index).
3. Request Indexing in GSC for flagship new pillar/landing pages.
