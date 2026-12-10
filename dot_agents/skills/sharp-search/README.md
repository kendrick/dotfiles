# sharp-search

Built-in web fetch tools get turned away by a lot of the web. Claude Code's WebFetch won't touch Reddit at all, and sites behind a bot check answer it with a 403 or 503, so the agent tells you the page is blocked. The [sharp-search](https://github.com/Belluxx/sharp-search) MCP server reads many of those pages, including Reddit, though not Amazon, but it runs in a Docker container, and that container has its own ways to fail. This skill covers the failures. When the server is missing or erroring, the agent works out why, offers the one fix that applies, and keeps working with the built-in tools while you decide.

## How It Fits Together

The setup has three parts:

- `~/.agents/AGENTS.md`, `## Web access`—the always-loaded rule. It defines a *blocked* page, lists the domains that go straight to sharp-search, limits sharp-search `search` to 3 calls per task, and tells the agent to load this skill when sharp-search fails.
- This skill—loaded only on failure. It sorts the failure into not installed, runtime stopped, server down, or stale image, then offers the fix and reports what the agent couldn't read.
- `~/.agents/harness-notes.md`—translates tool names, the reconnect step, and the MCP config file for Claude Code, OpenCode, and Codex.

The skill never installs anything, never runs `sudo`, and runs a start command only after you say yes. It can't reconnect the MCP server itself, so it tells you how.

The rule allows sharp-search `search` only when the built-in search fails, because sharp-search sends every query to Google and its other engines from your own IP address. `fetch` contacts only the page you asked for, so it's used freely. Benchmark results and the reasons sharp-search gets through: `~/.agents/notes/sharp-search.md`.

## Install

The skill lives at `~/.agents/skills/sharp-search/`. Codex and OpenCode both scan `~/.agents/skills`. For Claude Code, link it:

```sh
ln -s ../../.agents/skills/sharp-search ~/.claude/skills/sharp-search
```

Each harness also needs the server itself. Use `--pull=missing` so a session starts right away from the cached image, even offline:

- Claude Code: `claude mcp add -s user sharp-search -- docker run -i --rm --pull=missing ghcr.io/belluxx/sharp-search-mcp`
- Codex: `codex mcp add sharp-search -- docker run -i --rm --pull=missing ghcr.io/belluxx/sharp-search-mcp`, then add `startup_timeout_sec = 30` under `[mcp_servers.sharp-search]` in `~/.codex/config.toml`. The default timeout is 10 seconds, too short for a first run that downloads the image.
- OpenCode: add the server under `mcp.servers` in `~/.config/opencode/opencode.jsonc`, with `"type": "local"`, the same command as an array, and `"codemode": false` so the tools appear under their own names.

To keep the image current without slowing startup, Claude Code runs this `SessionStart` hook on `startup`:

```sh
(docker pull -q ghcr.io/belluxx/sharp-search-mcp >/dev/null 2>&1 &)
```

All three harnesses share the one image, so this pull updates it for all of them. A new image takes effect in the next session, or after a reconnect.

## Add a Domain

When a domain turns out to be blocked, the agent suggests it at the end of its reply. To accept, add the domain to this line in `~/.agents/AGENTS.md`:

```
sharp-search domains: reddit.com
```

Find the line with `grep -n 'sharp-search domains' ~/.agents/AGENTS.md`.

## Files

- `SKILL.md`—the agent's steps: diagnose, recover, report.
- `references/runtimes.md`—start commands for Docker Desktop, OrbStack, Colima, Rancher Desktop, Podman, a Linux daemon, and WSL2, keyed by `docker context`. Cells the vendor docs don't confirm are marked unverified.
