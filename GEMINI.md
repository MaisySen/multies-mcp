# Multies MCP Context for Gemini CLI

Multies (`https://multies.si`) is an all-in-one small-business workspace uniting custom-domain email, shared inboxes, team chat, projects & tasks, docs, files, contacts/CRM, meetings, booking, forms, e-signing, invoices, and human-approved AI agent inboxes.

## Endpoints

- **Full workspace MCP (Streamable HTTP):** `https://multies.si/api/v1/mcp`
- **Compact mode (for clients with small tool limits):** `https://multies.si/api/v1/mcp/compact`
- **Read-only tasks & docs endpoint:** `https://multies.si/api/v1/workspace-read/mcp`

## Guardrails & Best Practices

1. Start read-only (`list_projects`, `list_tasks`, `search_tasks`, `search_docs`, `read_doc`, `my_work`) before modifying workspace records.
2. Call `tools/list` on the authenticated connection to see the exact tools permitted by the user's granted scopes.
3. Respect Multies' human-in-the-loop safety model: outgoing emails and agent actions require human approval inside Multies by default. Never attempt to loosen approval rules, send caps, or allowed recipients.
4. Confirm with the user before creating, updating, sending, or deleting records, and pass an `Idempotency-Key` header on `POST /api/v1/mcp` retries where supported.
5. Never ask users to paste API keys or credentials into chat; use OAuth 2.1 PKCE sign-in or environment/key settings.
