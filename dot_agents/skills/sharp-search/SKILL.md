---
name: sharp-search
description: Recover and report when the sharp-search MCP server fails. Use when the sharp-search tools are missing from the session or return a connection or startup error, when the container runtime behind them is down, or when a sharp-search fallback fetch fails.
---

# sharp-search

The sharp-search MCP server runs as a container that the harness starts once per session (`docker run -i --rm … ghcr.io/belluxx/sharp-search-mcp`). Every failure underneath it looks the same from inside the session: the tools are missing, or they error. Your job is to tell those failures apart, offer the user the one fix that applies, and keep working with the built-in fetch and search in the meantime.

Tool names, the reconnect step, and the MCP config file differ by harness. Translate each with `~/.agents/harness-notes.md`.

## Step 1 — Diagnose

Run these in order and stop at the first that fails:

1. `command -v docker` (or `command -v podman`). Neither found → **not installed**.
2. `docker info`. Fails → **runtime stopped**.
3. `docker context show`, then `docker context inspect` for its endpoint. The context name and endpoint identify the runtime for Step 2.
4. All three pass but the tools are still missing or erroring → **server down** while the runtime is up.

**Done when** the failure has exactly one of those four labels and, for **runtime stopped**, a named runtime or `unknown`.

## Step 2 — Recover

- **Not installed**: report it and stop there. Installing a runtime is the user's call.
- **Runtime stopped**: look up the runtime in [references/runtimes.md](references/runtimes.md). Offer its start command and run it only on the user's yes, never with sudo. Where the table says the user runs it, or the runtime is `unknown`, hand the user the command, or the context name and endpoint, and let them act.
- **Server down**: no command to run.

In the last two cases, once the runtime is up, tell the user to reconnect the MCP server. You can't reconnect it yourself, and the tools appear only after the harness does.

**Stale image**: three sharp-search `fetch` failures in a row, each on a different domain, suggest an outdated image. Offer `docker pull <image>` followed by a reconnect, once per session. Read `<image>` from the last argument of the server's command in the harness's MCP config.

**Done when** the user has the one command or step that applies, nothing has run without their yes, and the task continues on the built-in tools.

## Step 3 — Report

The user should always know what you read and what you couldn't.

- **Happy path**: silent. A listed domain fetched through sharp-search gets no message.
- **Fallback worked**: one line in the reply, `↪ <domain> blocked the built-in fetch, read it through sharp-search`.
- **Interstitials**: a page whose body is a bot check ("Click the button below to continue shopping", "verify you are human") counts as a failed fetch even when it comes back with an ok status. Amazon does this to sharp-search. Count it toward the stale-image streak too.
- **Fallback failed**: say plainly which page went unread and what the answer rests on instead.
- **Outage**: one notice per session, naming the failure label, the command, and the reconnect step. Later blocked pages don't repeat it. They go in a short **still blocked** list at the end of the reply, so the user can ask again once the server is back.
- **Suggestions**: gather them into one block at the end of the reply. That covers a domain to add to the `sharp-search domains:` line in `~/.agents/AGENTS.md`, the stale-image pull, and hitting the three-search cap. A suggestion interrupts mid-task only when the task can't go on without it. The user edits the rule. You propose the line.

**Done when** every page the task needed is either read, listed as still blocked, or named as unread with what replaced it.

Why sharp-search reads pages the built-in fetch can't, with measured results: `~/.agents/notes/sharp-search.md`.
