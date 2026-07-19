# gsc-seo-agent

Connect **Cursor** to **Google Search Console**, then let an agent pull real search analytics and propose (or apply) SEO/AEO edits in your site repo.

This is a **workflow kit**, not a hosted product:

1. A local read-only [Search Console MCP](https://www.npmjs.com/package/@vmandic/searchconsole-mcp) server
2. A Cursor **skill template** that maps GSC signals → concrete code/content changes
3. Setup docs for Google OAuth (Application Default Credentials)

Battle-tested against a live static directory site ([drinkcraftbeer.ca](https://drinkcraftbeer.ca/)); the skill here is **generic** so you can drop it into any project.

```mermaid
flowchart LR
  Cursor[Cursor Agent] -->|stdio MCP| Server[searchconsole-mcp]
  Server -->|ADC OAuth readonly| GSC[Search Console API]
  GSC -->|queries pages CTR position| Cursor
  Cursor -->|edit meta FAQ pages| Site[Your site repo]
```

## What you get

| Piece | Purpose |
|-------|---------|
| [`skills/gsc-seo-iterate/SKILL.md`](skills/gsc-seo-iterate/SKILL.md) | Agent workflow: pull → prioritize → map to codebase → edit → rebuild |
| [`examples/mcp.json.example`](examples/mcp.json.example) | Cursor MCP config snippet |
| [`SETUP.md`](SETUP.md) | Node, gcloud, OAuth, verify tools |

## What this does *not* do

- Write to Search Console (MCP is **read-only** by design)
- Replace Google Analytics (GSC = search performance only)
- Auto-deploy on a schedule (laptop OAuth is for on-demand agent runs)

## Quick start

1. Follow **[SETUP.md](SETUP.md)** (Node 18+, gcloud ADC, enable Search Console API, Cursor MCP).
2. Copy the skill into your site repo:

   ```bash
   mkdir -p .cursor/skills/gsc-seo-iterate
   cp skills/gsc-seo-iterate/SKILL.md .cursor/skills/gsc-seo-iterate/
   ```

3. Edit the skill’s **Property** and **Map to this codebase** sections for your site.
4. In Cursor Agent chat:

   > Use the gsc-seo-iterate skill. Pull top queries for the last 28 days and suggest the highest-ROI meta/FAQ updates.

## Example prompts

- “Ping Search Console and list my properties”
- “Top queries and pages for the last 28 days — prioritize high impressions / low CTR”
- “Inspect indexing for `/important-page`”
- “Pick the next SEO win from GSC and implement it (don’t commit)”

## Prioritization cheat sheet

| Signal | Action bias |
|--------|-------------|
| High impressions, low CTR, position ~5–20 | Rewrite title/meta/H1; sharpen FAQ |
| Rising queries with no dedicated page | Add or strengthen a focused page / FAQ |
| Important URLs not indexed / soft 404 | Fix canonical/sitemap/build; re-inspect |
| Same query → many URLs | Consolidate intent; adjust titles |

## Related

- Directory / list-site scaffolding from scanned URLs: pair with a `build-directory-site` skill if you use one
- MCP package: [@vmandic/searchconsole-mcp](https://github.com/vmandic/searchconsole-mcp)

## License

MIT — see [LICENSE](LICENSE).
