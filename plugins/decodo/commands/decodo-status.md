---
name: decodo-status
description: Report which Decodo surfaces are live in this session — MCP tools, CLI version and auth — without scraping anything.
---

# Decodo status

Diagnose, do not fix. Report what is true, then name the single next step if something is off.

## MCP lane

Check your own tool list for Decodo tools. Report:

- **Tools present?** yes / no
- **Which ones.** The server serves a fixed set of 8 and takes no configuration, so report it as
  a count against that list:
  - `scrape_as_markdown`, `screenshot`, `map`, `search`
  - `crawl_start`, `crawl_status`, `crawl_results`, `crawl_cancel`

  Fewer than 8 means a partial load, not a setting. There is no Amazon, Walmart, Target,
  TikTok, YouTube, `google_search` or `google_ai_mode` tool — those are CLI-only, and their
  absence is never a fault to report.

- **Which credential.** A basic auth token runs `scrape_as_markdown` and `screenshot`, but
  `search`, `map` and the four `crawl_*` tools reject it with `This tool needs a Decodo API
  key; Basic authentication tokens cannot use the Web Data API.` So "8/8 tools present" on a
  basic token still means half of them fail on first use. If the CLI lane reports `token:`
  rather than `api key:`, assume the MCP lane has the same credential and say so.

Do not call a tool just to test it — that bills a request. Presence in the tool list is the
check.

**Connected does not mean authenticated.** The server accepts `initialize` and `tools/list` with
any `Authorization` header, valid or not, so Cursor shows the server connected with its full tool
list even when the token is wrong or missing entirely. If `DECODO_AUTH_TOKEN` is unset, the
header is sent as the literal `${DECODO_AUTH_TOKEN}` and the connection still succeeds — then
every tool call fails with:

```
Scraper API request failed (401): Authentication failed.
```

So report the MCP lane as "connected — token unverified", and if the user has seen that 401,
treat it as an unset or wrong `DECODO_AUTH_TOKEN`, not as a Decodo outage. Verified Nov 2026.

## CLI lane

The `npx` branch downloads the package from npm. If `decodo` is not on `PATH`, ask the user
before running it; if they decline, report the CLI as "not installed".

```bash
if command -v decodo >/dev/null 2>&1; then
  decodo --version 2>&1; decodo whoami 2>&1
else
  npx -y @decodo/cli@3 --version 2>&1; npx -y @decodo/cli@3 whoami 2>&1
fi
```

Report version and auth source. Two things to state plainly rather than paper over:

- **`whoami` does not validate.** It reads local config, makes no network call, and exits 0 on a
  token the API would reject. Report it as "a token is configured", never as "authenticated".
- **Version below 1.0.0** → flag it. 0.x stored config in a different directory and has no
  migration, so an upgrade looks like lost auth.
- **Version below 2.0.0** → flag it. It has no `map` or `crawl`, and its `search` flags differ
  from the skill's; `npm install -g @decodo/cli@3` or `npx -y @decodo/cli@3` gets a supported
  version.

Exit 3 means no usable credential (`No API key or auth token found.`) or a rejected one
(`Invalid credentials` for an API key, `Incorrect username or password` for a basic auth token).

## Report

Give the user a short table — surface, state, next step — and nothing else:

| Surface | State |
|---|---|
| MCP | 8/8 tools present, API key — token unverified |
| CLI | v3.0.0, API key configured (unvalidated) |

If both lanes are live, say so and note that plain scrape, search and map will go through MCP while
crawls and everything else go through the CLI. If neither is, point at `/decodo-setup`.

Never print, echo, or partially reveal the token, even masked output copied from `whoami`.
