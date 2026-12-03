# Changelog

## 1.2.0 — 2026-12-03

The four skills that 1.1.0 fixed without a re-run were run blind again, fixed, and run once more (scores in the README's Testing Status).

- **technical-seo-crawl-budget**: retire thin pages with `404`/`410` or `301`, not `noindex` (Google's crawl-budget guide says `noindex` does not save crawling) and note that crawl budget matters mainly for very large sites; an untranslated fallback keeps its canonical on the original and leaves the sitemap and `hreflang`; failing sitemap URLs are removed or fixed, with redirects and internal links updated; JSON-LD is not an indexing requirement; real `404` status fix beyond Next.js; ChatGPT Search crawls with `OAI-SearchBot`.
- **seo-image-chisel**: real format from file bytes only (a mismatched `Content-Type` is its own bug); lossless PNG allowed for small charts; a short answer that carries its number passes; check images are not upscaled; open the image instead of judging by filename; when an image's role is unclear, treat it as informative or ask; hero chosen after gate 1; house limits labelled.
- **gsc-genai-branded-halo**: zero-click pages are flagged against half the site-wide CTR, not a median; growth reported with and without branded queries that are new this period; a single-period export is not a trend.
- **seo-content-factory-audit**: the citation study states its real base (56% of ChatGPT answers on 6 prompts vs none on 40, data not published); striking distance is 4.5–20 everywhere; survivor and blocked-topic rows in `plan.csv`; `internal_links` means inbound; `@graph` is our convention, not a validity rule; sameness thresholds and the 60-day cooldown labelled as house defaults.

## 1.1.0 — 2026-12-03

Four skills were run blind against a local test site with 12 planted problems; these fixes come from what the runs exposed (details in the README's Testing Status).

- **geo-entity-gap-audit**: replaced OpenSEO tool names that do not exist (`entity_gap_audit`, `kg_entity_lookup`, `ai_readiness_scan`, `gsc_branded_classification`) with real ones and a note that names vary by version; crawl the whole sitemap; flag undefined `@id` references, one `@id` with two `@type`s, duplicate `@id`s for one entity, and canonicals that do not point to the page; `sameAs` fails own-domain and dead URLs; the crawler check now also looks for firewall 403s.
- **robots-ai-crawler-audit**: `Content-Signal` is a robots.txt line, not an HTTP header; `Google-Extended` is a control token, not a crawler; the probe loop covers deep pages, user-triggered agents and the `cf-mitigated` header; added the spoofed-user-agent caveat; canonical must point to the page itself.
- **schema-org-graph-builder**: audit mode over the sitemap; checks for one `@id` with two `@type`s and for self-referencing canonicals; GitHub user pages vs repositories; DOIs go on the work's own node; HowTo and FAQ rich-result status as of 2023.
- **aeo-answer-index**: states which Dataset checks apply to any data page; accepts a single `DataDownload`; fixed the contradictory CTA placement.
- README no longer calls all 11 skills "production-tested".
- **Also in 1.1.0 (second test round, same day), the other seven skills:**
  - **ga4-chatgpt-ai-traffic**: anchored, subdomain-aware source regex (GA4's "matches regex" is a full match); UTM case note; AI Search channel goes to the top; BigQuery query uses the session's source (`session_traffic_source_last_click.cross_channel_campaign`), the same regex and paid exclusion, 28 complete days and a valid `CONCAT`; unsourced conversion multiple removed.
  - **llms-txt-validator**: link checks catch soft 404s and redirects to login; llmstxt.org rules separated from house rules; `Link` header optional; no invented entity facts.
  - **technical-seo-crawl-budget**: IndexNow is not used by Google or ChatGPT Search; long-noindexed links count as nofollow; sitemap checks cover soft 404s, `X-Robots-Tag` and canonicals; untranslated-page detection; 301 and 308 equivalent.
  - **seo-image-chisel**: real format from file bytes; informative vs decorative images; dimension-ratio check; unsourced passage sizes removed.
  - **gsc-genai-branded-halo**: `brandedClassification` API limits; the real Generative AI report export format; unsourced 5–8x removed; correlation, not causation.
  - **seo-content-factory-audit**: verdict precedence, intent-based cannibalization, `plan.csv` columns, OpenSEO tools marked as our build, IndexNow and model-price claims corrected.
  - **reddit-ai-visibility-playbook**: relevance and rules gate before any reply.

## 1.0.0 — 2026-12-03

First public release of 11 skills.
