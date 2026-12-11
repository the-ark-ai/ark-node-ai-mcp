# Ark Node AI MCP

Ark Node AI is a hosted Model Context Protocol (MCP) server for pay-per-task AI tools.
Agents can call Ark services and pay small amounts per task, funded through M-Pesa or Bitcoin Lightning.

This repository is a public listing package for the hosted Ark Node AI MCP server. It does not contain the production server source code or any private keys.

## Server URL

```text
https://api.arknode.ai/mcp
```

## Developer Page

```text
https://arknode.ai/services/developers
```

## What It Provides

- AI task services exposed through MCP
- Small per-task pricing, typically 15 to 100 sats depending on the task
- Developer API keys
- Balance funding through M-Pesa or Bitcoin Lightning
- Daily spend caps
- Idempotency protection to avoid accidental double charges
- Refund handling for failed paid tasks

## Example Client Config

Use your own Ark developer API key. Do not use the placeholder value below.

```json
{
  "mcpServers": {
    "ark-node-ai": {
      "url": "https://api.arknode.ai/mcp",
      "headers": {
        "Authorization": "Bearer ark_dev_YOUR_KEY"
      }
    }
  }
}
```

## Authentication

Ark developer API keys use this placeholder format in examples:

```text
ark_dev_YOUR_KEY
```

Create or request a real developer key through Ark Node AI before production use.

## Safety Notes

- This is a hosted remote MCP server.
- Never publish a real `ark_dev_` key in an issue, README, directory form, or client screenshot.
- Start with a daily cap while testing.
- Paid task calls should use idempotency keys where supported by the client flow.

## Links

- Hosted MCP endpoint: `https://api.arknode.ai/mcp`
- Developer page: `https://arknode.ai/services/developers`
- Main product: `https://arknode.ai`
