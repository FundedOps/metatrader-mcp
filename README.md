# FundedOps MetaTrader MCP Server

The FundedOps MetaTrader MCP server is a hosted Model Context Protocol server that lets an AI app read, trade and manage your MT4 and MT5 accounts through one URL and an API key, with no MetaTrader app or Windows machine to run yourself. FundedOps runs the server and the connection to your broker. Your AI app can run on Mac, Linux or Windows.

It works with Claude Code, Cursor, VS Code, the OpenAI Responses API and the Anthropic Messages API, and with other apps that connect to a remote MCP server with an API key in a header.

This repository holds no server code, because the server is hosted by FundedOps. It holds this README, the `server.json` published to the official MCP Registry, the LobeHub manifest `lhm.plugin.json` and the licence.

## Endpoint

```
https://api.fundedops.com/v1/mcp
```

The server speaks MCP over Streamable HTTP, so every request is a `POST`. Its name in the official MCP Registry is `com.fundedops/metatrader`.

## Authentication

Send a FundedOps API key in the same header as the REST API:

```
Authorization: Bearer fo_live_...
```

Create a key on the [API Keys](https://api.fundedops.com/keys) page. A [FundedOps Connect](https://www.fundedops.com/metatrader-oauth) app sends an access token instead: see [Connect tokens](#connect-tokens).

- A missing, invalid or expired key gets the same `401` as the REST API.
- The whole API is HTTPS only. A request over plain `http://` is refused with `403`.
- An MCP request body over 1 MiB is refused with `413`.

## Set up your AI app

Set the environment variable `FUNDEDOPS_API_KEY` to your key. The setups below read it from there, except where noted.

### Claude Code

Add this to `.mcp.json` in your project. Claude Code replaces `${FUNDEDOPS_API_KEY}` with the variable's value, so the file never holds the key:

```json
{
  "mcpServers": {
    "fundedops": {
      "type": "http",
      "url": "https://api.fundedops.com/v1/mcp",
      "headers": { "Authorization": "Bearer ${FUNDEDOPS_API_KEY}" }
    }
  }
}
```

Or run this. Your shell expands the variable, and Claude Code stores the expanded key in its own settings:

```bash
claude mcp add --transport http fundedops https://api.fundedops.com/v1/mcp --header "Authorization: Bearer $FUNDEDOPS_API_KEY"
```

### Cursor

Add this to `~/.cursor/mcp.json`, or to `.cursor/mcp.json` in a project:

```json
{
  "mcpServers": {
    "fundedops": {
      "url": "https://api.fundedops.com/v1/mcp",
      "headers": { "Authorization": "Bearer ${env:FUNDEDOPS_API_KEY}" }
    }
  }
}
```

### VS Code

Add this to `.vscode/mcp.json`. VS Code asks for the key once and stores it, so the file never holds the key:

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "fundedops-api-key",
      "description": "FundedOps API key",
      "password": true
    }
  ],
  "servers": {
    "fundedops": {
      "type": "http",
      "url": "https://api.fundedops.com/v1/mcp",
      "headers": { "Authorization": "Bearer ${input:fundedops-api-key}" }
    }
  }
}
```

### OpenAI Responses API

```python
import os

from openai import OpenAI

client = OpenAI()
response = client.responses.create(
    model="gpt-5",
    tools=[
        {
            "type": "mcp",
            "server_label": "fundedops",
            "server_url": "https://api.fundedops.com/v1/mcp",
            "headers": {"Authorization": f"Bearer {os.environ['FUNDEDOPS_API_KEY']}"},
            "require_approval": {
                "never": {
                    "tool_names": ["list_accounts", "get_account", "list_positions", "get_quote"]
                }
            },
        }
    ],
    input="List my accounts and show the balance of each.",
)
print(response.output_text)
```

Only the four read tools in `tool_names` run without asking. Every other call, trading included, waits for your approval. Add more read tool names to the list as you need them, or set `require_approval` to `"always"` to confirm every call.

### Anthropic Messages API

The MCP connector is a beta feature, so the request must carry the `anthropic-beta` header. The SDK sends it for you from `betas`:

```python
import os

import anthropic

