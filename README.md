# annex-gmail-mcp

Gmail MCP server for RAM orchestration layer. Provides email read, draft, and send capabilities via the Model Context Protocol.

## Overview

This MCP server wraps Gmail API functionality for use by [RAM (Remote Agent Manager)](https://github.com/jeff-atriumn/remote-agent-manager). It follows the architecture principles:

- **Standalone MCP server** - RAM configures and calls this server
- **External data stays external** - No email storage; fetch on demand
- **Trust model enforcement** - Send operations require explicit approval

## Architecture

```
+------------------+     +-------------------+     +---------+
|       RAM        | --> | annex-gmail-mcp   | --> | Gmail   |
| (orchestration)  |     | (MCP server)      |     | API     |
+------------------+     +-------------------+     +---------+
```

RAM owns:
- MCP server configuration (`.mcp.json`)
- When to call the MCP server
- Trust model enforcement (approval for sends)
- Draft storage in life-os (`drafts/email/`)

This server provides:
- Gmail API abstraction via MCP tools
- OAuth2 authentication flow
- Read, search, draft, send capabilities

## MCP Tools

| Tool | Description | Approval Required |
|------|-------------|-------------------|
| `gmail_list_messages` | List recent emails | No |
| `gmail_search` | Search emails by query | No |
| `gmail_get_message` | Get full email content | No |
| `gmail_create_draft` | Create draft in Gmail | No |
| `gmail_send` | Send email | **Yes** (RAM enforces) |
| `gmail_list_labels` | List Gmail labels | No |

## Setup

See [docs/setup.md](docs/setup.md) for detailed setup instructions:

1. Create GCP project and enable Gmail API
2. Configure OAuth consent screen
3. Create OAuth credentials
4. Install and configure MCP server
5. Add to RAM's `.mcp.json`

## RAM Integration

Add to RAM's `.mcp.json`:

```json
{
  "mcpServers": {
    "gmail": {
      "command": "node",
      "args": ["/path/to/annex-gmail-mcp/dist/index.js"],
      "env": {
        "GOOGLE_CREDENTIALS_PATH": "~/.config/ram/google-credentials.json",
        "GOOGLE_TOKEN_PATH": "~/.config/ram/google-token.json"
      }
    }
  }
}
```

## Trust Model

RAM enforces the trust model, not this MCP server:

| Action | MCP Tool | RAM Behavior |
|--------|----------|--------------|
| Read emails | `gmail_list_messages`, `gmail_get_message` | Direct call |
| Search emails | `gmail_search` | Direct call |
| Create draft | `gmail_create_draft` | Direct call |
| **Send email** | `gmail_send` | **Requires user approval** |

The approval workflow:
1. Claude drafts email to `life-os/drafts/email/`
2. RAM presents draft to user
3. User explicitly approves ("send it", "approved")
4. RAM calls `gmail_send`

## Related

- [RAM](https://github.com/jeff-atriumn/remote-agent-manager) - Orchestration layer
- [life-os](https://github.com/atriumn/life-os) - Personal knowledge layer
