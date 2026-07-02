# Contributing

This repository is **documentation and a manifest** for Alfe's hosted MCP server (`mcp.alfe.ai`). The server itself is operated by Alfe; there is no server code to build or run here.

## What belongs here

- Corrections and improvements to the docs (`README.md`, `CONNECTING.md`).
- Updates to `server.json` when endpoints, transports, or metadata change.
- Client setup instructions for additional MCP clients.

## How to contribute

1. Open an issue describing the problem or suggestion, **or** open a pull request directly for small fixes.
2. Keep claims accurate and grounded — the connection details, tool names, and flows here mirror the live server. If you're unsure, mark it and ask rather than guessing.
3. For anything about the platform itself (new tools, capabilities, pricing), the source of truth is [docs.alfe.ai](https://docs.alfe.ai) and [alfe.ai](https://alfe.ai).

## Reporting server issues

If the MCP server itself is misbehaving (connection failures, tool errors), please include:

- The endpoint you connected to (`/mcp` or `/sse`).
- Your MCP client and version.
- The tool call and the error response.
- Output of `https://mcp.alfe.ai/health` at the time.

Thanks for helping keep the docs accurate.
