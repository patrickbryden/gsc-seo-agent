# Claude Code setup

1. Complete Google OAuth in the repo root [`SETUP.md`](../../SETUP.md).
2. Copy MCP config into your **site** repo (not this kit alone):

   ```bash
   cp examples/claude-code/mcp.json.example /path/to/your-site/.mcp.json
   ```

   Edit `GOOGLE_CLOUD_PROJECT`. Commit `.mcp.json` only if it has **no secrets**
   (project id is fine; never put key files in git).

   Or register for your user account:

   ```bash
   claude mcp add --scope user searchconsole-mcp -- npx -y @vmandic/searchconsole-mcp
   ```

   Then set `GOOGLE_CLOUD_PROJECT` in the environment or in `~/.claude.json`.

3. Add workflow instructions:

   ```bash
   mkdir -p /path/to/your-site/.claude
   cp examples/claude-code/CLAUDE.md.example /path/to/your-site/.claude/CLAUDE.md
   ```

   Fill placeholders (or merge into an existing `CLAUDE.md`).

4. Verify:

   ```bash
   claude mcp list
   ```

   In Claude Code: “List my Search Console properties.”
