# Multies MCP Connector & Official Extensions

Official public connector manifests and setup guides for the **Multies** remote Model Context Protocol (MCP) server ([multies.si](https://multies.si)).

Multies is an all-in-one small-business workspace combining custom-domain email, shared inboxes, team chat, projects & tasks, docs, files, contacts/CRM, meetings, booking, forms, e-signing, invoices, and human-approved AI agent inboxes.

## Official Listing Status

- **Official MCP Registry:** Active — `io.github.fintex-agent/multies` (`https://registry.modelcontextprotocol.io/v0.1/servers?search=multies`)
- **Official Claude Directory:** Live — [claude.ai/directory/multies](https://claude.ai/directory/multies)
- **Google Gemini CLI Extensions Gallery:** Indexed via root `gemini-extension.json` + `gemini-cli-extension` topic
- **OpenAI / ChatGPT Connectors:** Submitted (pending review)
- **Google Antigravity Plugin:** Packaged in `.antigravity-plugin/plugin.json` + `mcp_config.json` + `skills/multies/`
- **Cursor Plugin:** Packaged in `.cursor-plugin/plugin.json` + `mcp.json`
- **Cline MCP Marketplace:** Includes `llms-install.md` and `assets/logo-400.png`
- **Docker MCP Registry:** Remote Streamable HTTP server definition

## Endpoints

| Endpoint | URL | Best For |
| --- | --- | --- |
| Full workspace MCP | `https://multies.si/api/v1/mcp` | Full scoped access across mail, tasks, docs, chat, CRM, meetings, and more |
| Compact MCP | `https://multies.si/api/v1/mcp/compact` | Clients with small tool-count limits (4 discovery/call tools) |
| Read-only workspace MCP | `https://multies.si/api/v1/workspace-read/mcp` | Read-only project, task, and document lookups (up to 5 tools) |

## Quick Install

### Gemini CLI
```bash
gemini extensions install https://github.com/MaisySen/multies-mcp
```

### Google Antigravity
```bash
agy plugin install https://github.com/MaisySen/multies-mcp
```

### Claude
Connect in one click from [claude.ai/directory/multies](https://claude.ai/directory/multies), or add `https://multies.si/api/v1/mcp` as a custom connector.

### Cursor / VS Code / Windsurf / Zed / Mistral Le Chat / Cline / Other MCP Clients
Add remote Streamable HTTP URL:

```text
https://multies.si/api/v1/mcp
```

See [llms-install.md](./llms-install.md) for JSON configuration snippets using either OAuth 2.1 PKCE (RFC 7591 dynamic client registration, no API key needed) or a scoped Bearer API key.

## Authentication & Security

- **OAuth 2.1 + PKCE (S256):** Dynamic Client Registration (RFC 7591), Protected Resource Metadata (`/.well-known/oauth-protected-resource/api/v1/mcp`), Authorization Server Metadata (`/.well-known/oauth-authorization-server`), and Token Revocation (RFC 7009).
- **Scoped API Keys:** `Authorization: Bearer mm_live_...` from **Settings → Developers → API keys**. Add `?tools=scoped` to expose only permitted tools.
- **Human-in-the-Loop Guardrails:** New agent inboxes start with human approval required before sending mail, strict daily send caps, and workspace permission enforcement. Neither OAuth nor API keys can loosen agent guardrails or approve waiting messages.
- **Revoke Anytime:** **Settings → Developers → Connected AI apps** in Multies.

## Discovery Metadata

- MCP Server Card: `https://multies.si/.well-known/mcp/server-card.json`
- Agent Card: `https://multies.si/.well-known/agent-card.json`
- Tool Catalogue: `https://multies.si/developers/mcp`
- Connection Guide: `https://multies.si/guides/connect-ai-with-mcp`
- Privacy Policy: `https://multies.si/privacy`
- Support: `contact@fintex.au` (Fintex Australia Pty Ltd)

## License

MIT License — applies to the connector manifests and documentation in this repository. Multies itself is a hosted service provided by Fintex Australia Pty Ltd.
