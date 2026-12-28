---
name: decodo-status
description: Report which Decodo surfaces are live in this session (MCP tools, CLI version and auth) without scraping anything. Don't use for scraping, setup, or non-Decodo checks.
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
  basic token still means 6 of the 8 fail on first use. You cannot see which credential the
  MCP lane holds, and the CLI's is stored separately, so do not infer it from `whoami`: report
  it as unknown. The one signal is that error: if `search`, `map` or a `crawl_*` tool has
  already failed with it in this session, the MCP lane has a basic token.

Do not call a tool just to test it: that is /decodo-setup's job, and it uses the free probe.
Presence in the tool list is the check.

**The Decodo server shows an auth error or a sign-in prompt and no tools** means an unset or
wrong `DECODO_AUTH_TOKEN`. The server verifies the credential when a client connects and answers
401 to a wrong token, or to the literal `${DECODO_AUTH_TOKEN}` that goes out when the variable
is unset. No tools, no server error and no sign-in prompt means the plugin did not load or the
window needs reloading.

**Listed tools are not proof of auth.** When the server cannot verify the credential it lets the
request through, and it caches an accepted result for a few minutes, so a tool call can still
fail with:

```
Scraper API request failed (401): Authentication failed.
```

So report listed tools as "connected, token not tested by a call", and if the user has seen
`Authentication failed.`, treat it as an unset or wrong `DECODO_AUTH_TOKEN`, not as a Decodo
outage.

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
| MCP | 8/8 tools present, credential type unknown, not tested by a call |
| CLI | v3.0.0, API key configured (unvalidated) |

If both lanes are live, say so and note that plain scrape, search and map will go through MCP while
crawls and everything else go through the CLI. If neither is, point at `/decodo-setup`.

Never print, echo, or partially reveal the token, even masked output copied from `whoami`.
