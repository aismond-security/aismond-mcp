# Installing AISMOND Exposure Management MCP (Agent Guide)

This guide enables AI coding agents (such as Cline, Cursor, Claude Code, and VS Code agents) to connect to the AISMOND remote MCP server with zero local dependencies.

## Server Details

- **Server Name:** `aismond`
- **Transport:** Remote Streamable HTTP (`streamableHttp` / `http`)
- **URL:** `https://api.aismond.com/api/mcp`
- **Local install required:** No (remote hosted server)

## Step 1: Obtain a Bearer Token

- **Option A — Instant Free Sandbox Token (no signup, 24h TTL, 30 req/hr):**
  ```bash
  curl -sS -X POST https://api.aismond.com/api/mcp/tokens/sandbox
  ```
  Extract the `token` field (`asmd_sbx_...`). This unlocks `aismond_vet_app` and `aismond_check_cve_advisory`.
- **Option B — Pro+ Account Token (all 8 tools):**
  Ask the user to create a scoped `asmd_live_...` token at `https://app.aismond.com/settings`.

## Step 2: Add Server Configuration

Add the following entry to the MCP client's configuration file (e.g., `cline_mcp_settings.json`, `.cursor/mcp.json`, or `.mcp.json`):

```json
{
  "mcpServers": {
    "aismond": {
      "type": "streamableHttp",
      "url": "https://api.aismond.com/api/mcp",
      "headers": {
        "Authorization": "Bearer <AISMOND_TOKEN>"
      },
      "disabled": false
    }
  }
}
```

## Step 3: Verify Connectivity

Send an unauthenticated `tools/list` probe (or use the client's MCP refresh):

```bash
curl -sS -X POST https://api.aismond.com/api/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

Expected result: HTTP `200` returning all 8 tool definitions (`aismond_vet_app`, `aismond_check_cve_advisory`, `aismond_list_companies`, `aismond_get_exposure_summary`, `aismond_get_recent_risks`, `aismond_check_cve_impact`, `aismond_audit_identities`, `aismond_trigger_verification`).
