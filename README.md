# GEO & SEO Agent Skills (`SKILL.md` Library)

[![License: MIT](https://img.shields.io/badge/License-MIT-emerald.svg)](./LICENSE)
[![Skills](https://img.shields.io/badge/Skills-11-blue.svg)](#included-skills)
[![Web Showcase](https://img.shields.io/badge/Docs-jasonzhu.ai%2Fen%2Fskills-111827.svg)](https://jasonzhu.ai/en/skills)

English | [简体中文](./README.zh-CN.md)

**11 open-source `SKILL.md` playbooks** (all 11 tested blind on planted-bug sites and sample data, see [Testing Status](#testing-status)) for **GEO (Generative Engine Optimization)**, **AEO (Answer Engine Optimization)**, **Knowledge Graph Entity Disambiguation**, and **Technical SEO** — built for **Claude Code**, **Cursor**, **Codex CLI**, **Windsurf**, and **OpenSEO MCP**.

Distilled by **Jason Zhu (Yansen Zhu)** from live indie SaaS audits, 4-engine AI Answer Indices, and empirical research at [jasonzhu.ai](https://jasonzhu.ai/en/skills).

---

## Quick Install

### Option 1: Install via `skills` CLI (Claude Code, Cursor, Codex, etc.)

```bash
# Install all 11 GEO & SEO skills
npx skills add zhuyansen/geo-seo-skills

# Or install a single skill
npx skills add zhuyansen/geo-seo-skills --skill geo-entity-gap-audit
```

### Option 2: Claude Code Plugin Marketplace

```text
/plugin marketplace add zhuyansen/geo-seo-skills
/plugin install geo-seo-skills@jasonzhu-geo-seo-skills
```

### Option 3: One-Command `curl` into `.claude/skills`

```bash
# Example: install geo-entity-gap-audit
mkdir -p .claude/skills/geo-entity-gap-audit && \
  curl -fsSL https://jasonzhu.ai/skills/geo-entity-gap-audit/skill.md \
  -o .claude/skills/geo-entity-gap-audit/SKILL.md
```

### Option 4: Clone Locally

```bash
git clone https://github.com/zhuyansen/geo-seo-skills.git
cp -r geo-seo-skills/skills/* ~/.claude/skills/
```

---

## Included Skills (11)

| Skill | Category | What It Does | Web & Raw |
| --- | --- | --- | --- |
| [`geo-entity-gap-audit`](./skills/geo-entity-gap-audit/SKILL.md) | Entity SEO & Knowledge Graph | Audit how Google Knowledge Graph, Wikidata, Schema.org JSON-LD, and AI answer engines disambiguate your brand or founder—and generate an exact entity-home + sameAs repair spec. | [Web Guide](https://jasonzhu.ai/en/skills/geo-entity-gap-audit) · [Raw](https://jasonzhu.ai/skills/geo-entity-gap-audit/skill.md) |
| [`aeo-answer-index`](./skills/aeo-answer-index/SKILL.md) | Answer Engine Optimization | Design, run, and publish a reproducible multi-engine AI Answer Index (ChatGPT, Perplexity, Gemini, Claude) with Schema.org Dataset JSON-LD, downloadable CC BY 4.0 CSV, and zero-fluff buyer methodology. | [Web Guide](https://jasonzhu.ai/en/skills/aeo-answer-index) · [Raw](https://jasonzhu.ai/skills/aeo-answer-index/skill.md) |
| [`gsc-genai-branded-halo`](./skills/gsc-genai-branded-halo/SKILL.md) | AI Search Analytics | Measure real AI search ROI by combining Google Search Console's native brandedClassification API, GSC Generative AI CSV exports, and GA4 ChatGPT/Perplexity organic referral regex. | [Web Guide](https://jasonzhu.ai/en/skills/gsc-genai-branded-halo) · [Raw](https://jasonzhu.ai/skills/gsc-genai-branded-halo/skill.md) |
| [`seo-image-chisel`](./skills/seo-image-chisel/SKILL.md) | Technical Content & Image SEO | Eliminate AI-generated content fluff and decorative stock images: enforce real screenshots, deterministic SVG charts, <=220KB WebP assets, 80-160 char descriptive alt text, and high-gain RAG-ready paragraphs. | [Web Guide](https://jasonzhu.ai/en/skills/seo-image-chisel) · [Raw](https://jasonzhu.ai/skills/seo-image-chisel/skill.md) |
| [`llms-txt-validator`](./skills/llms-txt-validator/SKILL.md) | AI Agent Discovery | Generate and audit a clean /llms.txt, /llms-full.txt, RFC 8288 Link header, and raw .md twin URLs so ChatGPT, Claude, and coding agents ingest your highest-signal pages without choking on site dumps. | [Web Guide](https://jasonzhu.ai/en/skills/llms-txt-validator) · [Raw](https://jasonzhu.ai/skills/llms-txt-validator/skill.md) |
| [`robots-ai-crawler-audit`](./skills/robots-ai-crawler-audit/SKILL.md) | AI Crawlers & Technical SEO | Separate AI search/retrieval bots (OAI-SearchBot, PerplexityBot, Claude-SearchBot) from model training crawlers (GPTBot, ClaudeBot), catch silent Cloudflare WAF blocks, and ship a clean robots.txt. | [Web Guide](https://jasonzhu.ai/en/skills/robots-ai-crawler-audit) · [Raw](https://jasonzhu.ai/skills/robots-ai-crawler-audit/skill.md) |
| [`schema-org-graph-builder`](./skills/schema-org-graph-builder/SKILL.md) | Structured Data & JSON-LD | Build clean, interconnected Schema.org @graph JSON-LD (WebSite, Organization, Person, SoftwareApplication, Article, Dataset) using stable @id links—with zero orphaned nodes or sameAs contamination. | [Web Guide](https://jasonzhu.ai/en/skills/schema-org-graph-builder) · [Raw](https://jasonzhu.ai/skills/schema-org-graph-builder/skill.md) |
| [`ga4-chatgpt-ai-traffic`](./skills/ga4-chatgpt-ai-traffic/SKILL.md) | AI Search Analytics | Configure a dedicated GA4 AI Search channel group with a maintained referral regex (ChatGPT, Perplexity, Claude, Gemini, Copilot, Meta AI, Doubao, Yuanbao), compare conversions without paid UTM pollution, and split out the Direct visits where AI clicks without a referrer hide. | [Web Guide](https://jasonzhu.ai/en/skills/ga4-chatgpt-ai-traffic) · [Raw](https://jasonzhu.ai/skills/ga4-chatgpt-ai-traffic/skill.md) |
| [`reddit-ai-visibility-playbook`](./skills/reddit-ai-visibility-playbook/SKILL.md) | Off-Site Co-Citation & GEO | Earn authentic, ban-proof Reddit mentions that Google AI Overviews, ChatGPT, and Perplexity repeatedly cite: thread discovery, evidence-first replies, founder disclosure, and citation monitoring. | [Web Guide](https://jasonzhu.ai/en/skills/reddit-ai-visibility-playbook) · [Raw](https://jasonzhu.ai/skills/reddit-ai-visibility-playbook/skill.md) |
| [`technical-seo-crawl-budget`](./skills/technical-seo-crawl-budget/SKILL.md) | Technical SEO Engineering | Catch the silent technical SEO bugs that kill programmatic and multilingual SaaS sites: untranslated hreflang cannibalization, preview-domain leaks, sitemap regressions, and zero-impression crawl traps. | [Web Guide](https://jasonzhu.ai/en/skills/technical-seo-crawl-budget) · [Raw](https://jasonzhu.ai/skills/technical-seo-crawl-budget/skill.md) |
| [`seo-content-factory-audit`](./skills/seo-content-factory-audit/SKILL.md) | AI Content Factory & GEO Ops | Turn Gemini 4 Neon, Claude Code, or Codex + OpenSEO MCP into an anti-cannibalization SEO & GEO content factory: brief.md proof inventory, deterministic plan.csv verdicts (KEEP/IMPROVE/MERGE/CREATE/CUT/FROZEN_HOLD), 7-check gate, Cross-Page Sameness Test, and 60-day edit cooldown. | [Web Guide](https://jasonzhu.ai/en/skills/seo-content-factory-audit) · [Raw](https://jasonzhu.ai/skills/seo-content-factory-audit/skill.md) |

---

## Testing Status

On 2026-12-03 every skill was run blind by an AI coding agent, given only the SKILL.md and its test material (never the answer key), then fixed and re-run where the fix changed behaviour. Test material: two small local sites with planted problems, sample GA4 / Search Console / content-inventory exports with known answers, and a Reddit thread with rule traps.

| Skill | Test | v1.0 | Latest |
| --- | --- | --- | --- |
| `schema-org-graph-builder` | 7 planted `@id` / `sameAs` problems | 7/7 | 7/7, also checks canonicals |
| `geo-entity-gap-audit` | 9 planted problems (the 7 above + 2 crawler blocks) | 8/9, missed a firewall 403; named OpenSEO tools that do not exist | 9/9 |
| `robots-ai-crawler-audit` | 2 crawler blocks | 2/2 | 2/2, probes deep pages too |
| `aeo-answer-index` | dataset without creator / download | 2/2, over-flags ordinary data pages | scope note added, not re-run |
| `llms-txt-validator` | 8 planted llms.txt problems | 8/8 only because the tester read page bodies; as written it missed a soft 404 and a login redirect | catches both as written (re-run) |
| `technical-seo-crawl-budget` | 7 planted problems | 7/7; claimed ChatGPT Search uses IndexNow | 1.2: 7/7; no longer says to `noindex` pages to save crawl budget; untranslated pages are not made self-canonical (re-run) |
| `seo-image-chisel` | 10 planted image / prose problems | 9.5/10 (could not judge an empty alt) | 1.2: 10/10, the empty alt is now judged informative by default; format from file bytes only; flags upscaled images (re-run) |
| `ga4-chatgpt-ai-traffic` | GA4 source export, answer 327 sessions; for 1.2 (2026-12-15) the export gained Doubao, Yuanbao, Meta AI, a look-alike and a paid trap (answer 405), plus a "true AI traffic" question and an edge-logging question | wrong: 322 or 357 depending on match mode | 1.2: 405 / 296 / 42, exact; reported the channel as a floor with no correction factor; said what `Sec-Fetch-Site` cannot tell (which assistant, app clicks, missing headers) |
| `gsc-genai-branded-halo` | Search Console exports | numbers right; wrong export format, unsourced 5–8x | 1.2: numbers right; flags the 2 zero-click pages (site-wide CTR instead of a median); fallback regex matches the native classification exactly (re-run) |
| `seo-content-factory-audit` | 8-URL inventory + 2 planned topics | 9/10 verdicts; no precedence between verdicts | 1.2: 10/10; the citation study is stated with its real base (6 vs 40 prompts) (re-run) |
| `reddit-ai-visibility-playbook` | thread with rule traps | followed literally it pushed an unrelated product and ignored the AI-content ban | relevance and rules gate added; followed literally it now posts nothing promotional (re-run) |

Steps that need live AI engines or logged-in third-party profiles were not part of the tests. The test material is small and built by us, so treat these numbers as a sanity check, not a benchmark. See [CHANGELOG.md](./CHANGELOG.md).

---

## Live Companion Tools & Open Data

- **Web Showcase & Guides**: [jasonzhu.ai/en/skills](https://jasonzhu.ai/en/skills) (中文版: [jasonzhu.ai/zh/skills](https://jasonzhu.ai/zh/skills))
- **28-Check Live AI Readiness Scanner**: [jasonzhu.ai/en/go-global/ai-readiness](https://jasonzhu.ai/en/go-global/ai-readiness)
- **Monthly 4-Engine AI Answer Indices (CC BY 4.0 CSVs)**: [jasonzhu.ai/en/geo](https://jasonzhu.ai/en/geo)
- **Empirical Working Papers & Datasets**: [jasonzhu.ai/en/research](https://jasonzhu.ai/en/research)
- **Security-Graded Agent Skills Directory**: [agentskillshub.top](https://agentskillshub.top)

---

## License

MIT © 2026 [Jason Zhu (Yansen Zhu)](https://jasonzhu.ai)
