# gsc-seo-agent

Wire any **MCP-capable coding agent** to **Google Search Console**, then pull real search analytics and propose (or apply) SEO/AEO edits in your site repo.

This is a **workflow kit**, not a hosted product:

1. A local read-only [Search Console MCP](https://www.npmjs.com/package/@vmandic/searchconsole-mcp) server (open protocol — not Cursor-only)
2. Agent instructions that map GSC signals → concrete code/content changes (Cursor skill, Claude Code `CLAUDE.md`, or generic `AGENTS.md`)
3. Setup docs for Google OAuth (Application Default Credentials)

Battle-tested against a live static directory site ([drinkcraftbeer.ca](https://drinkcraftbeer.ca/)); the templates here are **generic** so you can drop them into any project.

```mermaid
flowchart LR
  Agent[Coding agent] -->|stdio MCP| Server[searchconsole-mcp]
  Server -->|ADC OAuth readonly| GSC[Search Console API]
  GSC -->|queries pages CTR position| Agent
  Agent -->|edit meta FAQ pages| Site[Your site repo]
```

## Works with

| Client | MCP (data pipe) | Instructions (workflow) |
|--------|-----------------|-------------------------|
| **Cursor** | `~/.cursor/mcp.json` | Copy skill → `.cursor/skills/gsc-seo-iterate/` |
| **Claude Code** | `.mcp.json` or `claude mcp add` | Copy → `CLAUDE.md` / `.claude/CLAUDE.md` |
| **Other MCP clients** (Antigravity, Windsurf, Claude Desktop, etc.) | That product’s MCP settings (same `npx` server) | Copy → [`examples/AGENTS.md.example`](examples/AGENTS.md.example) or paste into project rules |

**Portable:** OAuth setup, MCP server, prioritization rules, example prompts.  
**Packaging differs:** each product loads instructions from a different path — use the matching example below.

## What you get

| Piece | Purpose |
|-------|---------|
| [`skills/gsc-seo-iterate/SKILL.md`](skills/gsc-seo-iterate/SKILL.md) | Full workflow template (source of truth for the process) |
| [`examples/mcp.json.example`](examples/mcp.json.example) | Cursor-style MCP config |
| [`examples/claude-code/`](examples/claude-code/) | Claude Code `.mcp.json` + `CLAUDE.md` snippet |
| [`examples/AGENTS.md.example`](examples/AGENTS.md.example) | Generic drop-in for other agents |
| [`SETUP.md`](SETUP.md) | Node, gcloud, OAuth, verify tools |

## What this does *not* do

- Write to Search Console (MCP is **read-only** by design)
- Replace Google Analytics (GSC = search performance only)
- Auto-deploy on a schedule (laptop OAuth is for on-demand agent runs)

## Quick start

### 1. Google + MCP (once)

Follow **[SETUP.md](SETUP.md)** (Node 18+, gcloud ADC, enable Search Console API).  
Auth is the same for every client; only the MCP config file path changes.

### 2. Add instructions for your agent

**Cursor**

```bash
mkdir -p .cursor/skills/gsc-seo-iterate
cp skills/gsc-seo-iterate/SKILL.md .cursor/skills/gsc-seo-iterate/
```

Edit **Property** and **Map to this codebase**, then in chat:

> Use the gsc-seo-iterate skill. Pull top queries for the last 28 days and suggest the highest-ROI meta/FAQ updates.

**Claude Code**

```bash
cp examples/claude-code/mcp.json.example .mcp.json
# edit GOOGLE_CLOUD_PROJECT in .mcp.json

mkdir -p .claude
cp examples/claude-code/CLAUDE.md.example .claude/CLAUDE.md
# or append that content into an existing CLAUDE.md
```

Fill placeholders, then:

```bash
claude mcp list   # confirm searchconsole-mcp
```

> Pull top queries for the last 28 days from Search Console and suggest the highest-ROI meta/FAQ updates. Follow the GSC SEO workflow in CLAUDE.md.

**Antigravity / Windsurf / other MCP hosts**

1. Add the same stdio server as in [`examples/mcp.json.example`](examples/mcp.json.example) using that product’s MCP UI or config file.
2. Copy [`examples/AGENTS.md.example`](examples/AGENTS.md.example) to `AGENTS.md` (or paste into project rules / custom instructions).
3. Fill `YOUR_*` placeholders and run the same prompts.

### 3. Verify

In any agent:

- “Ping Search Console and list my properties”
- “Top queries and pages for the last 28 days — prioritize high impressions / low CTR”

Use the **exact** `site_url` from `gsc_list_sites`.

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
- Claude Code MCP docs: [code.claude.com/docs/en/mcp](https://code.claude.com/docs/en/mcp)

## License

MIT — see [LICENSE](LICENSE).
