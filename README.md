<p align="center">
  <img src="assets/logo.png" alt="Seemi Cloud" width="160">
</p>

<h1 align="center">Seemi Cloud MCP server</h1>

<p align="center">
  Create and manage cloud databases and storage from your AI assistant.
</p>

<p align="center">
  <a href="https://cloud.seemi.net/features/mcp">Product page</a> ·
  <a href="https://cloudportal.seemi.net/agents.md">Agent guide</a> ·
  <a href="https://cloud.seemi.net/pricing">Pricing</a> ·
  <a href="https://cloud.seemi.net/status">Status</a>
</p>

---

Connect your AI assistant to [Seemi Cloud](https://cloud.seemi.net) and ask for what you need in plain language. Your assistant creates the service, waits until it's ready and writes the connection settings to your project.

> "Create a free PostgreSQL database on Seemi Cloud and put the connection string in my .env file."

**What it can manage**

- **PostgreSQL 18**, with pgvector, PostGIS and point-in-time recovery
- **MySQL 8**
- **Redis** and **RabbitMQ**
- **S3-compatible object storage**

Each database runs in its own dedicated container, with full admin access. There's a free tier, and you don't need a card to start.

The server is hosted by Seemi, so there's nothing to run yourself. This repository holds the plugin files that connect your AI tool to it, and a skill that teaches the agent to use it safely.

| | |
|---|---|
| **Server URL** | `https://cloudportal.seemi.net/mcp` |
| **Transport** | Streamable HTTP |
| **Sign-in** | OAuth 2.1 with Microsoft or Google, or an API key |
| **Registry name** | `net.seemi/cloud` in the [MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=net.seemi/cloud) |

## Get started

### Chat apps

In Claude, ChatGPT, Gemini, Grok, Le Chat or Microsoft Copilot, add a custom connector with this URL and sign in:

```text
https://cloudportal.seemi.net/mcp
```

The [product page](https://cloud.seemi.net/features/mcp) has steps for each app.

### Claude Code

```bash
claude plugin marketplace add seemitech/seemi-cloud-mcp
claude plugin install seemi-cloud@seemitech
```

Then run `/mcp` and sign in.

### Google Antigravity

```bash
agy plugin install https://github.com/seemitech/seemi-cloud-mcp
```

Antigravity opens your browser to sign in when the server connects.

### Grok Build

```bash
grok plugin install seemitech/seemi-cloud-mcp --trust
```

### VS Code

Add this to `.vscode/mcp.json`, then sign in when asked:

```json
{
  "servers": {
    "seemi-cloud": {
      "type": "http",
      "url": "https://cloudportal.seemi.net/mcp"
    }
  }
}
```

### Cursor and other MCP clients

Create an [API key](#use-an-api-key), then add this to your client's MCP configuration. For Cursor, that's `~/.cursor/mcp.json`.

```json
{
  "mcpServers": {
    "seemi-cloud": {
      "url": "https://cloudportal.seemi.net/mcp",
      "headers": {
        "Authorization": "Bearer <SEEMI_API_KEY>"
      }
    }
  }
}
```

### Use an API key

Use a key for coding agents, scripts and any client that can't open a sign-in window.

1. Sign in to the [Seemi portal](https://cloudportal.seemi.net) and create your organization.
2. On the organization page, choose **Connect an AI agent**.
3. Name the agent, choose what it may do, and create the key.
4. Copy the key. It's shown only once.

Keep keys out of git. If one is exposed, revoke it in the portal and create a new one.

## Things to ask

- "Create a MySQL database for this project in Amsterdam and add the settings to .env."
- "Set up S3 storage for file uploads and create a key."
- "Add a Redis cache for my sessions."
- "Back up my database before I run this migration."
- "Restore yesterday's backup of orders-db."
- "Undeploy my staging database so I stop paying for it, but keep the backups."

## Tools

| Tool | What it does | Asks you first |
|---|---|:-:|
| `about_seemi_cloud` | Answers questions about Seemi, its security, pricing and support | |
| `list_plans` | Lists plans with prices and regions | |
| `list_resources` | Lists your databases and storage accounts | |
| `get_resource` | Shows one resource and, if allowed, its connection settings | |
| `create_resource` | Creates a database, service or storage account | |
| `get_activity` | Shows the progress of a long operation | |
| `create_storage_key` | Creates an S3 key; the secret is shown once | |
| `list_backups` | Lists the backups you can restore | |
| `create_backup` | Takes a backup now | |
| `restore_backup` | Restores a backup, or brings back an undeployed resource | Yes |
| `undeploy_resource` | Takes a resource offline and keeps its backups | Yes |
| `reset_database_password` | Sets a new MySQL or PostgreSQL admin password | Yes |
| `delete_resource` | Permanently deletes a resource and its backups | Yes |

You can use the same operations over REST. See the [API reference](https://cloudportal.seemi.net/scalar/agent/).

## You stay in control

When you connect, you choose what the agent may do:

| Permission | Read only | Developer (default) | Full agent |
|---|:-:|:-:|:-:|
| See resources, plans and status | Yes | Yes | Yes |
| Create databases and storage | | Yes | Yes |
| Read connection details | | Yes | Yes |
| Take backups | | Yes | Yes |
| Restore and undeploy | | | Yes |
| Delete permanently | | | |

Permanent delete is never part of a preset. You have to turn it on yourself.

- **Limited reach:** each agent belongs to one organization and can be limited to one resource group.
- **Recorded changes:** every change an agent makes appears in your organization's audit log.
- **Instant disconnect:** revoke an agent in the portal and it stops working immediately.
- **Safety backups:** a running resource is backed up before it's restored or undeployed.

## Security and privacy

- The plugin connects only to `cloudportal.seemi.net`.
- It contains no scripts, hooks or binaries.
- Seemi's information security management system is [certified to ISO/IEC 27001:2022](https://cloud.seemi.net/security/compliance).
- The [privacy policy](https://cloud.seemi.net/privacy#ai-agents) explains what Seemi receives and logs from AI connections.

To report a vulnerability, see [SECURITY.md](SECURITY.md).

## Troubleshooting

| Problem | What to do |
|---|---|
| "This app can't connect to Seemi Cloud" | Your app isn't set up for sign-in yet. Use an [API key](#use-an-api-key). |
| `PERMISSION_MISSING` | Add the permission to the agent in the portal. |
| `FREE_SLOT_IN_USE` | You're already using your free allowance. Use that resource, or add a card and choose a paid plan. |
| `RATE_LIMITED` | Wait for the time shown in the error, then try again. |
| A free database has stopped | Open it in the portal and start it again. Your data isn't deleted. |

The [agent guide](https://cloudportal.seemi.net/agents.md) lists every error and limit.

## Support

Email [cloud.support@seemi.net](mailto:cloud.support@seemi.net) for help with your account or services. For a problem with the files in this repository, [open an issue](https://github.com/seemitech/seemi-cloud-mcp/issues).

## License

The files in this repository are [MIT licensed](LICENSE). Your use of Seemi Cloud is covered by its [terms of service](https://cloud.seemi.net/legal/terms).

Product names belong to their owners. Listing them here doesn't imply that they endorse Seemi Cloud.
