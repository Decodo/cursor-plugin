# Decodo MCP setup (per client)

**In Cursor, this plugin already ships the server** — `mcp.json` declares it at
`https://mcp.decodo.com/ai` (a fixed 8 tools, nothing to configure), and it reads the
`DECODO_AUTH_TOKEN` plugin variable (Settings → Plugins → Decodo) or the environment variable of
the same name. Nothing below is needed there; use this file for **other clients**.

**Two endpoints, two surfaces.** `https://mcp.decodo.com/ai` serves a fixed 8 tools (scrape,
screenshot, map, search and the four crawl tools) and ignores any `toolsets` parameter — that
is what this plugin ships, so Cursor users never see Amazon, YouTube or SERP tools.
`https://mcp.decodo.com/mcp`, used everywhere below, is the wider toolset-scoped endpoint with
five toolsets. Other clients can point at either; pick `/mcp` if you want the dedicated targets
as tool calls, `/ai` if you want a small tool list.

Use this when the host has **no shell** (Claude Desktop, claude.ai) or when you prefer tool-call
native scraping over the CLI. Decodo's MCP server is hosted at `https://mcp.decodo.com/mcp` and
authenticates with the same credential used everywhere else: a Web Data API **key**
(`Authorization: Bearer <api_key>`) or, on older plans, a **basic auth token**
(`Authorization: Basic <basic_auth_token>`). Get one at <https://dashboard.decodo.com/web-data/playground>
(free tier: up to 10K requests, no card). `search`, `map` and the crawl tools need an API key;
a basic auth token is rejected on those.

Put the credential into the client's config yourself. Do not paste it into an agent chat.

## Hosted server — generic config

Most MCP clients accept a remote server by URL + headers. Add:

```json
{
  "mcpServers": {
    "Decodo": {
      "url": "https://mcp.decodo.com/mcp",
      "headers": { "Authorization": "Bearer <api_key>" }
    }
  }
}
```

### Toolsets (optional, recommended)

Tools are grouped into five toolsets: `web` (scraping, screenshots, map and crawl), `search`
(web and SERP search), `ecommerce`, `social_media` and `ai`. The hosted server hides some
tools, so the tool list your client shows is the source of truth; don't assume a tool exists
because the npm package or its README lists it. Enabling only what you need keeps tool
selection clean and the agent faster. On the hosted URL, scope with a query param:

```
https://mcp.decodo.com/mcp?toolsets=web,search
```

## Per-client steps

### Claude Code (CLI clients)

If a shell is available, prefer the `decodo` CLI (see the main skill). If you specifically want
MCP in Claude Code:

```bash
claude mcp add --transport http Decodo https://mcp.decodo.com/mcp \
  --header "Authorization: Bearer <api_key>"
```

### Claude Desktop

1. Settings → Developer → Edit Config (`claude_desktop_config.json`).
2. Add the local (npx) server — Claude Desktop runs it as a subprocess:

   ```json
   {
     "mcpServers": {
       "Decodo": {
         "command": "npx",
         "args": ["-y", "@decodo/mcp-server"],
         "env": {
           "SCRAPER_API_TOKEN": "<api_key>",
           "TOOLSETS": "web,ai"
         }
       }
     }
   }
   ```
3. Save and restart Claude Desktop.

### Cursor

1. Settings → MCP → **Add a new global MCP server** (opens `mcp.json`).
2. Paste the hosted generic config above.
3. Save — look for a green status indicator next to **Decodo**.

One-click install deeplink is also on the [MCP server README](https://github.com/Decodo/mcp-server).

### Windsurf

1. Settings → Windsurf Settings → Cascade → **Add custom server +** (opens `mcp_config.json`).
2. Paste the hosted generic config above.
3. Save and restart Windsurf.

## Self-host / local

Run the server yourself instead of using the hosted endpoint:

```bash
npx -y @decodo/mcp-server          # quick, with your API key or basic auth token in SCRAPER_API_TOKEN
```

Or clone and build from <https://github.com/Decodo/mcp-server> and point your client at
`build/index.js` via the `command`/`args` form.

## Verify

Check the credential with the free probe, not a real scrape. In the client, prompt:

> "Scrape https://does-not-exist.decodo.com with Decodo and show me the exact error"

The API checks the credential first, the scrape of that URL always fails, and it is not billed.

- `Scraper API request failed (400): Request processing failed`: wired up, credential accepted.
- `Authentication failed.`, or the server refusing the connection with a 401: the API key or
  token is wrong or missing. Recheck it in the dashboard.
- A rate limit, timeout, `network error` or 5xx error: no verdict. Try again later.
