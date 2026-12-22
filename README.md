# Seemi Cloud MCP server and plugin

Create and manage databases and storage on [Seemi Cloud](https://cloud.seemi.net) from your AI agent.

- **Databases and services:** PostgreSQL 18, MySQL 8, Redis and RabbitMQ
- **Storage:** S3-compatible object storage
- **Operations:** backups, restores, password resets, undeploy and delete

The MCP server is hosted by Seemi, so there is nothing to run yourself. This repository holds the plugin files that connect your AI tool to it, plus a skill that teaches the agent how to use it safely.

| | |
|---|---|
| **MCP server URL** | `https://cloudportal.seemi.net/mcp` |
| **Transport** | Streamable HTTP |
| **Sign-in** | OAuth 2.1 (Microsoft or Google), or an API key |

## Install

### Any MCP client

Add this to your client's MCP configuration, then sign in when asked:

```json
{
  "mcpServers": {
    "seemi-cloud": {
      "type": "http",
      "url": "https://cloudportal.seemi.net/mcp"
    }
  }
}
```

### Claude Code

```bash
claude plugin marketplace add seemitech/seemi-cloud-mcp
claude plugin install seemi-cloud@seemitech
```

Then run `/mcp` to sign in.

### Grok Build

```bash
grok plugin install seemitech/seemi-cloud-mcp --trust
```

### Using an API key instead

If your client can't open a sign-in window, create a key in the [Seemi portal](https://cloudportal.seemi.net) under **Connect an AI agent**, then send it as a header:

```text
Authorization: Bearer <your Seemi API key>
```

Keep the key in an environment variable or secret store. Never commit it.

## Try it

- "Create a free PostgreSQL database on Seemi Cloud and put the connection string in my .env file."
- "Create an S3 storage account in Europe and give me the settings for my app."
- "Back up my Seemi database, then show me which backups I can restore."

## Tools

| Tool | What it does | Asks you first |
|---|---|---|
| `list_plans` | Lists plans with prices and regions | |
| `list_resources` | Lists your databases and storage accounts | |
| `get_resource` | Shows one resource and its connection settings | |
| `create_resource` | Creates a database or storage account | |
| `get_activity` | Shows the progress of a long operation | |
| `create_storage_key` | Creates an S3 key | |
| `list_backups` | Lists backups you can restore | |
| `create_backup` | Takes a backup now | |
| `restore_backup` | Restores a backup | Yes |
| `undeploy_resource` | Removes a resource from the server and keeps its backups | Yes |
| `reset_database_password` | Sets a new MySQL or PostgreSQL admin password | Yes |
| `delete_resource` | Permanently deletes a resource and its backups | Yes |

## Security

- **Network access:** the plugin connects only to `cloudportal.seemi.net`.
- **No local code:** it contains no scripts, hooks or binaries.
- **Limited permissions:** each agent gets only the permissions you choose, within one organization or resource group.
- **Credentials:** connection passwords and S3 keys are returned only if you grant the agent that permission.

Report a security issue to [cloud.support@seemi.net](mailto:cloud.support@seemi.net). Please don't open a public issue for it.

## Links

[Agent guide](https://cloudportal.seemi.net/agents.md) · [API reference](https://cloudportal.seemi.net/scalar/agent) · [Pricing](https://cloud.seemi.net/pricing) · [Status](https://cloud.seemi.net/status) · [Privacy](https://cloud.seemi.net/privacy) · [Terms](https://cloud.seemi.net/legal/terms)

## License

The files in this repository are [MIT licensed](LICENSE). Use of the Seemi Cloud service is covered by its own [terms](https://cloud.seemi.net/legal/terms).
