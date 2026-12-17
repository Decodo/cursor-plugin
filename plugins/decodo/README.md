# Decodo for Cursor

Give Cursor's agent real web access. Decodo handles JavaScript rendering, anti-bot and CAPTCHA,
proxy rotation, and geo-targeting across 125M+ IPs in 195+ locations — so the agent gets clean
data instead of a 403.

## What this plugin adds

| Component | What it does |
| --- | --- |
| `decodo` skill | Teaches the agent when to reach for Decodo, which target to pick, and how to handle output |
| MCP server | Hosted Decodo tools the agent can call directly — no install, no shell |
| `/decodo-setup`, `/decodo-status` | Get an API key or token in place; see which surfaces are live |
| recovery rule | Recovers from failures on either surface (an MCP auth failure, or CLI install/`PATH`/auth errors) without you debugging them |

## Two surfaces, one credential

| | MCP server | `decodo` CLI |
| --- | --- | --- |
| Install | none | none (`npx`) or `npm install -g @decodo/cli@3`; Node 22+ |
| Needs a shell | no | yes |
| Coverage | 8 fixed tools: scrape, search, map, crawl, screenshot | every target, always |
| Best for | plain scrape, search and map | crawls, retail, social, screenshots to file, batches, `jq` |

Both ship enabled. The skill routes plain scrape, search and map through MCP and everything else
through the CLI, so you don't have to think about it. Crawls go through the CLI when a shell is
available, because it writes pages to a file instead of into the agent's context.

The MCP server exposes a fixed set of 8 tools — `scrape_as_markdown`, `screenshot`, `map`,
`search`, and the four `crawl_*` tools. There is nothing to configure and no way to widen it.
Dedicated targets (Amazon, Walmart, Target, TikTok, YouTube, SERP templates) are CLI-only, which
keeps the tool list small — every tool costs context in every request.

## Setup

**1. Get an API key.** Grab a Web Data API key from the
[Decodo Playground](https://dashboard.decodo.com/web-data/playground). A free account includes up to
10,000 requests, no card required.

**2. Set `DECODO_AUTH_TOKEN`.** Cursor prompts for it when you install the plugin, or set it
later under Settings → Plugins → Decodo. That covers the MCP server. The same key works for the
CLI, but the CLI stores it separately: run this in your own terminal and paste the key at the
hidden prompt (needs Node 22 or newer):

```bash
npx @decodo/cli@3 setup   # saved to ~/.config/decodo
```

An exported `DECODO_AUTH_TOKEN` also works and takes precedence. The agent never asks for the key in chat and never runs these for you.

The value can be a Web Data API key or, on older plans, a basic auth token. Search, map and crawl
need an API key; a basic token works for everything else. The plugin's MCP header
is `Bearer ${DECODO_AUTH_TOKEN}` either way: the hosted server detects the credential type from the
value, not from the header scheme.

Or just run `/decodo-setup` and let the agent walk you through it.

That's it. **No install step** — MCP is hosted, and the CLI runs via `npx -y @decodo/cli@3` on
demand, after the agent asks.

For a persistent `decodo` command in your own terminal:

```bash
npm install -g @decodo/cli@3   # any platform with Node 22+
```

Check the install with `decodo --version`. `decodo whoami` shows the credential the CLI will
use.

## What it supports

**Any URL**, returned as clean markdown — including pages that need JavaScript to render, are
geo-restricted, rate-limited, or sitting behind anti-bot protection. Requests can be
geo-targeted by country.

**Dedicated targets** for major search engines, retailers, social platforms, and AI tools —
including Google, Bing, Amazon, Walmart, Target, YouTube, and TikTok — return parsed,
structured JSON instead of raw HTML. That is both more reliable and far cheaper on context than
parsing a page yourself.

Targets are generated from the Decodo API schema at runtime, so new ones become available
without updating this plugin. To see what's currently available:

```bash
decodo targets                  # every target, grouped by category
decodo amazon-product --help    # exact flags for a given target
```

The skill instructs the agent to check `decodo targets` and prefer a dedicated target over a
generic scrape whenever one exists.

## Try it

Ask the agent, in plain language. These run on the MCP server alone. Search and map need an API
key; a basic auth token is rejected for them:

- "What are the top 5 Google results for *web scraping api*?"
- "Scrape decodo.com and summarise what they sell."
- "Map help.decodo.com, find the Web Data API scrape quick start and summarise it."

This one needs the `decodo` CLI, because dedicated targets are not MCP tools:

- "Get the price and rating for Amazon ASIN B09H74FXNW."

Scrapes, searches, maps and crawled pages are billed. Before a crawl the agent confirms scope
and page limit, unless your request already gives them. `/decodo-setup` checks the key with a
probe that is not billed.

## Output

Markdown for pages, parsed JSON for targets that support `--parse`, and NDJSON for streaming
into `jq`. The skill instructs the agent to select only the fields it needs, so large pages
don't flood your context.

## Troubleshooting

Run `/decodo-status` first — it reports which surfaces are actually live. Authentication and
install problems are handled by the bundled recovery rule, so ask the agent and it will work
through them. Common cases:

| Symptom | Cause |
| --- | --- |
| The Decodo MCP server shows an auth error or a sign-in prompt, and no tools | `DECODO_AUTH_TOKEN` is unset or wrong. The server rejects it at connect. Set it under Settings → Plugins → Decodo, then reload the window |
| A tool call returns `Scraper API request failed (401): Authentication failed.` | The same cause. The server lets a request through when it cannot verify the credential, so the call is where it fails |
| No Decodo tools, no server error and no sign-in prompt | The window needs reloading, or the plugin didn't load |
| MCP works, but there is no Amazon/YouTube tool | There never is — the MCP server is scrape/search/map/crawl/screenshot only. Dedicated targets go through the CLI |
| `No API key or auth token found.` after upgrading from CLI 0.x | Config location changed; the rule migrates it |
| `EACCES` on `npm install -g` | Use `npx -y @decodo/cli@3`, which needs no global install. The rule can also move the npm prefix to a user-owned directory, after asking (not with nvm) |
| Old version after upgrading | Two installs on `PATH`; `where decodo` to find both |

`decodo whoami` shows the credential the CLI will use (an exported `DECODO_AUTH_TOKEN` wins over
the saved one) and makes no network call: it exits 0 on a token the API would reject, so treat
it as "a token is configured", not "authentication works".

## Links

- CLI: [Decodo/cli](https://github.com/Decodo/cli) · [`@decodo/cli`](https://www.npmjs.com/package/@decodo/cli)
- MCP server: [Decodo/mcp-server](https://github.com/Decodo/mcp-server) · hosted at `https://mcp.decodo.com/ai`
- Docs: [help.decodo.com](https://help.decodo.com)

## License

MIT
