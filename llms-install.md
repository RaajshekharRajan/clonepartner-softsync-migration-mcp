# Installing the SoftSync migration MCP server

Instructions for an agent (Cline, Claude Code, Cursor) setting this up for someone. This is a **remote** MCP server hosted by ClonePartner. There is nothing to clone, build, install or run locally, and there is no API key to paste.

- Name: `softsync-migration`
- Address: `https://softsync.clonepartner.com/mcp`
- Transport: Streamable HTTP
- Sign-in: OAuth 2.1 with PKCE and dynamic client registration, scope `mcp`. The person signs in with their ClonePartner Express account in a browser window.

This server moves data into SoftSync. If the person is moving to a different platform, use that platform's server instead. All 15 are listed in https://github.com/RaajshekharRajan/clonepartner-express-mcp.

## Cline

Cline does **not** read MCP servers from VS Code's `settings.json`. Do not add a `cline.mcpServers` key there.

**Cline CLI:**

```bash
cline mcp add softsync-migration https://softsync.clonepartner.com/mcp --transport streamableHttp --yes
```

**Cline in VS Code:** use **MCP Servers**, then **Remote Servers**, transport **Streamable HTTP**. Or add this inside `mcpServers` in the file that **Configure MCP Servers** opens (`cline_mcp_settings.json`):

```json
{
  "mcpServers": {
    "softsync-migration": {
      "type": "streamableHttp",
      "url": "https://softsync.clonepartner.com/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Leave `autoApprove` empty. A full run is charged, so the person should see each call before it runs.

## Claude Code

```bash
claude mcp add --transport http softsync-migration https://softsync.clonepartner.com/mcp
```

Then run `/mcp` to sign in.

## Cursor

Add `{"url": "https://softsync.clonepartner.com/mcp"}` as `softsync-migration` under `mcpServers` in `~/.cursor/mcp.json`, then select **Authenticate**.

## After it connects

Every migration starts with a free sample in the person's real SoftSync account (30 records free, then $0.01 a record). Start with `kbm_list_pairs`, and follow the instructions the server sends when it connects. Accounts connect through a link from `kbm_get_connect_url`, so never ask the person for a key or password in the chat. Run the sample (`kbm_start_sample`), check it with the person, and start the full run only when they say yes.

## If it does not work

- **The browser window never opens.** The client is treating this as a local server. Check the transport is Streamable HTTP and the address ends in `/mcp`.
- **A 401 response.** That is expected before sign-in.
