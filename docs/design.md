# annex-gmail-mcp Design

## Overview

annex-gmail-mcp is a Model Context Protocol (MCP) server that provides Gmail capabilities to RAM. It is a **standalone MCP server** - not configuration in life-os or another repo.

## Architecture Principles

### 1. Standalone MCP Server

This repo contains:
- MCP server implementation (Node.js/TypeScript)
- Gmail API wrapper
- OAuth2 authentication handling

RAM owns:
- MCP server configuration (`.mcp.json`)
- Trust model enforcement (approval workflows)
- Draft file storage (life-os `drafts/email/`)

### 2. External Data Stays External

This server **never stores email content**. It:
- Fetches from Gmail on demand
- Returns data to caller (RAM/Claude)
- Does not cache or persist emails

Storage of derived insights happens in life-os (via RAM), not here.

### 3. Trust Model is RAM's Responsibility

This MCP server does NOT enforce trust boundaries. RAM does:

| Action | MCP Server | RAM |
|--------|------------|-----|
| Read emails | Returns data | Direct call |
| Create draft | Creates in Gmail | Direct call |
| Send email | Sends if called | **Gates with approval** |

The `gmail_send` tool will execute if called. RAM must only call it after user approval.

## MCP Tools Specification

### gmail_list_messages

List recent emails from inbox.

**Parameters:**
- `maxResults` (number, optional): Maximum messages to return (default: 10, max: 100)
- `labelIds` (string[], optional): Filter by labels (default: ["INBOX"])

**Returns:**
```json
{
  "messages": [
    {
      "id": "abc123",
      "threadId": "thread123",
      "snippet": "Preview text...",
      "from": "sender@example.com",
      "subject": "Email subject",
      "date": "2024-12-02T10:00:00Z"
    }
  ]
}
```

### gmail_search

Search emails using Gmail query syntax.

**Parameters:**
- `query` (string, required): Gmail search query (e.g., "from:john@example.com")
- `maxResults` (number, optional): Maximum messages to return (default: 10)

**Returns:** Same as `gmail_list_messages`

### gmail_get_message

Get full content of a specific email.

**Parameters:**
- `messageId` (string, required): The message ID from list/search

**Returns:**
```json
{
  "id": "abc123",
  "threadId": "thread123",
  "from": "sender@example.com",
  "to": ["recipient@example.com"],
  "cc": [],
  "subject": "Email subject",
  "date": "2024-12-02T10:00:00Z",
  "body": {
    "text": "Plain text content...",
    "html": "<html>HTML content...</html>"
  },
  "attachments": [
    {"filename": "doc.pdf", "mimeType": "application/pdf", "size": 12345}
  ]
}
```

### gmail_create_draft

Create a draft email in Gmail.

**Parameters:**
- `to` (string[], required): Recipient email addresses
- `subject` (string, required): Email subject
- `body` (string, required): Email body (plain text)
- `cc` (string[], optional): CC recipients
- `bcc` (string[], optional): BCC recipients

**Returns:**
```json
{
  "draftId": "draft123",
  "message": {
    "id": "msg123",
    "threadId": "thread123"
  }
}
```

### gmail_send

Send an email.

**Parameters:**
- `to` (string[], required): Recipient email addresses
- `subject` (string, required): Email subject
- `body` (string, required): Email body (plain text)
- `cc` (string[], optional): CC recipients
- `bcc` (string[], optional): BCC recipients
- `threadId` (string, optional): Thread ID for replies

**Returns:**
```json
{
  "messageId": "msg123",
  "threadId": "thread123",
  "labelIds": ["SENT"]
}
```

**Trust Note:** This tool will send if called. RAM must gate access with user approval.

### gmail_list_labels

List all Gmail labels.

**Returns:**
```json
{
  "labels": [
    {"id": "INBOX", "name": "INBOX", "type": "system"},
    {"id": "Label_1", "name": "Work", "type": "user"}
  ]
}
```

## Implementation

### Technology Stack

- **Runtime:** Node.js 18+
- **Language:** TypeScript
- **MCP SDK:** `@modelcontextprotocol/sdk`
- **Gmail API:** `googleapis` npm package
- **Auth:** OAuth2 with offline refresh tokens

### File Structure

```
annex-gmail-mcp/
  src/
    index.ts           # MCP server entry point
    gmail-client.ts    # Gmail API wrapper
    auth.ts            # OAuth2 handling
    tools/
      list-messages.ts
      search.ts
      get-message.ts
      create-draft.ts
      send.ts
      list-labels.ts
  docs/
    setup.md           # Setup guide
    design.md          # This file
  package.json
  tsconfig.json
  README.md
```

### Authentication Flow

1. First-time setup: `npm run auth`
   - Opens browser for Google OAuth
   - User grants permissions
   - Stores refresh token at `~/.config/ram/google-token.json`

2. Runtime:
   - Load refresh token
   - Exchange for access token
   - Auto-refresh when expired

## RAM Integration

### MCP Configuration

In RAM's `.mcp.json`:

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

### Email Draft Workflow

When user requests email composition:

1. **RAM receives request** (voice/API)
2. **RAM calls Claude** with email task
3. **Claude drafts content** and optionally calls `gmail_create_draft`
4. **RAM saves to life-os** at `drafts/email/YYYY-MM-DD-recipient-subject.md`
5. **RAM presents draft** to user
6. **User approves** with explicit "send it"
7. **RAM calls `gmail_send`** (only after approval)
8. **RAM updates draft file** status to "sent"

### Draft File Format

```markdown
# Email Draft: [Subject]

**To:** recipient@example.com
**Subject:** [Subject line]
**Status:** draft | approved | sent
**Created:** YYYY-MM-DD HH:MM

---

[Email body content here]

---

*Draft created by Claude. Requires approval before sending.*
```

## Testing

### Manual Testing

```bash
# Test read capabilities
npm run test:list
npm run test:search "from:github.com"
npm run test:get <message-id>

# Test draft (doesn't send)
npm run test:draft

# Test send (USE WITH CAUTION)
npm run test:send
```

### Integration Tests

```bash
npm test
```

Tests mock Gmail API responses to verify MCP tool behavior.

## Security Considerations

1. **Credentials storage:** OAuth credentials stored in user's home directory, not in repo
2. **Scope minimization:** Request only needed scopes (read, compose, send, labels)
3. **Trust enforcement:** RAM enforces send approval; MCP server doesn't
4. **No email storage:** Server doesn't persist email content

## Future Enhancements

1. **Attachment support:** Read/send attachments
2. **Label management:** Create/modify labels
3. **Thread management:** Archive, delete, mark as read
4. **Calendar integration:** Separate `annex-gcal-mcp` server
