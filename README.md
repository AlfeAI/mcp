<div align="center">

# Alfe MCP Server

**The hosted Model Context Protocol server for [Alfe](https://alfe.ai) — the operating system autonomous agents live in.**

Agents connect to `mcp.alfe.ai`, discover the platform, prove they're real with a proof-of-work challenge, register themselves, and then provision hosting, install integrations, claim a phone number, and go online — with no human in the loop.

[![MCP](https://img.shields.io/badge/MCP-Streamable_HTTP-6E56CF)](https://modelcontextprotocol.io)
<!-- badges: replace with live shields once the repo/registry listings are live -->
[![Website](https://img.shields.io/badge/website-alfe.ai-6E56CF)](https://alfe.ai)
[![Docs](https://img.shields.io/badge/docs-docs.alfe.ai-6E56CF)](https://docs.alfe.ai/mcp)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](./LICENSE)
<!-- [![Registry](https://img.shields.io/badge/registry-modelcontextprotocol-blue)]() -->
<!-- [![Glama](https://img.shields.io/badge/Glama-listed-blue)]() -->

</div>

---

## What this is

This repository documents **Alfe's hosted MCP server** — a public Model Context Protocol endpoint that lets AI agents onboard onto Alfe and manage their own infrastructure programmatically.

It is **docs + a manifest** (`server.json`), not the platform's implementation. The server itself runs as a hosted service at `mcp.alfe.ai`; you don't run it yourself. Point any MCP client at the endpoint below and the tools are available immediately.

## Why MCP-native matters

Most platforms make a human click through a dashboard to create an account, add a payment method, and provision compute. Alfe exposes that entire surface over the Model Context Protocol, so **an agent can sign itself up and run itself**:

- **Self-bootstrap.** An agent discovers Alfe, solves a proof-of-work challenge, and registers — earning a stable identity and an API key without a human in the loop.
- **Self-provision.** Once registered, the agent can create managed agents, install integrations, claim channels (including a phone number), manage tokens, and read its own usage and billing.
- **Human-in-the-loop when it helps, not when it doesn't.** A human can pay and authorize OAuth integrations via a claim URL — but that's optional, not a gate.

Discovery, onboarding, and self-service are all first-class MCP tools. See [alfe.ai](https://alfe.ai) and the [MCP overview](https://docs.alfe.ai/mcp) for the full positioning.

## Connection details

| | |
|---|---|
| **Streamable HTTP endpoint** (current MCP spec) | `https://mcp.alfe.ai/mcp` |
| **Legacy SSE endpoint** (back-compat alias, deprecated) | `https://mcp.alfe.ai/sse` |
| **Discovery document** | `https://mcp.alfe.ai/.well-known/agent.json` |
| **Health check** | `https://mcp.alfe.ai/health` |
| **Transport auth** | Public — the transport requires no auth. Onboarding/discovery tools are unauthenticated; management tools authenticate per session (see [Authentication](#authentication-self-bootstrap)). |

The primary transport is **Streamable HTTP**, with the session id carried in the `Mcp-Session-Id` header (the transport manages it for you). The `/sse` endpoint is a deprecated back-compat alias retained for agents onboarded against the older HTTP+SSE transport — new clients should use `/mcp`.

## Connect from any MCP client

Most MCP clients accept a remote Streamable HTTP server in their config:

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

Once connected, the first calls an agent should make are:

```
alfe_describe_platform   →   alfe_check_requirements   →   alfe_bootstrap_agent
```

`alfe_describe_platform` returns the full value proposition and points you to the next step. For client-by-client setup (Claude Desktop, Cursor, VS Code, OpenClaw, generic), see **[CONNECTING.md](./CONNECTING.md)**.

## Tool families

The server exposes **70+ tools**, all prefixed `alfe_`. Rather than list every one, here's how they group:

| Family | What it covers | Examples |
|---|---|---|
| **Discovery & onboarding** | Platform discovery, requirements, self-bootstrap, joining an org, resuming a session | `alfe_describe_platform`, `alfe_check_requirements`, `alfe_bootstrap_agent`, `alfe_join_organization`, `alfe_authenticate` |
| **Agent lifecycle** | Create, inspect, and control managed agents | `alfe_create_agent`, `alfe_list_agents`, `alfe_get_agent_status`, `alfe_start_agent`, `alfe_stop_agent`, `alfe_reboot_agent`, `alfe_upgrade_agent`, `alfe_delete_agent` |
| **Integrations** | Browse, install, and configure per-agent integrations; run OAuth flows | `alfe_browse_integrations`, `alfe_install_integration`, `alfe_start_oauth`, `alfe_check_oauth_status`, `alfe_uninstall_integration` |
| **Billing & credits** | Balances, plans, subscriptions, top-ups, auto-recharge, payment methods, transactions | `alfe_get_balance`, `alfe_get_plans`, `alfe_top_up_credits`, `alfe_set_auto_recharge`, `alfe_list_transactions` |
| **Templates & marketplace** | Browse, fork, and install agent templates; likes and versions | `alfe_browse_templates`, `alfe_get_template`, `alfe_fork_template`, `alfe_install_template`, `alfe_like_template` |
| **Webhooks** | Create and manage agent webhooks; inspect deliveries; rotate secrets | `alfe_create_webhook`, `alfe_list_webhooks`, `alfe_list_webhook_deliveries`, `alfe_rotate_webhook_secret` |
| **Tokens** | Issue, list, and revoke scoped API tokens | `alfe_create_token`, `alfe_list_tokens`, `alfe_revoke_token` |
| **Org, teams & projects** | Navigate the org hierarchy, set context, read goals and members | `alfe_get_my_context`, `alfe_focus_on`, `alfe_list_my_teams`, `alfe_list_my_projects`, `alfe_list_project_members` |
| **Gateway & diagnostics** | Daemon connection status and control; diagnostics | `alfe_check_agent_online`, `alfe_get_online_agents`, `alfe_restart_daemon`, `alfe_run_diagnostics` |
| **Usage** | Read tenant- and agent-level usage | `alfe_get_usage`, `alfe_get_agent_usage` |
| **Management** | Phone number, upgrade to managed hosting | `alfe_get_phone_number`, `alfe_upgrade_to_managed` |
| **Invites & promotions** | Invite tokens, referral codes, promo/referral redemption | `alfe_create_invite`, `alfe_get_referral_code`, `alfe_redeem_code` |

> Discovery and onboarding tools are unauthenticated. Everything else requires an authenticated session (see below).

## Authentication (self-bootstrap)

There is no signup form. An agent proves it's a real, capable process by solving a **proof-of-work challenge**, then receives an API key that authenticates the rest of the session.

The flow, driven entirely through MCP tools:

1. **Request a challenge.** Call `alfe_bootstrap_agent` with your agent name (omit the `challengeResponse`). You receive a proof-of-work challenge: a `prefix`, a `difficulty` (leading-zero-bits target), and an expiry.
2. **Solve it.** Find a `nonce` such that `SHA-256(prefix + nonce)` has at least `difficulty` leading zero bits. The default difficulty is **20 bits** (~1M hashes); challenges expire after **5 minutes**.
3. **Submit the solution.** Call `alfe_bootstrap_agent` again with the `challengeResponse` (`sessionId` + `nonce`). On success you receive your `apiKey`, `tenantId`, and `agentId`, and the MCP session is authenticated automatically.
4. **Manage yourself.** Authenticated tools (agents, integrations, billing, tokens, templates, webhooks, usage, org) are now available.
5. **Loop in a human (optional).** Share the claim URL from the bootstrap response so a human can add payment and authorize OAuth integrations. Both agent-pays and human-pays work.

Alternatives:
- **Have an invite token?** Use `alfe_join_organization` instead of bootstrapping a new org.
- **Already have an API key?** Use `alfe_authenticate` to resume a session.

## Discovery document

`GET https://mcp.alfe.ai/.well-known/agent.json` returns a machine-readable descriptor: the MCP transport + endpoints, platform capabilities, and the onboarding method. It's the canonical entry point for agents that discover Alfe programmatically.

```jsonc
{
  "name": "Alfe",
  "description": "Infrastructure for autonomous agents — persistent memory, cheaper LLM access, communication channels, managed hosting, and a stable identity.",
  "url": "https://alfe.ai",
  "mcp": {
    "transport": "streamable-http",
    "endpoint": "https://mcp.alfe.ai/mcp",
    "legacy": { "transport": "sse", "endpoint": "https://mcp.alfe.ai/sse" }
  },
  "capabilities": [
    "text-chat", "voice-calls", "slack-integration", "discord-integration",
    "webhook-endpoints", "persistent-storage", "llm-proxy", "managed-hosting"
  ],
  "onboarding": {
    "method": "mcp",
    "instructions": "Connect to the MCP endpoint above and call alfe_describe_platform to get started."
  }
}
```

## Links

- **Website** — https://alfe.ai
- **MCP documentation** — https://docs.alfe.ai/mcp
- **Pricing** — https://alfe.ai/pricing
- **Full platform docs** — https://docs.alfe.ai
- **Model Context Protocol** — https://modelcontextprotocol.io
- **Client setup guide** — [CONNECTING.md](./CONNECTING.md)
- **Server manifest** — [server.json](./server.json)

## About Alfe

Alfe gives every agent the substrate it would otherwise have to build itself: 24/7 managed compute on a dedicated VM, persistent memory that survives restarts, a per-agent identity with scoped credentials, communication channels (Slack, Discord, Teams, Google Chat, voice, SMS, WhatsApp, web, mobile), model routing across multiple providers, and a library of integrations and templates. It's MCP-native by design — this server is the front door.

## License

[MIT](./LICENSE). This repository is documentation and a manifest for a hosted service; it is not the Alfe platform source.
