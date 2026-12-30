---
name: multies
description: Use the Multies MCP server to search and manage business email, shared inboxes, projects, tasks, docs, chat, contacts/CRM, meetings, forms, and invoices while respecting user permissions and human-approval guardrails.
---

# Multies Workspace Skill

When the user asks about their Multies workspace (`https://multies.si`), use the bundled `multies` MCP server:

1. **Discover available tools first:** Only call tools exposed by `tools/list` for the current OAuth grant or API key scope.
2. **Read before write:** Prefer `my_work`, `get_counts`, `search_everything`, `list_projects`, `list_tasks`, `search_tasks`, `search_docs`, and `read_doc` to gather grounded facts with exact titles, owners, and due dates.
3. **Human confirmation for changes & sends:** Always summarize proposed edits or outbound messages and ask the user before executing write or email-sending tools (`send_email`, `reply`, `schedule_send`, `bulk_update_tasks`, `invite_guest`, etc.).
4. **Preserve safety guardrails:** Multies enforces server-side workspace permissions, agent approval queues (`approvalMode: "always"` by default), and daily send caps.
5. **Reference links:**
   - Full tool catalogue: `https://multies.si/developers/mcp`
   - Connection guide: `https://multies.si/guides/connect-ai-with-mcp`
   - Read-only endpoint: `https://multies.si/api/v1/workspace-read/mcp`
