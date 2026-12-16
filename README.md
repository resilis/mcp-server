# Resilis MCP server

Resilis is a cloud platform for apps and data. Its hosted MCP server lets your AI coding agent deploy apps, add managed Postgres, and check logs and metrics for you.

- **Endpoint:** `https://mcp.resilis.io`
- **Transport:** Streamable HTTP
- **Sign-in:** OAuth. Your agent asks you to sign in to Resilis when it connects.
- **Docs:** https://resilis.io/docs/agents-and-mcp/

This repository holds the server's listing for the [MCP Registry](https://registry.modelcontextprotocol.io) (`server.json`). The server itself is hosted by Resilis. You don't need to install or run anything.

## Connect

Claude Code:

```sh
claude mcp add --transport http resilis https://mcp.resilis.io
claude mcp login resilis
```

Codex CLI:

```sh
codex mcp add resilis --url https://mcp.resilis.io
codex mcp login resilis
```

Other clients: add `https://mcp.resilis.io` as a remote (Streamable HTTP) MCP server. Sign in when the client asks.

## Try it before signing up

Anyone can call `initialize` and `tools/list` without signing in. Every tool call needs sign-in.

```sh
curl -s https://mcp.resilis.io/mcp \
  -H 'content-type: application/json' \
  -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## What your agent can do

| Area | Examples |
| --- | --- |
| Projects | List and create projects and their environments |
| Apps | Deploy from your local workspace or a GitHub repository, then follow the build to the end |
| Deployments | Check status, read build and runtime logs, restart, redeploy, roll back |
| Databases | Create managed Postgres, bind it to an app, take backups and restore |
| Object storage | Create buckets, issue access keys, sign object links |
| Resources | Set environment variables and custom domains, start and stop services |
| Observability | Read metrics and app protection events |

Your agent only gets the access you approve at sign-in. Read-only, deploy, and delete access are separate. A delete is prepared first and needs its own confirmation.

## Support

Questions or problems: open an issue here, or see https://resilis.io/docs/agents-and-mcp/.
