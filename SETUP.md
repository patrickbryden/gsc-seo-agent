# Setup — Search Console MCP + coding agents

Google auth is the same for every client. Only the **MCP config path** and
**where you put agent instructions** change (see [README](README.md#works-with)).

## Prerequisites

- **Node.js 18+** (for `npx`)
- **Google Cloud SDK** (`gcloud`) for Application Default Credentials
- A Google account that owns (or can access) your property in [Search Console](https://search.google.com/search-console)
- An MCP-capable agent: Cursor, Claude Code, Antigravity, Windsurf, Claude Desktop, etc.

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

## 3. MCP config (pick your client)

Same server everywhere: `npx -y @vmandic/searchconsole-mcp`.

### Cursor

Merge into `~/.cursor/mcp.json` (user-level):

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

See [`examples/mcp.json.example`](examples/mcp.json.example).

If Cursor launches without your shell `PATH` (common with nvm), use absolute paths to `npx` / `node` in `command` and `env.PATH`.

Restart Cursor → **Settings → MCP** → confirm `searchconsole-mcp` is connected.

### Claude Code

Project scope (shareable via git — no secrets in the file):

```bash
cp examples/claude-code/mcp.json.example /path/to/your-site/.mcp.json
# edit GOOGLE_CLOUD_PROJECT
```

Or CLI:

```bash
claude mcp add --scope user searchconsole-mcp -- npx -y @vmandic/searchconsole-mcp
claude mcp list
```

Details: [`examples/claude-code/README.md`](examples/claude-code/README.md).

### Antigravity / Windsurf / Claude Desktop / other

Add a **stdio** MCP server in that product’s settings:

| Field | Value |
|-------|--------|
| Command | `npx` (or absolute path to `npx`) |
| Args | `-y` `@vmandic/searchconsole-mcp` |
| Env | `GOOGLE_CLOUD_PROJECT=your-gcp-project-id` |

Restart the app and confirm the server shows as connected.

## 4. Verify

In any agent chat:

1. “Ping the Search Console MCP” → `gsc_mcp_server_ping`
2. “List my Search Console properties” → `gsc_list_sites`
3. “Top queries for \<your-site\> last 28 days” → `gsc_search_analytics`

Use the **exact** `site_url` string returned by `gsc_list_sites` (e.g. `sc-domain:example.com` or `https://www.example.com/`).

## 5. Install agent instructions in your site repo

| Client | Install |
|--------|---------|
| Cursor | Copy `skills/gsc-seo-iterate/SKILL.md` → `.cursor/skills/gsc-seo-iterate/` |
| Claude Code | Copy `examples/claude-code/CLAUDE.md.example` → `.claude/CLAUDE.md` (or merge) |
| Generic / others | Copy `examples/AGENTS.md.example` → `AGENTS.md` or project rules |

Edit placeholders in every case:

- Search Console property / public site URL
- Table mapping page types → files → rebuild command

## Security

- Do **not** commit ADC JSON, service-account keys, or `~/.config/gcloud/` into git
- MCP scope is **read-only** (`webmasters.readonly`)
- Prefer on-demand agent runs for personal OAuth; use a service account only if you later add unattended automation (and add that SA email as a Search Console user)

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| MCP missing in client | Restart app; check MCP JSON validity for that product |
| `npx` / node not found | Absolute path to nvm/Homebrew `npx` in MCP `command` |
| Empty `gsc_list_sites` | Wrong Google account on ADC; re-run `application-default login` |
| 403 / quota errors | Set `GOOGLE_CLOUD_PROJECT` + `gcloud auth application-default set-quota-project` |
| Tools exist but wrong property | Pass `site_url` exactly as listed by `gsc_list_sites` |
