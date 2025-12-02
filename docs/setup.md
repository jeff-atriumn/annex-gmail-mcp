# Setup Guide

Complete setup guide for annex-gmail-mcp.

## 1. Google Cloud Project Setup

### Create/Select GCP Project

1. Go to [Google Cloud Console](https://console.cloud.google.com)
2. Create a new project (e.g., `ram-integrations`) or use existing
3. Note the Project ID for later

### Enable Gmail API

1. Navigate to "APIs & Services" > "Library"
2. Search for "Gmail API"
3. Click "Enable"

### Configure OAuth Consent Screen

1. Go to "APIs & Services" > "OAuth consent screen"
2. Select "External" user type (or Internal if using Google Workspace)
3. Fill required fields:
   - App name: `ram`
   - User support email: your email
   - Developer contact: your email
4. Add scopes (see below)
5. Add your email as a test user (required for unverified apps)

### Create OAuth 2.0 Credentials

1. Go to "APIs & Services" > "Credentials"
2. Click "Create Credentials" > "OAuth client ID"
3. Application type: "Desktop app"
4. Name: `ram-gmail`
5. Download the JSON file

## 2. Required Gmail API Scopes

| Scope | Purpose |
|-------|---------|
| `https://www.googleapis.com/auth/gmail.readonly` | Read emails, list messages, get message content |
| `https://www.googleapis.com/auth/gmail.compose` | Create and update email drafts |
| `https://www.googleapis.com/auth/gmail.send` | Send emails (requires approval per trust model) |
| `https://www.googleapis.com/auth/gmail.labels` | Read and manage labels for organization |

**Recommendation:** Start with `gmail.readonly` + `gmail.compose` for initial testing. Add `gmail.send` only when ready to implement sending with approval.

## 3. Store Credentials

```bash
# Create secure location for credentials
mkdir -p ~/.config/ram/

# Copy downloaded credentials
cp ~/Downloads/client_secret_*.json ~/.config/ram/google-credentials.json
```

**Important:** Never commit credentials to git. Add to `.gitignore`:
```
~/.config/ram/google-credentials.json
~/.config/ram/google-token.json
```

## 4. Install MCP Server

```bash
cd annex-gmail-mcp
npm install
npm run build
```

## 5. First-Time OAuth Flow

Run the MCP server manually to complete OAuth:

```bash
npm run auth
```

This will:
1. Open browser for Google sign-in
2. Prompt for permission grants
3. Store token at `~/.config/ram/google-token.json`

## 6. Configure RAM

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

## 7. Verify Setup

Test the MCP server:

```bash
# List recent emails
npm run test:list

# Search emails
npm run test:search "from:github.com"
```

## Troubleshooting

### "Token expired" errors

Delete the token and re-authenticate:
```bash
rm ~/.config/ram/google-token.json
npm run auth
```

### "Access denied" errors

Ensure your email is added as a test user in the OAuth consent screen.

### "Scope not authorized" errors

Re-run OAuth flow after adding required scopes to the consent screen.
