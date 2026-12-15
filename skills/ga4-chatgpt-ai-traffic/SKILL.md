---
name: ga4-chatgpt-ai-traffic
description: Set up accurate organic ChatGPT, Perplexity, Claude, Gemini, Copilot, Meta AI, Doubao and Yuanbao referral tracking in GA4 via custom Channel Groups, Explorations, and BigQuery SQL, and split out the Direct visits where AI clicks without a referrer hide—excluding paid traffic and vanity pageviews.
version: 1.2.0
author: Jason Zhu (Yansen Zhu) <https://jasonzhu.ai>
license: MIT
---

# Track Organic Traffic from ChatGPT & AI Search in GA4

Since May 2026, GA4's default channel group has an **AI Assistant** channel, but it only recognises a click that arrives with a known AI referrer or a ChatGPT `utm_source` tag. Some AI referrers still land in **Referral** (in our own property, November–December 2026: `l.meta.ai`, `doubao.com`, `yuanbao.tencent.com`), and clicks that carry neither a referrer nor a tag land in **Direct** (Step 5). Use this skill to isolate the AI traffic GA4 can see, benchmark it against organic, and report it as a floor, not the whole.

## Step 1: Canonical AI Search Source Regex (2026)
Use this regex for `Session source`. GA4's **matches regex** must match the whole value, so the pattern is anchored: it accepts subdomains (`chat.deepseek.com`, `l.meta.ai`) and rejects look-alike domains (`notchatgpt.com`). Referrer domains arrive in lowercase, but GA4 keeps the case of `utm_source` / `utm_medium`, so keep your own UTM tags lowercase (or add the capitalised variants).
```regex
^(.*\.)?(chatgpt\.com|chat\.openai\.com|perplexity\.ai|claude\.ai|gemini\.google\.com|copilot\.microsoft\.com|edgeservices\.bing\.com|you\.com|phind\.com|meta\.ai|deepseek\.com|grok\.com|doubao\.com|yuanbao\.tencent\.com)$
```
Test it against your own source list before saving: every AI row should match and nothing else.
Note: ChatGPT automatically appends `?utm_source=chatgpt.com` on many outbound citation links—matching `Session source` captures **both** UTM-tagged clicks and referrer-only clicks. In our own property (November–December 2026), every session GA4 filed in its built-in AI Assistant channel showed the medium `ai-assistant` (e.g. `chatgpt.com / ai-assistant`); older data, and AI sessions GA4 did not recognise, show `referral` or `(not set)` (usually a `utm_source` without a `utm_medium`). The regex matches all of them by source, and the paid exclusion in Step 2 keeps them.
Bare `openai.com` is OpenAI's company site, not a chat surface, so it stays out. Leave `bing.com` in Organic Search: this regex cannot tell a click from an AI answer inside Bing from a web-result click.
Compare your channel with GA4's built-in AI Assistant channel for the same dates: rows in yours but not in GA4's are AI traffic GA4 still files under Referral; rows in GA4's but not in yours mean your regex needs another domain.

## Step 2: Create a Custom GA4 Channel Group
1. Go to **GA4 Admin -> Data display -> Channel groups -> Create new channel group** (copy Default Channel Group).
2. Add a new channel named **`AI Search`** with two AND conditions:
   - `Source` **matches regex** (use the regex above)
   - `Medium` **does not match regex** `.*(cpc|ppc|paid|display|cpm|affiliate|sponsored).*` (the `.*` on both sides is needed because GA4 matches the whole value)
3. **CRITICAL:** Drag **`AI Search`** to the **top** of the channel order list (above `Organic Search` and `Referral`); GA4 assigns each session to the first channel that matches, so otherwise `Referral` claims these sessions and your new channel stays at zero.

## Step 3: Build a Conversion-First Exploration Report
Create a GA4 **Free-form Exploration** comparing your custom channel group's dimension (GA4 names it after the group, e.g. `Session <your group name>`) = `AI Search` vs `Organic Search`:
- **Rows:** `Landing page + query string`, `Session source`
- **Metrics:** `Sessions`, `Engaged sessions`, `Engagement rate`, `Key events`, `Session key event rate`
- **Why:** AI search sessions are usually a small share of Organic Search, and their conversion rate can differ a lot from it. Measure the ratio on your own data instead of assuming one.
- With only an export (no Exploration), key events ÷ sessions is a different metric from `Session key event rate` (the share of sessions with at least one key event); say which one you report.

