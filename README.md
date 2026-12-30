# AISMOND Exposure Management MCP

Cybersecurity and External Attack Surface Management (EASM) remote MCP server combining OSINT threat intelligence, active port scanning, CVE disproof, composite device/identity posture, CAASM coverage gaps, compliance readiness, and Shadow RMM/AI app vetting across 14 deterministic tools and 4 SOC playbook prompts.

[![AISMOND MCP connector](https://glama.ai/mcp/connectors/com.aismond/aismond-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/com.aismond/aismond-mcp)
[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_AISMOND_MCP-0098FF?style=flat-square&logo=visualstudiocode&logoColor=white)](https://insiders.vscode.dev/redirect/mcp/install?name=aismond&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.aismond.com%2Fapi%2Fmcp%22%7D)
[![Install in VS Code Insiders](https://img.shields.io/badge/VS_Code_Insiders-Install_AISMOND_MCP-24bfa5?style=flat-square&logo=visualstudiocode&logoColor=white)](https://insiders.vscode.dev/redirect/mcp/install?name=aismond&quality=insiders&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.aismond.com%2Fapi%2Fmcp%22%7D)
![MCP Registry](https://img.shields.io/badge/MCP%20Registry-com.aismond%2Faismond--mcp-0034eb)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)

- **Remote Endpoint:** `https://api.aismond.com/api/mcp` (Stateless Streamable HTTP, JSON-RPC 2.0)
- **Supported Protocol Versions:** `2026-07-28`, `2025-11-25`, `2025-06-18`, `2025-03-26`, `2024-11-05`
- **Authentication:** OAuth 2.1 + PKCE (`S256`, DCR enabled), Bearer API token, or instant free 24h sandbox key (no signup)
- **Hosting:** EU-hosted (Romania, European Union) by AISMOND
- **Docs:** https://www.aismond.com/mcp · **Agent Install Guide:** [llms-install.md](./llms-install.md)

## Quick Start — Free Sandbox (No Signup)

Mint a free 24-hour sandbox token (`30 req/hr`) and call `aismond_vet_app` or `aismond_check_cve_advisory` immediately:

```bash
curl -sS -X POST https://api.aismond.com/api/mcp/tokens/sandbox
```

```bash
curl -sS -X POST https://api.aismond.com/api/mcp \
  -H "Authorization: Bearer asmd_sbx_YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"aismond_vet_app","arguments":{"app_name":"AnyDesk"}}}'
```

## Install on Agentic Platforms

### Gemini CLI

```bash
gemini extensions install https://github.com/aismond-security/aismond-mcp
```

### Claude Code (Plugin Marketplace)

```bash
claude plugin marketplace add aismond-security/aismond-mcp
claude plugin install aismond-mcp@aismond-security
```

### Google Antigravity

Install the bundled plugin from the `antigravity/` directory:

```bash
agy plugin install https://github.com/aismond-security/aismond-mcp/tree/main/antigravity
```

### OpenAI ChatGPT & Dots

Inherits from the AISMOND Exposure Management listing in the ChatGPT Plugin Directory (or add `https://api.aismond.com/api/mcp` as a custom MCP server with OAuth 2.1 DCR).

### Claude Duet, Grok Bot & Meta Muse

Connect `https://api.aismond.com/api/mcp` as a custom remote MCP connector using OAuth 2.1 + PKCE (`S256`, Dynamic Client Registration enabled) or a Bearer token (`asmd_sbx_*` free 24h sandbox key or `asmd_live_*` Pro+ key).

## Client Configuration (`mcpServers`)

### VS Code & GitHub Copilot Agent Mode (`.vscode/mcp.json`, uses OAuth 2.1 automatically)

```json
{
  "servers": {
    "aismond": {
      "type": "http",
      "url": "https://api.aismond.com/api/mcp"
    }
  }
}
```

### Claude Code, Claude Desktop, Cursor, Cline, Windsurf, OpenClaw, and Hermes

```json
{
  "mcpServers": {
    "aismond": {
      "type": "http",
      "url": "https://api.aismond.com/api/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_AISMOND_TOKEN"
      }
    }
  }
}
```

### OAuth 2.1 Discovery (Zero-Config for Supported Clients)

- **Protected Resource Metadata (RFC 9728):** `https://api.aismond.com/.well-known/oauth-protected-resource`
- **Authorization Server Metadata (RFC 8414):** `https://api.aismond.com/.well-known/oauth-authorization-server`
- **Dynamic Client Registration (RFC 7591):** `https://api.aismond.com/api/mcp/oauth/register`

## Available Tools (14)

| Tool | Title | Mode | Tier | Purpose |
| --- | --- | --- | --- | --- |
| `aismond_vet_app` | Vet Software Application | Read-only · Idempotent | Free Sandbox & Pro+ | OSINT risk score (0–100), Shadow RMM/KEV/EOL detection, and silent WinGet/PowerShell containment commands. |
| `aismond_check_cve_advisory` | Check CVE Advisory | Read-only · Idempotent | Free Sandbox & Pro+ | CVE advisory metadata, CISA KEV status, affected default ports, severity, and remediation guidance. |
| `aismond_list_companies` | List Scoped Companies | Read-only · Idempotent | Pro+ | List scoped companies with device, public IP, cybersecurity risk score, and exposed port metrics. |
| `aismond_get_exposure_summary` | Get Company Exposure Summary | Read-only · Idempotent | Pro+ | External attack surface summary, perimeter OS fingerprints, live-open ports, composite device risk metrics, and EOL/KEV/Shadow RMM/banned app counts. |
| `aismond_get_recent_risks` | Get Recent Exposure Risks | Read-only · Idempotent | Pro+ | Newly opened ports, newly first-seen risky IPs, and newly surfaced risky apps (last 1–30 days). |
| `aismond_check_cve_impact` | Check Fleet CVE Impact | Read-only · Idempotent | Pro+ | Multi-tenant CVE blast radius across companies, public IPs, authorized ranges, and installed apps (stored results only; optional disproven proof). |
| `aismond_audit_identities` | Audit Human & AI Identities | Read-only · Idempotent | Pro+ | Audit human Entra ID users and non-human/AI agent cybersecurity identities with threat intel filters across the scoped tenant. |
| `aismond_trigger_verification` | Trigger Active IP Verification | Non-destructive | Pro+ | Queue non-destructive active port scan and CVE verification using dedicated EU cloud scanners for owned IPs. |
| `aismond_list_advisories` | List Tracked CVE Advisories | Read-only · Idempotent | Pro+ | List tracked CVE and CISA KEV advisories with live fleet impact counts (defaults to affected items only). |
| `aismond_get_device_posture` | Get Device Risk Posture | Read-only · Idempotent | Pro+ | Ranked risky devices list or single-device dossier (composite risk, direct vs shared gateway/NAT exposure, OS metadata, geo/impossible travel, risky apps). |
| `aismond_list_fleet_apps` | List Fleet Applications | Read-only · Idempotent | Pro+ | Fleet-wide installed apps filtered by Shadow RMM, CISA KEV, banned policy, EOL/outdated, or category with WinGet upgrade commands. |
| `aismond_get_identity_detail` | Get Identity Detail & Activity | Read-only · Idempotent | Pro+ | Deep human or AI identity posture, correlated devices, consented OAuth apps, and cached sign-in/directory audit activity. |
| `aismond_get_coverage_gaps` | Get Asset Coverage Gaps & Sensor Health | Read-only · Idempotent | Pro+ | Asset monitoring blind spots (missing agent, EDR, MDM, or RMM) plus sanitized connector sync health. |
| `aismond_get_compliance_readiness` | Get PQC & NSPM-19 Readiness | Read-only · Idempotent | Pro+ | Stored March 2027 Chrome TLS / PQC readiness findings and opt-in NSPM-19 IT/OT/Hybrid posture snapshots. |

## SOC Playbook Prompts (4)

- `msp_morning_triage` (`company_id?`, `days?`)
- `kev_zero_day_response` (`cve_id`, `company_id?`)
- `device_compromise_investigation` (`device_id`)
- `identity_takeover_triage` (`company_id?`)

## Install as an Agent Skill

```bash
openclaw skills install @mirceamitu/aismond-mcp
```

Also compatible with `agentskills.io` hosts (see [SKILL.md](./SKILL.md)).

## Links

- Website & Docs: https://www.aismond.com/mcp
- Get Pro+ API Tokens: https://app.aismond.com/settings
- Glama Connector: https://glama.ai/mcp/connectors/com.aismond/aismond-mcp
- Privacy Policy: https://www.aismond.com/privacy
- Terms of Service: https://www.aismond.com/terms
- Support: https://www.aismond.com/contact · support@aismond.com

## License

MIT — see [LICENSE](./LICENSE).
