# turbopress Hosting MCP Server

Official remote MCP server of [turbopress](https://turbopress.io/en/), managed WordPress and web hosting from Germany. It connects your turbopress customer account to Claude, ChatGPT and any other MCP client, so you can check and manage your hosting in plain language.

This repository contains the documentation. The server is hosted by turbopress, there is nothing to install.

| | |
|---|---|
| Endpoint | `https://mcp.turbopress.io/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth (turbopress customer login) or bearer token |
| Registry name | `de.turbopress/hosting` |
| Price | Included for all turbopress customers |

## What you can do

- **Website status and diagnostics:** check site health, find causes of errors, measure load time
- **Hosting and server resources:** disk space and usage
- **WordPress maintenance:** updates with automatic backup first, staging, backup and restore
- **Domains, DNS and SSL:** view and edit DNS records, issue certificates, set up redirects
- **Email:** create and manage mailboxes
- **Databases and FTP:** create databases and manage access
- **Invoices and support:** view invoices, open and answer tickets
- **AI Launch:** publish websites built with Claude or ChatGPT ([AI Launch plan](https://turbopress.io/en/ai-launch/) required)

Example prompts:

- "Is my website online, and are there any errors?"
- "Which plugins on my WordPress site are outdated?"
- "Create the mailbox info@ for my domain."
- "How much disk space do I have left?"

## Setup

### Claude

Add turbopress from the [connector directory](https://claude.ai/directory/turbopress) and approve the connection with your turbopress login.

### ChatGPT

Install the official turbopress plugin from the ChatGPT plugin page and approve the connection. Developer mode is not required.

### Claude Code

Create a token in the [customer panel](https://panel.turbopress.io/) under "KI-Zugriff", then run:

```bash
claude mcp add --transport http turbopress https://mcp.turbopress.io/mcp \
  --header "Authorization: Bearer YOUR_TOKEN"
```

### Other MCP clients

Add a remote server with the URL `https://mcp.turbopress.io/mcp` and sign in with your turbopress account. For clients that use a JSON configuration:

```json
{
  "mcpServers": {
    "turbopress": {
      "url": "https://mcp.turbopress.io/mcp"
    }
  }
}
```

The exact format depends on the client.

## Permissions and safety

- **Two scopes:** "read and write" (default for new connections) or "read only". The scope is enforced on the server and can be changed per connection at any time.
- **Confirmation:** AI clients usually ask before a write action. This depends on the settings of your client.
- **Deletion is limited:** website files and domains cannot be deleted through the MCP server. Mailboxes and databases can be deleted, and this is irreversible.
- **No automatic purchases:** the assistant only prepares an order link, you confirm the order yourself.
- **Logging:** every action is logged with account, connection, tool and result. Passwords are never logged.
- **Revoke anytime:** remove a connection in the customer panel under "KI-Zugriff". It takes effect immediately.

## Requirements

A turbopress hosting account. You can [test turbopress free for 14 days](https://turbopress.io/en/).

## Links

- [Managed WordPress hosting](https://turbopress.io/en/wordpress-hosting/)
- [Build a website with Claude](https://turbopress.io/en/build-website-with-claude/) (German)
- [turbopress AI](https://turbopress.io/en/ai-hosting-tools/) (German)
- [turbopress API](https://turbopress.io/en/hosting-api/)
- [Full MCP documentation](https://panel.turbopress.io/knowledgebase/168/) (German)

## Support

Please open a ticket in the [customer panel](https://panel.turbopress.io/) or use the [contact page](https://turbopress.io/en/contact/). Never post tokens or passwords in GitHub issues.

---

turbopress GmbH, Dresden, Germany · [turbopress.io](https://turbopress.io/en/) · [Imprint](https://turbopress.io/en/legal-notice/)