client = anthropic.Anthropic()
response = client.beta.messages.create(
    model="claude-opus-5-5",
    max_tokens=16000,
    betas=["mcp-client-2025-11-20"],
    mcp_servers=[
        {
            "type": "url",
            "url": "https://api.fundedops.com/v1/mcp",
            "name": "fundedops",
            "authorization_token": os.environ["FUNDEDOPS_API_KEY"],
        }
    ],
    tools=[{"type": "mcp_toolset", "mcp_server_name": "fundedops"}],
    messages=[{"role": "user", "content": "List my accounts and show the balance of each."}],
)
print(response.content)
```

## Tools

Every public Data API operation is a tool. The name is the operation title in snake case: List History Positions is `list_history_positions`. The [API Reference](https://www.fundedops.com/docs/reference) lists every operation.

| Group | Tools (examples) | With a Read Only key |
|---|---|---|
| Read | `list_accounts`, `get_account`, `get_account_information`, `list_positions`, `list_history_positions`, `get_quote` | Visible |
| Trade | `place_order`, `modify_position`, `close_position` | Not visible |
| Manage accounts | `deploy_account`, `redeploy_account`, `delete_account`, `undeploy_account` | Not visible |

- A key limited to some accounts does not see the tools that refuse such keys.
- A tool call has the REST call's validation, `E_` error codes and [rate limits](https://www.fundedops.com/docs/errors). Every other request, such as listing the tools, spends one token from the same per-key limit.
- An error comes back as a tool error with the REST error body. On a `429` the result also has `retryAfterSeconds`.
- List results add `total` and `nextOffset`.
- Deploy Account and Redeploy Account state the cost in their description, before the tool runs.

## Safety

- A Read Only key sees only the read tools, so it cannot place, change or close trades or change accounts.
- You can limit a key to some of your accounts, or set it to expire after 30 days, 90 days or 1 year.
- Delete Account and Undeploy Account are marked so AI apps ask you before running them. Every other tool, trading included, runs straight away, although your AI app may still ask by its own settings.
- Trading tools require an `idempotencyKey`: your own id for the call, 1 to 64 characters of letters, digits and `_ . : -`. A call without one is refused before any request is sent. If a call times out, pass the same value again to retry it safely, so a retried call never places the same trade twice. The [Trading guide](https://www.fundedops.com/docs/trading) explains idempotency keys.
- Text in tool results is cleaned and marked as data, not instructions.
- Use a Read Only key for any AI app that reads data from other people, such as emails, web pages or chat messages. Text in that data can try to steer the AI app, and a Read Only key cannot trade or change accounts.
- Keep the key in an environment variable, not in a file you commit or a prompt.
- Your broker password is not in the config: you connect an account once with an API call or the SDK. If you ask an AI app to connect an account, its login, password and server go to that AI provider and can stay in your chat history.

## Connect tokens

A [FundedOps Connect](https://www.fundedops.com/docs/connect) app can call the MCP server with an access token instead of an API key:

- Read token: `Authorization: Bearer fo_at_...`. The app sees the read tools, on the accounts of its grant.
- Trade token: `Authorization: DPoP fo_at_...`, with a fresh DPoP proof in the `DPoP` header of every `POST`. The proof's `htm` is `POST` and its `htu` is `https://api.fundedops.com/v1/mcp`. The app sees the read tools and the seven trading tools.

The account lifecycle tools, billing and the `/v1/connect` endpoints are not tools for a Connect token. A call to a tool the token cannot use returns `Tool '...' is not available to this access token.` Requests spend from the grant's and the app's [rate limits](https://www.fundedops.com/docs/errors).

## Not offered

- Streaming over MCP. Use the [WebSocket stream](https://www.fundedops.com/docs/websockets).
- Browser-based MCP clients. An API key is a server-side secret and must not be put in a web page.
- Sign-in connectors for claude.ai and ChatGPT on the web, which need OAuth instead of an API key. ChatGPT works through the OpenAI API with the headers shown above.

## Pricing

The MCP server costs nothing extra. You pay for connected accounts, not for calls: $8 per account every 30 days from a prepaid balance, and your first account is free for 15 days. See [API Pricing](https://www.fundedops.com/pricing#data-api).

## Links

- [MetaTrader MCP server](https://www.fundedops.com/metatrader-mcp-server)
- [MCP docs](https://www.fundedops.com/docs/mcp)
- [API Reference](https://www.fundedops.com/docs/reference)
- [API Pricing](https://www.fundedops.com/pricing#data-api)
- [API Keys](https://api.fundedops.com/keys)
- [FundedOps Connect](https://www.fundedops.com/metatrader-oauth)
- [Status](https://status.fundedops.com)
- Support: support@fundedops.com

The same accounts and the same key work with the REST API, the [WebSocket stream](https://www.fundedops.com/docs/websockets), the [Python SDK](https://www.fundedops.com/docs/sdk) and the [TypeScript SDK](https://www.fundedops.com/docs/typescript-sdk).

## Licence

MIT, for the files in this repository only. See [LICENSE](LICENSE). The hosted service is covered by the [FundedOps Terms of Service](https://www.fundedops.com/terms).

MetaTrader 4 and MetaTrader 5 are trademarks of MetaQuotes Ltd. FundedOps is not affiliated with, endorsed by or sponsored by MetaQuotes. Trading involves substantial risk of loss.
