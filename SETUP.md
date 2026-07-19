# Setup — Search Console MCP + Cursor

## Prerequisites

- **Node.js 18+** (for `npx`)
- **Google Cloud SDK** (`gcloud`) for Application Default Credentials
- A Google account that owns (or can access) your property in [Search Console](https://search.google.com/search-console)
- [Cursor](https://cursor.com/) with Agent / MCP support

macOS (Homebrew):

```bash
brew install node
brew install --cask google-cloud-sdk
```

## 1. Google Cloud project + API

Use any GCP project for **API quota** (it is not your Search Console property).

```bash
export GCP_PROJECT=your-gcp-project-id

gcloud config set project "$GCP_PROJECT"
gcloud services enable searchconsole.googleapis.com --project="$GCP_PROJECT"
```

## 2. OAuth (Application Default Credentials)

Sign in with the Google account that sees your site in Search Console:

```bash
gcloud auth application-default login \
  --scopes=https://www.googleapis.com/auth/webmasters.readonly

gcloud auth application-default set-quota-project "$GCP_PROJECT"
```

Confirm the property appears for that account in Search Console (URL-prefix or domain property).

## 3. Cursor MCP config

Merge into `~/.cursor/mcp.json` (user-level so it works across projects):

```json
{
  "mcpServers": {
    "searchconsole-mcp": {
      "command": "npx",
      "args": ["-y", "@vmandic/searchconsole-mcp"],
      "env": {
        "GOOGLE_CLOUD_PROJECT": "your-gcp-project-id"
      }
    }
  }
}
```

See also [`examples/mcp.json.example`](examples/mcp.json.example).

If Cursor launches without your shell `PATH` (common with nvm), use absolute paths to `npx` / `node` in `command` and `env.PATH`.

Restart Cursor → **Settings → MCP** → confirm `searchconsole-mcp` is connected (green).

## 4. Verify

In Agent chat:

1. “Ping the Search Console MCP” → `gsc_mcp_server_ping`
2. “List my Search Console properties” → `gsc_list_sites`
3. “Top queries for \<your-site\> last 28 days” → `gsc_search_analytics`

Use the **exact** `site_url` string returned by `gsc_list_sites` (e.g. `sc-domain:example.com` or `https://www.example.com/`).

## 5. Install the skill in your site repo

```bash
mkdir -p .cursor/skills/gsc-seo-iterate
cp /path/to/gsc-seo-agent/skills/gsc-seo-iterate/SKILL.md \
  .cursor/skills/gsc-seo-iterate/
```

Edit placeholders in that file:

- Search Console property / public site URL
- Table mapping page types → files → rebuild command
- Pair with any project SEO skill you already have

## Security

- Do **not** commit ADC JSON, service-account keys, or `~/.config/gcloud/` into git
- MCP scope is **read-only** (`webmasters.readonly`)
- Prefer on-demand agent runs for personal OAuth; use a service account only if you later add unattended automation (and add that SA email as a Search Console user)

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| MCP missing in Cursor | Restart Cursor; check `~/.cursor/mcp.json` JSON validity |
| `npx` / node not found | Absolute path to nvm/Homebrew `npx` in MCP `command` |
| Empty `gsc_list_sites` | Wrong Google account on ADC; re-run `application-default login` |
| 403 / quota errors | Set `GOOGLE_CLOUD_PROJECT` + `gcloud auth application-default set-quota-project` |
| Tools exist but wrong property | Pass `site_url` exactly as listed by `gsc_list_sites` |
