---
name: gsc-seo-iterate
description: >-
  Pulls Google Search Console analytics via the searchconsole-mcp MCP tools,
  then proposes or applies SEO/AEO updates in this repo. Use when the user asks
  to improve rankings from Search Console data, fix low-CTR pages, target rising
  queries, audit indexing, or iterate SEO from GSC performance.
---

# GSC-driven SEO iterate

<!--
  TEMPLATE: replace every YOUR_* placeholder and the “Map to this codebase” table
  before relying on this skill in a real project.
-->

## Property

- Search Console property: `YOUR_GSC_SITE_URL`  
  (use the exact string from `gsc_list_sites`, e.g. `sc-domain:example.com` or `https://www.example.com/`)
- Public site: `https://YOUR_DOMAIN/`
- MCP server: `searchconsole-mcp` (read-only)
- GCP quota project: `YOUR_GCP_PROJECT_ID` (optional hint for the agent)

If tools are missing, ask the user to restart their MCP client and confirm `searchconsole-mcp` is connected (Cursor: **Settings → MCP**).

## When to use

- “What queries are we ranking for?”
- “Improve CTR / fix underperforming pages from Search Console”
- “Which landing pages need SEO work?”
- Weekly or on-demand SEO pass grounded in real GSC data

Pair with any project SEO/AEO skill if one exists.

## Workflow

### 1. Pull performance data

Use MCP tools (do **not** invent metrics):

1. `gsc_mcp_server_ping` — confirm the local server is up
2. `gsc_list_sites` — confirm `YOUR_GSC_SITE_URL` is listed
3. `gsc_search_analytics` for the last **28 days** (and optionally prior 28 for comparison):
   - Dimensions: `query`, `page` (run separately or as allowed by the tool)
   - Note impressions, clicks, CTR, average position
4. For suspect URLs: `gsc_inspect_url`
5. Optionally: `gsc_list_sitemaps`

Prefer the property URL exactly as returned by `gsc_list_sites`.

### 2. Prioritize opportunities

Rank findings before editing:

| Signal | Action bias |
|--------|-------------|
| High impressions, low CTR, position ~5–20 | Rewrite title/meta/H1; sharpen FAQ answers |
| Rising queries with no dedicated page | Add or strengthen a focused page / FAQ |
| Important URLs not indexed / soft 404 | Fix build/canonical/sitemap; re-inspect |
| Cannibalization (same query → many URLs) | Consolidate intent on one URL; adjust titles |

Ignore vanity one-off queries with tiny impression volume unless the user asks.

### 3. Map to this codebase

<!-- Replace rows with your real paths and rebuild command. -->

| Page type | Edit where | Rebuild |
|-----------|------------|---------|
| Homepage meta / FAQ | `YOUR_HOMEPAGE_FILE` | `YOUR_BUILD_COMMAND` |
| Key landing pages | `YOUR_TEMPLATE_OR_CONTENT_PATH` | `YOUR_BUILD_COMMAND` |
| Structured data | `YOUR_JSON_LD_PATH` | `YOUR_BUILD_COMMAND` |
| Crawlability | `robots.txt`, `sitemap.xml` | build if generated |

Keep visible FAQ HTML and FAQPage JSON-LD in sync when both exist.  
Prefer unique, data-driven meta descriptions over generic copy.

### 4. Apply and verify

1. Summarize GSC evidence (top queries/pages + change rationale) before large edits
2. Make focused changes; run `YOUR_BUILD_COMMAND`
3. Do **not** commit or push unless the user asks
4. After deploy, re-check with `gsc_search_analytics` / `gsc_inspect_url` in a later session (GSC data lags ~2–3 days)

## Example prompts

- “Pull top queries for YOUR_DOMAIN and suggest meta/FAQ updates”
- “Find pages with high impressions and low CTR”
- “Inspect indexing for `/important-path`”
- “Use Search Console to pick the next SEO win and implement it”

## Constraints

- MCP is **read-only** on Google — never expect write/submit/indexing API from this server
- Do not commit secrets or ADC credentials into the repo
- Only commit/push when the user explicitly asks
- Do not fabricate GSC numbers — if tools fail, say so and stop
