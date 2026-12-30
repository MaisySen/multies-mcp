# Installing Multies MCP (Instructions for Cline & AI Coding Agents)

Multies is a hosted remote Model Context Protocol (MCP) server using stateless **Streamable HTTP**. No local cloning, Docker container, or npm install is required.

## Option 1: OAuth 2.1 Sign-In (Recommended — No API Key Required)

Add the remote MCP server URL to your client configuration:

- **Full workspace endpoint:** `https://multies.si/api/v1/mcp`
- **Compact endpoint (4 meta-tools for clients with tight tool limits):** `https://multies.si/api/v1/mcp/compact`
- **Read-only projects, tasks & docs endpoint:** `https://multies.si/api/v1/workspace-read/mcp`

Generic JSON configuration (`streamable-http` / remote HTTP MCP):

```json
{
  "mcpServers": {
    "multies": {
      "type": "streamableHttp",
      "url": "https://multies.si/api/v1/mcp"
    }
  }
}
```

When prompted, your client discovers OAuth 2.1 metadata automatically from:
- `https://multies.si/.well-known/oauth-protected-resource/api/v1/mcp`
- `https://multies.si/.well-known/oauth-authorization-server`

Multies supports RFC 7591 Dynamic Client Registration (public PKCE `S256` clients). Sign in to Multies, select a workspace, and grant scoped permissions (specific areas, Read only, or Read and write).

## Option 2: Scoped API Key (`Authorization: Bearer`)

If your MCP client does not support OAuth 2.1 DCR, create a scoped API key in Multies under **Settings -> Developers -> API keys**, store it securely in your client's secret/environment store as `MULTIES_API_KEY`, and pass:

```json
{
  "mcpServers": {
    "multies": {
      "type": "streamableHttp",
      "url": "https://multies.si/api/v1/mcp?tools=scoped",
      "headers": {
        "Authorization": "Bearer ${MULTIES_API_KEY}"
      }
    }
  }
}
```

## Verify Installation

1. Authenticate via OAuth or API key.
2. Call `tools/list` to confirm tools match the granted scopes (e.g., `list_projects`, `list_tasks`, `search_docs`, `my_work`).
3. Run `my_work` or `list_projects` to confirm connectivity.

## Notes

- To disconnect an OAuth app, open **Settings -> Developers -> Connected AI apps** in Multies.
- Full documentation: https://multies.si/developers/mcp
- Connection guide: https://multies.si/guides/connect-ai-with-mcp
