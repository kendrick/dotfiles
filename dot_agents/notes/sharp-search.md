# sharp-search vs the Built-In Web Tools

Measured on 2026-12-09 with sharp-search image 1.2.1 (`ghcr.io/belluxx/sharp-search-mcp`), Claude Code's built-in `WebFetch`, and OrbStack on macOS. The rule that uses these results is `## Web access` in `~/.agents/AGENTS.md`, and the recovery steps are in `~/.agents/skills/sharp-search/`.

## Results

Each of 12 URLs was fetched once with each tool. sharp-search returned only its first chunk.

| Category | URLs | WebFetch read it | sharp-search read it |
|---|---|---|---|
| Reddit (www and old) | 4 | 0 | 4, one only partly |
| Amazon product pages | 3 | 0 (HTTP 503) | 0 (one 404, two bot-check pages) |
| Docs sites (Docker, OrbStack) | 2 | 2 | 2 |
| Medium, Zillow, Indeed | 3 | 0 (HTTP 403) | 2 (Medium only partly), Indeed 403 |
| Total | 12 | 2 | 8, 6 of them complete |

Median time per call, overhead included: WebFetch 3.7 s, sharp-search 4.6 s. WebFetch failures came back in 3–4 s, and its two successes took about 9 s each, because a second model reads the page before answering. sharp-search stayed between 3.4 and 5.5 s.

Amazon blocks sharp-search too. Two product pages came back as "Click the button below to continue shopping" with an ok status, so a caller that checks only the status would report a success with no product on the page. The skill counts these pages as failed fetches. `amazon.com` was dropped from the `sharp-search domains:` line after three more Amazon fetches on 2026-12-10 hit the same wall: a 503 on search results and the bot-check page on two product URLs. Indeed returned 403 to both tools.

The per-URL table, with method and evidence quotes, is in `sharp-search-benchmark-2026-12-09.md` beside this file.

## Why WebFetch Fails

For Reddit, the refusal is Claude Code's own. The error is `Claude Code is unable to fetch from www.reddit.com`, with no HTTP status, on both `www.` and `old.`. Before every fetch, WebFetch sends the hostname to `api.anthropic.com` to check it against a safety blocklist ([data usage docs](https://code.claude.com/docs/en/data-usage#webfetch-domain-safety-check)). The client-side message fits that check, but the docs don't list the blocked domains, so the link is unconfirmed.

For the others, the site refuses. WebFetch sends a `User-Agent` beginning with `Claude-User` ([tools reference](https://code.claude.com/docs/en/tools-reference)), so any site that turns away AI clients can do it by name. Medium, Zillow, and Indeed answered 403, and Amazon answered 503.

Built-in `WebSearch` runs on Anthropic's search backend, not from your machine, and returns titles and URLs without fetching the pages ([tools reference](https://code.claude.com/docs/en/tools-reference#websearch-tool-behavior)).

## Why sharp-search Gets Through

From the [sharp-search README](https://github.com/Belluxx/sharp-search) and source:

- `fetch` connects with Safari's TLS fingerprint. Bot detection checks the TLS handshake, and Python or Node clients have recognizable handshakes.
- JavaScript bot challenges run offline in happy-dom, inside a Deno sandbox with no file, process, or network access.
- When a site still refuses, `fetch` retries as a Slack or iMessage link preview, a request many sites allow so their links unfurl. `--no-fallbacks` turns that off.
- `fetch` connects only to public IPs, including after redirects.

None of that helps on a site that checks more than the handshake, which is what Amazon's interstitial and Indeed's 403 suggest.

## Why sharp-search `search` Is a Last Resort

`search` sends the query to a SearXNG instance inside the container, which forwards it to Google, the other default SearXNG engines, and Yahoo, all from your IP address. The container has no rate limit and no cache (`searxng/settings.yml` sets `limiter: false`). A burst of agent queries can look like scraping and earn CAPTCHAs on your network.

So these tests didn't measure `search`. The upstream README reports 30 of 30 expected pages in the top five results for sharp-search, against 24 of 30 for Claude Code's built-in tools, with median search times of 0.92 s and 5.49 s. Those are the project's own numbers. The rule uses `search` only when the built-in search errors, and at most 3 times per task.

## Caveats

- One run per URL per tool, so each timing and each block is a single sample.
- The times include tool-call overhead, not only network time.
- Amazon `B08N5WRWNW` returned 404 to sharp-search and 503 to WebFetch, so it may simply be a removed listing.
- Only sharp-search's first chunk was read, which is why the r/selfhosted top-of-year page scored partial.