## Step 4: Optional BigQuery SQL Snippet
Use the session's own source. `traffic_source.*` in the export is the user's **first** acquisition source, not this session's. `session_traffic_source_last_click.cross_channel_campaign` (in exports since mid-2024) mirrors GA4's session source/medium. The regex and the paid exclusion are the same as in Steps 1–2, so the numbers match the UI channel closely (GA4's interface estimates session counts, and the SQL lowercases sources, so keep your own UTM tags lowercase as Step 1 says).
```sql
SELECT
  CASE
    WHEN REGEXP_CONTAINS(LOWER(IFNULL(session_traffic_source_last_click.cross_channel_campaign.source, '')),
           r'^(.*\.)?(chatgpt\.com|chat\.openai\.com|perplexity\.ai|claude\.ai|gemini\.google\.com|copilot\.microsoft\.com|edgeservices\.bing\.com|you\.com|phind\.com|meta\.ai|deepseek\.com|grok\.com|doubao\.com|yuanbao\.tencent\.com)$')
      AND NOT REGEXP_CONTAINS(LOWER(IFNULL(session_traffic_source_last_click.cross_channel_campaign.medium, '')),
           r'(cpc|ppc|paid|display|cpm|affiliate|sponsored)')
    THEN 'AI Search'
    ELSE 'Other'
  END AS ai_channel,
  session_traffic_source_last_click.cross_channel_campaign.source AS session_source,
  COUNT(DISTINCT CONCAT(user_pseudo_id, '-',
    CAST((SELECT value.int_value FROM UNNEST(event_params) WHERE key = 'ga_session_id') AS STRING))) AS sessions
FROM `your_project.analytics_XXXX.events_*`
-- the last 28 complete days (today's table is still filling)
WHERE _TABLE_SUFFIX BETWEEN FORMAT_DATE('%Y%m%d', DATE_SUB(CURRENT_DATE(), INTERVAL 28 DAY))
  AND FORMAT_DATE('%Y%m%d', DATE_SUB(CURRENT_DATE(), INTERVAL 1 DAY))
GROUP BY 1, 2
ORDER BY sessions DESC;
```

## Step 5: Size the AI Clicks Hiding in Direct
The channel above only sees a click that carries a referrer or a tag. In a controlled test (Andre Alpar, Search Engine Journal, 2026-12-14: 6 assistants × 4 access paths, clicks on plain links the assistant was asked to return, October–November 2026), GA4 filed 18 of the 24 combinations as **Direct**:
- **Arrived with a tag or a referrer (GA4 saw them, 6 combinations):** ChatGPT consumer accounts added `utm_source=chatgpt.com` on all four paths; Gemini's web app sent a `gemini.google.com` referrer in both Chrome and Firefox.
- **Arrived with neither (Direct):** ChatGPT in a business workspace, Codex, Claude and Copilot on every path; Gemini's desktop and iPhone apps.
- **The author's limits:** one tester, German prompts, no Perplexity, AI Mode or Android, and links the assistant was asked for rather than its own citation links. 18 of 24 counts combinations, not a share of traffic. Assistants change how they hand out links without notice, so re-test on your own site.

So report the AI Search channel as a **floor**, and never multiply it by a correction factor: the gap depends on which assistants, account types and devices your audience uses.

To see part of the gap, record the **`Sec-Fetch-Site`** request header of each HTML page request. Current browsers send it with page requests over HTTPS (see the cautions for who doesn't); page JavaScript cannot read it, so only your server or edge (CDN worker, middleware) sees it:
1. Read `Sec-Fetch-Site` on top-level page loads (`Sec-Fetch-Mode: navigate`): `cross-site` means the visit started on another website; `none` means a typed address, a bookmark or, in the test above, most links opened from desktop and phone apps; later pages in the same visit carry `same-origin`.
2. Hand the value to the page for that request only: an inline variable in HTML rendered for that request, or a short-lived first-party cookie your edge sets on every page response. Never bake it into cached HTML, or every visitor gets the first visitor's value. Send it to GA4 with the page view as an event parameter, e.g. `nav_site` (send `missing` when the header is absent, so it differs from `(not set)` when your code did not run), and register it as an event-scoped custom dimension.
3. Split **Direct** sessions by the value on each session's first page view. `cross-site` Direct sessions landing on pages that AI assistants link to (the landing pages of your AI Search channel in Step 3) are the best clue to unattributed AI clicks. In the test, the parameter reached GA4 in 17 of the 18 second-round clicks, each with the value the server had logged.

Cautions:
- It is not AI-specific: any site that withholds its referrer looks the same, and the header never says *which* assistant.
- Treat a missing value as unknown (older browsers, plain HTTP, simple bots), not as a typed address.
- Clicks opened from desktop and phone apps mostly arrive as `none`, so that part of the gap stays hidden.
- It needs code that runs on every HTML request; fully cached or static pages need an edge worker or middleware, which can be awkward to add. Custom dimensions count only from the day you add them.

## Step 6: Pair With Branded Search Halo
Always remind stakeholders that AI referral sessions undercount true AI impact: besides the Direct gap in Step 5, many users copy your brand name from ChatGPT into Google. Pair this report with **GSC `brandedClassification`** (`gsc-genai-branded-halo`) for a fuller picture.
