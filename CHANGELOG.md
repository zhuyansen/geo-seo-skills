# Changelog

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
