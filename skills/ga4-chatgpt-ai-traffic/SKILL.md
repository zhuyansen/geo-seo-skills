---
name: ga4-chatgpt-ai-traffic
description: Set up accurate organic ChatGPT, Perplexity, Claude, Gemini, and Copilot referral tracking in GA4 via custom Channel Groups, Explorations, and BigQuery SQL—excluding paid traffic and vanity pageviews.
version: 1.0.0
author: Jason Zhu (Yansen Zhu) <https://jasonzhu.ai>
license: MIT
---

# Track Organic Traffic from ChatGPT & AI Search in GA4

By default, GA4 dumps ChatGPT, Perplexity, and Claude clicks into generic **Referral** (or **Direct** when links strip referrers), hiding your highest-intent buyers. Use this skill to isolate and benchmark AI organic traffic cleanly.

## Step 1: Canonical AI Search Source Regex (2026)
Use this case-insensitive regex for `Session source`:
```regex
(?i)(chatgpt\.com|chat\.openai\.com|perplexity\.ai|claude\.ai|gemini\.google\.com|copilot\.microsoft\.com|edgeservices\.bing\.com|you\.com|phind\.com|meta\.ai|deepseek\.com|grok\.com)
```
Note: ChatGPT automatically appends `?utm_source=chatgpt.com` on many outbound citation links—matching `Session source` captures **both** UTM-tagged clicks and referrer-only clicks.

## Step 2: Create a Custom GA4 Channel Group
1. Go to **GA4 Admin -> Data display -> Channel groups -> Create new channel group** (copy Default Channel Group).
2. Add a new channel named **`AI Search`** with two AND conditions:
   - `Source` **matches regex** (use the regex above)
   - `Medium` **does not match regex** `(?i)(cpc|ppc|paid|display|cpm|affiliate)`
3. **CRITICAL:** Drag **`AI Search`** **above** `Referral` and `Organic Search` in the channel order list; otherwise GA4 matches `Referral` first and your new channel stays at zero.

## Step 3: Build a Conversion-First Exploration Report
Create a GA4 **Free-form Exploration** comparing `Session custom channel group` = `AI Search` vs `Organic Search`:
- **Rows:** `Landing page + query string`, `Session source`
- **Metrics:** `Sessions`, `Engaged sessions`, `Engagement rate`, `Key events`, `Session key event rate`
- **Why:** AI search sessions are often 2–10% of Google organic volume but frequently convert 2–4x higher because the user already pre-qualified your product inside the chat.

## Step 4: Optional BigQuery SQL Snippet
```sql
SELECT
  CASE
    WHEN REGEXP_CONTAINS(LOWER(traffic_source.source), r'(chatgpt\.com|chat\.openai\.com|perplexity\.ai|claude\.ai|gemini\.google\.com|copilot\.microsoft\.com|grok\.com)')
      AND NOT REGEXP_CONTAINS(LOWER(IFNULL(traffic_source.medium, '')), r'(cpc|ppc|paid)')
    THEN 'AI Search'
    ELSE 'Other'
  END AS ai_channel,
  traffic_source.source,
  COUNT(DISTINCT CONCAT(user_pseudo_id, '-', (SELECT value.int_value FROM UNNEST(event_params) WHERE key = 'ga_session_id'))) AS sessions
FROM `your_project.analytics_XXXX.events_*`
WHERE _TABLE_SUFFIX BETWEEN FORMAT_DATE('%Y%m%d', DATE_SUB(CURRENT_DATE(), INTERVAL 28 DAY))
  AND FORMAT_DATE('%Y%m%d', CURRENT_DATE())
GROUP BY 1, 2
ORDER BY sessions DESC;
```

## Step 5: Pair With Branded Search Halo
Always remind stakeholders that direct AI clicks undercount true AI impact (many users copy your brand name from ChatGPT into Google). Pair this report with **GSC `brandedClassification`** (`gsc-genai-branded-halo`) for the full attribution picture.
