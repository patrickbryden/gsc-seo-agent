# Example — filled “Map to this codebase” table

After you copy `skills/gsc-seo-iterate/SKILL.md` into a real site, the mapping
section might look like this (static site + JSON data):

| Page type | Edit where | Rebuild |
|-----------|------------|---------|
| Homepage FAQ / meta | `index.html` | `npm run build` |
| Category / landing pages | `scripts/lib/render.js` + templates | `npm run build` |
| Listing facts | `data/listings.json` | `npm run build` |
| Crawlability | `robots.txt`, `sitemap.xml` | build |

Property block example:

```markdown
- Search Console property: `sc-domain:example.com`
- Public site: `https://example.com/`
- MCP server: `searchconsole-mcp` (read-only)
- GCP quota project: `example-gsc`
```
