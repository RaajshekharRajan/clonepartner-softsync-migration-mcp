# SoftSync migration MCP server (ClonePartner Express)

Move records into SoftSync from HubSpot. Free sample first.

This is the hosted MCP server for moving records into **SoftSync** with [ClonePartner Express](https://clonepartner.com/express), a self-serve data migration tool. Add it to Claude, ChatGPT, Cursor or any MCP client, sign in, and ask your assistant to run the migration.

The server is hosted by ClonePartner. There is nothing to install or run on your machine, and no API key.

| | |
|---|---|
| MCP address | `https://softsync.clonepartner.com/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth 2.1 with PKCE (S256) and dynamic client registration, scope `mcp` |
| Moves in | Records |
| Moves from | HubSpot |
| Pricing | 30 records free, then $0.01 a record |
| Portal | [softsync.clonepartner.com](https://softsync.clonepartner.com) |
| Official MCP Registry | `com.clonepartner/softsync-migration` |

## How a migration works

1. Add this server to your AI client and sign in to ClonePartner Express.
2. Connect your current platform and your SoftSync account.
3. Run a free sample. It goes into your real SoftSync account, so you check it where you will use it.
4. If the sample looks right, move the rest.
5. Re-run before cutover if you need to. Items already paid for are not charged again.

Express only reads from your source. It is hosted in the EU. You can also run the same migration in the browser at the [portal](https://softsync.clonepartner.com).

## Add it to your client

**Claude Code**

```bash
claude mcp add --transport http softsync-migration https://softsync.clonepartner.com/mcp
```

Then run `/mcp` to sign in.

**Claude (web and Desktop).** Open **Customize**, then **Connectors**, then **Add custom connector**. Paste the address and select **Connect**.

**Cursor.** Add this to `~/.cursor/mcp.json`, then select **Authenticate** next to the server:

```json
{
  "mcpServers": {
    "softsync-migration": {
      "url": "https://softsync.clonepartner.com/mcp"
    }
  }
}
```

**Cline.** Run `cline mcp add softsync-migration https://softsync.clonepartner.com/mcp --transport streamableHttp --yes`, or add it under **MCP Servers**, then **Remote Servers**, with transport **Streamable HTTP**. See [llms-install.md](llms-install.md).

**Any other client.** Add a remote MCP server with the address above and transport Streamable HTTP. Setup steps for ChatGPT, VS Code, Windsurf, Codex and others are in [clonepartner-express-mcp](https://github.com/RaajshekharRajan/clonepartner-express-mcp/tree/main/clients).

Do not add an `Authorization` header. Your client registers itself and opens a browser window to sign in. If you do not have an account, sign up at [softsync.clonepartner.com/signup](https://softsync.clonepartner.com/signup).

## Try it

> Move our HubSpot records to SoftSync. Run the free sample first.

## The other ClonePartner Express servers

Express has one server per destination, 15 in all. The full list, with ready-made config files, is in [clonepartner-express-mcp](https://github.com/RaajshekharRajan/clonepartner-express-mcp). Agent skills and a Claude Code plugin are in [clonepartner-express-skills](https://github.com/RaajshekharRajan/clonepartner-express-skills).

## Links

- ClonePartner Express: [clonepartner.com/express](https://clonepartner.com/express)
- FAQ: [softsync.clonepartner.com/faq](https://softsync.clonepartner.com/faq)
- Support: support@clonepartner.com

## License

[MIT](LICENSE)
