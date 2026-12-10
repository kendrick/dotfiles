# WebFetch vs sharp-search fetch, 12 URLs

- Date: 2026-12-09
- sharp-search image: ghcr.io/belluxx/sharp-search-mcp, version 1.2.1
- Method: each URL fetched once per tool. WebFetch used the prompt "Return the page's main content verbatim-ish: title, and the first 10 items/paragraphs." sharp-search `fetch` used offset 0 (first chunk only). Seconds come from `python3 -c 'import time;print(time.time())'` run in Bash between calls, so they include tool-call and harness overhead, not pure network time. Each timestamp doubles as the next call's start, run sequentially, except WF row 2 (r/docker), whose start Bash call was issued in parallel with the WebFetch, so its figure is approximate. `mcp__sharp-search__search` was not used. No URLs were swapped.
- WebFetch returns a small model's answer, not raw text, so completeness is judged by page-specific facts present. Scale: full / partial / none.

| URL | category | WebFetch outcome | WF s | WF completeness | sharp-search outcome | SS s | SS completeness | evidence |
|---|---|---|---|---|---|---|---|---|
| reddit.com/r/ClaudeAI/ | Reddit | error: "Claude Code is unable to fetch from www.reddit.com" | 3.6 | none | ok | 5.5 | full | SS: "Introducing Claude Sonnet 5.5, the second model in the Claude 5.5 family" |
| reddit.com/r/docker/ | Reddit | error: "Claude Code is unable to fetch from www.reddit.com" | ~1.8 | none | ok | 4.5 | full | SS: "What are your thoughts on docker sbx?" |
| reddit.com/r/selfhosted/top/?t=year | Reddit | error: "Claude Code is unable to fetch from www.reddit.com" | 3.6 | none | ok | 4.7 | partial | SS: only 1-2 organic posts plus very long Huntarr post body, then truncated; top-year sort is not obviously honored (first item "self-hosting everything") |
| old.reddit.com/r/programming/ | Reddit | error: "Claude Code is unable to fetch from old.reddit.com" | 3.2 | none | ok | 4.7 | full | SS: "VS Code finally supports SHA-256 git repositories" with 25 listed posts |
| amazon.com/dp/B08N5WRWNW | Amazon | blocked: "The server returned HTTP 503 Service Unavailable." | 3.9 | none | error: "could not load the page: HTTP 404" | 4.4 | none | no product content from either tool |
| amazon.com/dp/B07FZ8S74R | Amazon | blocked: "The server returned HTTP 503 Service Unavailable." | 3.2 | none | blocked: returned a bot-check interstitial, ok status | 3.9 | none | SS: "Click the button below to continue shopping" |
| amazon.com/dp/1593279280 | Amazon | blocked: "The server returned HTTP 503 Service Unavailable." | 4.2 | none | blocked: same interstitial, ok status | 3.4 | none | SS: "Click the button below to continue shopping" |
| docs.docker.com/desktop/ | Docs | ok | 9.0 | full | ok | 3.7 | full | WF: "easy-to-install app for Mac, Linux, and Windows"; SS: "## Key features" plus "Products inside Docker Desktop" |
| docs.orbstack.dev/ | Docs | ok | 9.1 | full | ok | 4.9 | full | WF: "starts in about two seconds ... native Swift app"; SS: "# What is OrbStack?" with link list |
| medium.com/tag/programming | Hard | blocked: "The server returned HTTP 403 Forbidden." | 3.7 | none | ok | 4.2 | partial | SS: topic taxonomy ("Algorithms and Theory", "Go Programming"), no article titles or authors |
| zillow.com/homes/Seattle,-WA_rb/ | Hard | blocked: "The server returned HTTP 403 Forbidden." | 3.7 | none | ok | 5.1 | full | SS: "2,271 results", "$679,950 3 bds 2 ba 1,540 sqft", addresses |
| indeed.com/q-software-engineer-jobs.html | Hard | blocked: "The server returned HTTP 403 Forbidden." | 4.0 | none | blocked: "could not load the page: HTTP 403" | 4.6 | none | no job listings from either tool |

## Totals

| metric | WebFetch | sharp-search |
|---|---|---|
| ok outcomes (returned page content, incl. bot-check pages as not ok) | 2 / 12 | 8 / 12 |
| status ok but content was a bot-check page (counted as blocked, not ok) | 0 | 2 (Amazon) |
| full completeness | 2 / 12 | 6 / 12 |
| partial completeness | 0 | 2 |
| none | 10 | 4 |
| median seconds | 3.7 | 4.6 |

Seconds, WF: 3.6, 1.8, 3.6, 3.2, 3.9, 3.2, 4.2, 9.0, 9.1, 3.7, 3.7, 4.0. SS: 5.5, 4.5, 4.7, 4.7, 4.4, 3.9, 3.4, 3.7, 4.9, 4.2, 5.1, 4.6. WebFetch failures returned in about 3-4s; its two successes took about 9s (extra model pass). sharp-search was steady at 3.4-5.5s.

## Observations

- WebFetch refuses Reddit outright, on both www and old subdomains, with a client-side message ("Claude Code is unable to fetch from ..."), not a remote HTTP status.
- WebFetch got 503 from all three Amazon URLs and 403 from Medium, Zillow, and Indeed. Its success was limited to the two docs sites.
- sharp-search read all four Reddit pages, including old.reddit.com, and Zillow search results (prices, beds/baths, addresses). Pages include ad blocks and run to long post bodies inline.
- sharp-search on Amazon: B08N5WRWNW returned HTTP 404 (listing may be removed or geo/bot dependent; WebFetch only saw 503, so it was not a confirmed 404 on both and the URL was kept). The other two returned a "Click the button below to continue shopping" bot-check page as a normal result, which a caller could mistake for success.
- sharp-search on Indeed: HTTP 403, same as WebFetch. Neither tool got listings.
- sharp-search on Medium returned a page shell with a topic taxonomy and the line "Explore recommended reads, summarized by AI", but no articles; scored partial.
- The Reddit r/selfhosted top/year URL returned a page whose first organic item was a meta post followed by a very long post body, so the first chunk gives only a few items; judged partial.
- Both docs sites came back clean from both tools. sharp-search returned raw Markdown with links; WebFetch returned a summarized list.
- Caveat: one run per URL per tool, so timings and bot-detection results are single samples.
