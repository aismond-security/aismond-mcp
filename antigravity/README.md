# AISMOND Exposure Management (Antigravity Plugin)

Cybersecurity and external attack surface management (EASM) plugin bundling the remote AISMOND MCP server and companion `aismond-mcp` skill.

## Included Components

- **Remote MCP Server (`aismond-mcp`):** `https://api.aismond.com/api/mcp` (Streamable HTTP, JSON-RPC 2.0, OAuth 2.1 + PKCE `S256` with Dynamic Client Registration, Bearer API token, or instant free 24-hour sandbox key).
- **Skill (`aismond-mcp`):** Guides OSINT app vetting, CISA KEV advisory lookups, fleet exposure triage, AI identity auditing, and non-destructive EU-hosted port verification.

## Install

```bash
agy plugin install https://github.com/aismond-security/aismond-mcp/tree/main/antigravity
```

## Authentication Options

- **Free 24h Sandbox (no signup):** Mint a sandbox token via `POST https://api.aismond.com/api/mcp/tokens/sandbox` or select the sandbox option on the OAuth consent screen to call `aismond_vet_app` and `aismond_check_cve_advisory`.
- **Pro+ Account Token:** Generate a scoped `asmd_live_*` token at `https://app.aismond.com/settings` (or authenticate via OAuth 2.1) to unlock all 14 tools and 4 SOC playbook prompts.

## Links

- Documentation: https://www.aismond.com/mcp
- Privacy Policy: https://www.aismond.com/privacy
- Terms of Service: https://www.aismond.com/terms
- Support: https://www.aismond.com/contact · support@aismond.com
- Source: https://github.com/aismond-security/aismond-mcp

EU-hosted by AISMOND (Romania, European Union).
