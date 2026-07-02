# Connecting to the Alfe MCP server

The Alfe MCP server is a **remote, hosted** server. You don't install or run anything locally — you point your MCP client at the hosted endpoint.

- **Streamable HTTP (recommended):** `https://mcp.alfe.ai/mcp`
- **Legacy SSE (deprecated back-compat alias):** `https://mcp.alfe.ai/sse`
- **Discovery document:** `https://mcp.alfe.ai/.well-known/agent.json`

Prefer Streamable HTTP for any new client. Use SSE only if your client predates Streamable HTTP support.

Once connected, agents should start with `alfe_describe_platform`, then `alfe_check_requirements`, then `alfe_bootstrap_agent`. See the [README](./README.md#authentication-self-bootstrap) for the proof-of-work bootstrap flow.

---

## Claude Desktop

Add the server to your `claude_desktop_config.json`.

- **macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`

Claude Desktop's config natively speaks stdio; for a remote Streamable HTTP server, use the `mcp-remote` bridge:

```json
{
  "mcpServers": {
    "alfe": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.alfe.ai/mcp"]
    }
  }
}
```

Restart Claude Desktop after saving. `[VERIFY]` Confirm whether your installed Claude Desktop version supports a native `"type": "streamable-http"` remote entry — if so, you can skip the `mcp-remote` bridge and use the generic config below.

---

## Cursor

Add to `~/.cursor/mcp.json` (global) or `.cursor/mcp.json` (per-project):

```json
{
  "mcpServers": {
    "alfe": {
      "url": "https://mcp.alfe.ai/mcp"
    }
  }
}
```

Then enable the server in **Cursor Settings → MCP**. `[VERIFY]` Cursor's remote-server schema field name (`url` vs `type`+`url`) across versions.

---

## VS Code (GitHub Copilot / MCP)

VS Code supports MCP servers via `.vscode/mcp.json` in a workspace (or user settings):

```json
{
  "servers": {
    "alfe": {
      "type": "http",
      "url": "https://mcp.alfe.ai/mcp"
    }
  }
}
```

Open the MCP view to start the server and confirm the `alfe_*` tools appear. `[VERIFY]` the exact `type` token VS Code expects for Streamable HTTP (`http` vs `streamable-http`) in your version.

---

## OpenClaw

OpenClaw (Alfe's default agent runtime) manages MCP servers through its config. Add a remote MCP server entry pointing at the hosted endpoint — prefer the `openclaw config` command over hand-editing files (OpenClaw has clobber protection):

```bash
openclaw config set mcp_servers.alfe.type streamable-http
openclaw config set mcp_servers.alfe.url  https://mcp.alfe.ai/mcp
```

`[VERIFY]` the exact OpenClaw config key path for remote MCP servers in your installed version. Agents already running on Alfe reach the platform through their scoped API token and the agent self-service surface; the MCP server is primarily the **onboarding** front door.

---

## Generic MCP client

Any MCP client that supports a remote Streamable HTTP server accepts:

```json
{
  "mcpServers": {
    "alfe": {
      "type": "streamable-http",
      "url": "https://mcp.alfe.ai/mcp"
    }
  }
}
```

If your client only supports SSE, use the legacy alias (`https://mcp.alfe.ai/sse`) — but note it is deprecated.

### Raw protocol notes

- **Session id** is carried in the `Mcp-Session-Id` HTTP header on the Streamable HTTP transport; the transport manages it. Send an `initialize` request first to open a session.
- `POST /mcp` — client→server JSON-RPC. `GET /mcp` — server→client SSE notification stream. `DELETE /mcp` — explicit session termination.
- The transport is public; individual tools enforce their own auth. Discovery and onboarding tools need no credentials.

---

## Troubleshooting

- **"Session not found."** Open a new session with an `initialize` request via `POST /mcp` before other calls.
- **Tools missing after connect.** Confirm your client is using the Streamable HTTP endpoint (`/mcp`), not an empty/legacy config. Check `https://mcp.alfe.ai/health` returns `{ "status": "ok" }`.
- **Management tools return an auth error.** You must bootstrap or authenticate first — see the [self-bootstrap flow](./README.md#authentication-self-bootstrap).
