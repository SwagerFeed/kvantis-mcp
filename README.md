# Kvantis MCP Server

[![Kvantis MCP connector](https://glama.ai/mcp/connectors/io.github.SwagerFeed/kvantis/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.SwagerFeed/kvantis)

Manage cloud servers from AI agents. The Kvantis MCP server lets Claude, Cursor, VS Code (Copilot agent mode) or any
[Model Context Protocol](https://modelcontextprotocol.io) client compare plans, deploy a VPS, check its status and clean
up — on **Vultr, Hetzner, DigitalOcean and Linode**, paid from one prepaid balance topped up in crypto, no KYC.

- **Endpoint:** `https://api.kvantis.org/mcp`
- **Transport:** Streamable HTTP (remote, nothing to install)
- **Auth:** none for the catalog (plans, regions, OS); your Kvantis API key in `Authorization: Bearer <key>` for servers and balance
- **Registry:** [`io.github.SwagerFeed/kvantis`](https://registry.modelcontextprotocol.io/v0/servers?search=kvantis)
- **Docs:** [kvantis.org/mcp](https://kvantis.org/mcp)

## Get an API key

The catalog works without a key, so an agent can compare plans and regions before you sign up.
Sign up at [kvantis.org](https://kvantis.org/register), then create a key in **Dashboard → API keys**.
A **read-only** key only exposes the read tools — a safe default for agents that just watch servers and balance.

## Connect

### Claude Code

```bash
claude mcp add --transport http kvantis https://api.kvantis.org/mcp \
  --header "Authorization: Bearer YOUR_KVANTIS_API_KEY"
```

### Cursor — `~/.cursor/mcp.json`

```json
{
  "mcpServers": {
    "kvantis": {
      "url": "https://api.kvantis.org/mcp",
      "headers": { "Authorization": "Bearer YOUR_KVANTIS_API_KEY" }
    }
  }
}
```

### VS Code — `.vscode/mcp.json`

```json
{
  "servers": {
    "kvantis": {
      "type": "http",
      "url": "https://api.kvantis.org/mcp",
      "headers": { "Authorization": "Bearer YOUR_KVANTIS_API_KEY" }
    }
  }
}
```

### Claude Desktop — `claude_desktop_config.json` (via `mcp-remote`, needs Node.js)

```json
{
  "mcpServers": {
    "kvantis": {
      "command": "npx",
      "args": ["mcp-remote", "https://api.kvantis.org/mcp", "--header", "Authorization: Bearer YOUR_KVANTIS_API_KEY"]
    }
  }
}
```

Ready-to-copy files are in [`examples/`](examples).

## Tools

| Tool | What it does | Key |
|---|---|---|
| `list_plans` | Plans (Atom, Spark, Core, Turbo, Titan): vCPU, RAM, disk, traffic, monthly and hourly price, regions | no key needed |
| `list_regions` | Data-center locations in 35+ cities | no key needed |
| `list_os` | Installable operating systems | no key needed |
| `quote` | Exact price before deploying: add-ons, Windows license, VAT | no key needed |
| `list_currencies` | Coins and networks accepted for top-ups | no key needed |
| `list_servers` | Your servers with status and IP addresses | read-only ok |
| `get_server` | One server, including its SSH host key fingerprint | read-only ok |
| `get_balance` | Balance, monthly cost and how long the balance lasts | read-only ok |
| `get_payment` | Status of a top-up | read-only ok |
| `top_up` | Create a crypto payment to the balance — you pay from your own wallet | full access |
| `get_credentials` | Login user and password for SSH (secret) | full access |
| `create_server` | Deploy a server — charges the balance | full access |
| `reboot_server` / `stop_server` / `start_server` | Power actions | full access |
| `reinstall_server` | Wipe the disk and reinstall the OS (asks for the label) | full access |
| `change_ip` | New public IPv4, data kept, one-time fee (asks for the label) | full access |
| `destroy_server` | Delete a server and all its data | full access |

## Example prompts

- “What’s the cheapest Kvantis plan in Frankfurt, and how long would my balance last on it?”
- “Deploy an Ubuntu 24.04 Atom server in Amsterdam called `vpn` with my SSH key, then tell me its IP and host key fingerprint.”
- “Show my servers that are stopped and ask me before destroying any of them.”

## Safety

- Deploying charges your balance and destroying deletes all data; both tools carry MCP annotations
  (`destructiveHint`, `openWorldHint`) so clients ask you before running them.
- `destroy_server` only works when the agent repeats the server’s label (`confirm_label`).
- `reinstall_server` and `change_ip` also need the label; `top_up` only creates a payment — you send it from your wallet.
- Retried `create_server` calls (same arguments within 10 minutes) return the same server instead of a second bill.
- Read-only keys can’t see or call any write tool. Revoke keys any time in the dashboard.

## Also

- REST API with the same actions: [kvantis.org/blog/deploy-a-vps-via-api](https://kvantis.org/blog/deploy-a-vps-via-api)
- News: [t.me/kvantis_news](https://t.me/kvantis_news) · [x.com/kvantis_cloud](https://x.com/kvantis_cloud)
- Support: [kvantis.org/support](https://kvantis.org/support)

This repository holds the public description of the hosted server (README, [`server.json`](server.json) for the MCP
Registry, client examples). The server itself runs at `api.kvantis.org`.

## License

[MIT](LICENSE)
