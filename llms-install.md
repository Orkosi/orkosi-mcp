# Setting up the Orkosi MCP server (for an agent)

Read this when a person asks you to add Orkosi to their MCP client. The server is remote: there is nothing to clone, build or run.

## What to add

A remote MCP server named `orkosi`, transport Streamable HTTP, at

```text
https://orkosi.com/api/v1/public/mcp
```

In a client that keeps its servers in a JSON file, add this entry under `mcpServers` and leave the other entries as they are:

```json
{
  "mcpServers": {
    "orkosi": {
      "url": "https://orkosi.com/api/v1/public/mcp"
    }
  }
}
```

Some clients name the field differently (`serverUrl`, `httpUrl`): use the form your client documents for a remote server. Do not wrap the address in a local command.

### In Cline

Cline needs the transport named. In `cline_mcp_settings.json` the entry is:

```json
{
  "mcpServers": {
    "orkosi": {
      "url": "https://orkosi.com/api/v1/public/mcp",
      "type": "streamableHttp"
    }
  }
}
```

Without `"type": "streamableHttp"` Cline reads an entry that has only a `url` as the older SSE transport and opens it with a GET. This server answers POST only: once signed in, that GET is refused with `405` and no tool is listed.

## Signing in

The server uses OAuth 2.1 with dynamic client registration. The first call answers `401` and the client opens the Orkosi sign-in in the person's browser; they sign in (or create a free account there) and choose **Approve**. You have nothing to configure for this.

Only when the client cannot do OAuth: the person creates an API key in the Orkosi app under **Integrations, API** and stores it themselves as the header `Authorization: Bearer <key>` in the client's settings. Never ask them to paste the key into the conversation and never write it into a file of the project.

## Checking that it works

1. List the tools of the `orkosi` server. `orkosi_whoami` must be among them.
2. Call `orkosi_whoami`. It answers the workspace, the plan and the credit balance.
3. Tell the person it is connected and what they can ask for: "list my Orkosi products", "audit my website for search", "draft a post for my Facebook page".

## When it does not work

- `405` after the sign-in: the client opened the address as an SSE stream. Name the transport as Streamable HTTP (in Cline, the entry above).
- `401` after the sign-in: the approval was not finished. Start the sign-in again from the client's MCP settings.
- The client only accepts a local command: it cannot use this server directly. Point the person to https://orkosi.com/docs/ai-agents.
- Anything else: https://orkosi.com/support.
