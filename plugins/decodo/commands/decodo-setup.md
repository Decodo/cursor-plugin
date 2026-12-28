---
name: decodo-setup
description: Get Decodo working in this editor by fetching an API key (or token), then authenticating the MCP server, the CLI, or both. Don't use for scraping, search or crawl tasks, or for status checks (use /decodo-status).
argument-hint: "[mcp|cli] (optional — otherwise ask)"
---

# Set up Decodo

Get the user from nothing to a working Decodo surface. Do not run a billed scrape in this
command: step 4 checks the credential with a probe that is free.

## 1. Find out what already works

Check both lanes before asking the user which one they want:

```bash
command -v decodo >/dev/null 2>&1 && decodo whoami 2>&1
```

No output means `decodo` is not on `PATH`, which is not an auth failure. Ask the user before running `npx -y @decodo/cli@3 whoami`: it
downloads the package from npm.

And look at your own tool list for Decodo MCP tools: `scrape_as_markdown`, `screenshot`, `map`,
`search` and the four `crawl_*` tools. There are exactly 8 and nothing widens the set, so the
absence of a dedicated target like `google_search` or `amazon_product` is expected, not a fault.

Report the result as a two-line status, then continue only for the parts that are missing:

- **MCP**: tools present / absent
- **CLI**: exit 0 (a token is configured — not necessarily a valid one) / exit 3 (no token) /
  `command not found`

## 2. Get an API key or token (needed for either lane)

Both lanes use the same Web Data API key. Older plans only have a basic auth token, which works the same way except for search, map and crawl, which need an API key. Point the user at
<https://dashboard.decodo.com/web-data/playground> — a free account gives up to 10K requests with no card.

**You never handle the key.** Do not ask for it in chat and do not use one pasted there (say it
should be replaced in the dashboard). Do not put it in a command you run. Never read, `cat`,
echo, or log it, and never write it into a file. If a key is already configured somewhere, do
not extract it to reuse it elsewhere. The user enters it again themselves, in the steps below.

## 3. Authenticate the lane the user wants

If `$ARGUMENTS` names a lane, do that one. Otherwise ask which they want — and if an ask-user
tool is available (such as `AskUserQuestion`), use it:

**"How do you want to use Decodo?"**

1. **MCP server (Recommended — no install)** — tool calls, nothing to install
2. **CLI** — full target surface, needs a shell
3. **Both**

### MCP

The MCP server is declared in this plugin's `mcp.json`; it needs the token as a plugin variable.
This is a UI step you cannot do for the user — tell them:

> Cursor → Settings → Plugins → Decodo → set **DECODO_AUTH_TOKEN** to your token, then reload
> the window.

That is the only variable. The server endpoint takes no parameters and always serves the same 8
tools — `scrape_as_markdown`, `screenshot`, `map`, `search`, and the four `crawl_*` tools.
Everything else (Amazon, Walmart, Target, TikTok, YouTube, SERP templates) is CLI-only.

`DECODO_AUTH_TOKEN` in the environment also resolves, and takes precedence over the plugin
variable. That is the fallback if the Settings UI is unavailable.

Confirm by reloading and checking that Decodo tools appear in the tool list. A wrong key fails
at connect: Cursor shows an auth error on the Decodo server or offers a sign-in, and lists none
of its tools. The fix is still `DECODO_AUTH_TOKEN`.

### CLI

The user does this step in their own terminal, outside this chat. Tell them to run:

```bash
decodo setup              # hidden prompt; validates against the API, saves only on success
# without a global install:
npx @decodo/cli@3 setup
```

It saves to the CLI config, which your shell reads too. Do not run `decodo setup` yourself, with
or without `--token`, and do not `export DECODO_AUTH_TOKEN=...` in a command you run.

Not installed? `npx -y @decodo/cli@3 <command>` needs no global install. Ask the user before the
first `npx` download or install in a session. For a persistent command:

```bash
npm install -g @decodo/cli@3   # any platform with Node 22+
```

If install or `PATH` fails, follow the `install.mdc` rule in this plugin — do not improvise, and
never suggest `sudo npm install -g`.

## 4. Prove it works

`decodo whoami` exits **0** on a token the API would reject: it reads local config and makes no
network call, so it never proves auth. Listed MCP tools are not proof either: the server lets a
request through when it cannot verify the credential.

Check each lane you set up with the free credential probe, a scrape of
`https://does-not-exist.decodo.com`. The API checks the credential first, the scrape of that URL
always fails, and it is not billed. The probe needs no confirmation. Running it through `npx`
because `decodo` is not installed is a download, and that still needs the user's yes (step 3).

```bash
decodo scrape https://does-not-exist.decodo.com; echo "exit $?"
```

- Exit **4** with `Request processing failed`: the credential is accepted.
- Exit **4** with any other message: no verdict. Report the message.
- Exit **3**: the credential is missing or rejected.
- Anything else (5 rate limit, 6 timeout, 7 network or server error, 1, 2): no verdict. Try
  again later.

For MCP, call `scrape_as_markdown` with that URL.

- `Scraper API request failed (400): Request processing failed`: accepted.
- An error ending in `Authentication failed.`, or the server refusing the connection with a 401:
  rejected.
- A rate limit, timeout, `network error` or 5xx error: no verdict. Try again later.

Do not scrape a real page to test. That is a billed request and needs the user's yes first.

Then tell the user which lane is live and stop. Do not chain into the task they mentioned
earlier unless they asked you to.
