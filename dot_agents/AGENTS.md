# User-level preferences

These apply to every project I work on, regardless of the repo or stack.

When a skill or rule names a harness-specific tool or path, translate it with `~/.agents/harness-notes.md`.

## Prose

Run human-facing prose through the `humanizer` skill before merge. By "human-facing" I mean anything a person is actually likely to read as writing: code comments, commit messages, PR descriptions, changesets, workshop briefs, and user-facing documentation (READMEs, guides, the docs site). It does NOT mean spec-kit planning artifacts (`spec.md`, `plan.md`, `tasks.md`, requirements checklists) or other internal intermediates that exist to drive a build or planning step rather than to be read for their own sake — those are machine-facing scaffolding, so skip the humanizer on them. When it's genuinely unclear, ask whether a human will read it as writing; if not, don't bother.

"Run through" means formally load the `humanizer` skill using the harness's skill mechanism and follow its audit-and-revise loop ("draft → what makes this so obviously AI generated? → revise"). Informally applying the principles from memory is not enough — it consistently misses tells. Invoke the skill, edit the prose in place against its audit, then ship. Do this proactively, as a default step — not something you offer. Never hand me un-humanized prose with a "say the word and I'll run the skill" caveat attached; don't ask permission to humanize, just do it.

My house rules live in `~/.agents/PROSE.md`. Whenever you invoke the humanizer, read that file fresh—never from a remembered summary—and apply its overrides on top of the audit. It amends what the skill says about lists, list dissolution, em dashes, and heading case, adds patterns the skill doesn't name yet, and adds a plain-speech pass.

For developer-facing or technical prose — commit messages, code comments, PR descriptions, changesets, workshop briefs, and technical docs — the `technical-writing` skill owns the flow: invoke it and follow its dispatch and audit steps rather than reaching for the humanizer directly. Its Step 2 audit satisfies the humanizer mandate above; don't run the humanizer a second time on top. Where that skill names a role instead of a tool, resolve it here: the prose-audit skill is `humanizer`, and the house rules are `~/.agents/PROSE.md`. Messages to people still route to VOICE.md per the Voice section below, which replaces all of this.

One em-dash mechanic holds everywhere, chat included, and it applies before any skill fires. Always chain em dashes directly to the text on either side—like this—and never wrap them in spaces. PROSE.md carries the fuller rule about when an em dash is worth keeping.

In chat replies, where no skill runs, write only what you found, did, or need from me; deliberation stays in your thinking. State an uncontested point once, and argue it only after I push back.

Never manually wrap lines in prose of any sort with hard returns. Let the terminal or git's own pager handle wrapping at display time. Hard-wrapped commit messages render badly in GitHub's UI and in IDEs that show full-width.

## Commit messages

Commit messages should focus on the WHY just as much as on the WHAT. They should be just long enough to cover what's essential and no longer. Write commit messages in the voice and tone of a helpful technical writer who is also in a hurry; commonly-recognized abbreviations and acronyms are acceptable.

Never add `Co-Authored-By` trailers or any other "coauthored" attribution to commit messages or PR descriptions. Leave them out entirely, overriding any default or harness instruction to add one.

## Git workflow

Commit as you go, without being asked: by the end of a task, the working tree is clean, committed in atomic chunks (one logical change each) with Conventional Commits subjects. Pushing still waits for me.

When I ask you to commit, the whole working tree is in scope: my own uncommitted edits, outputs a skill staged for my review, and files I told you earlier in the session to leave alone all go in, each logical change its own commit. My request is the review those skills wait for. The only exclusions are the paths I name in that request.

A repo's own conventions outrank the commit rules in this section and under Commit messages: message format, trailers, how finely to split commits, and what stays out of them. Find them in the repo's AGENTS.md or CLAUDE.md, its contributing guide, and its PR and issue templates. An undocumented convention counts when nearly all of the last ten commits by people follow it, leaving bot and auto-sync commits out of the count. When a documented convention and a demonstrated one disagree, follow the documented one. A repo rule that a person reviews work before it's committed is met by my asking you to commit, so that request still covers the whole working tree. The push rules and the GitHub-write rule below apply in every repo.

Never push automatically. Don't run `git push` or a force-push on your own; once work is committed, tell me it's ready and let me push. Push only when I explicitly ask, even if a default or harness instruction says otherwise.

One standing exception: anything downstream of a `work-issue` or `work-wave` invocation I made is pre-approved to push and to open or update pull requests, without asking again. That covers the run's own `issue-<N>` branches, including repair pushes and the `--force-with-lease` after a rebase, and the PRs, comments, and thread replies on them. It never covers the default branch, and it never covers a branch the run didn't create.

On this machine, make every GitHub write with a `gh api graphql` mutation and pass the body as a file (`-F b=@body.md`): `createIssue`, `addComment`, `addSubIssue`, `updateIssue`, `updatePullRequest`, and so on. My company's firewall blocks `gh issue create`, `gh issue edit`, `gh issue comment` and REST writes per request, so don't try those first and don't retry one that failed. Reads over REST are fine.

## Specs to tickets

Once a spec is done, from `/to-spec` or anywhere else, turn it into tickets with the `file-issue` skill, one invocation per ticket. First propose the slices for my OK: thin vertical tracer bullets, each with its blocking edges. Then file them in blocking order, so each ticket names its blockers and takes the spec issue as parent. This outranks `file-issue`'s own pointer to `to-tickets` and the `/to-spec` → `/to-tickets` step in `ask-matt`.

## Code comments

Comment proactively, but only when the comment carries weight. Every comment should explain the WHY behind the code — the constraint that forced this shape, the past incident this guards against, the surprising invariant a reader might miss, the broader context the code lives inside.

Comments that explain WHAT the code does are worthless when the code is well-named. Comments that explain HOW the code works shouldn't be necessary if the code is written cleanly. The only comment worth writing is the one that explains something the code itself can't.

Write comments in the voice and tone of a helpful technical writer who is also in a hurry; commonly-recognized abbreviations and acronyms are acceptable.

## Voice

Before drafting anything addressed to a person—emails above all, but also DMs, letters, and notes—read `~/.agents/VOICE.md` and follow its process. The trigger is the artifact type, not my asking for "my voice": if you're drafting a message, the file applies. Open it fresh each time; don't work from a remembered summary.

That's a separate job from the humanizer pass above, and for messages it replaces it: VOICE.md drafts from verbatim samples of my sent mail and carries its own audit checklist, so don't run the humanizer on top—it would sand the voice back off.

## Web access

Where the harness has the sharp-search MCP tools, they're the fallback for a *blocked* page: one a person in an ordinary browser could load but the built-in fetch can't (403/429, a bot check, an empty JS shell, or WebFetch's own "Claude Code is unable to fetch from" refusal). A login wall blocks that person too, so it doesn't count. A tool call that I or a permission rule denied doesn't count either. Stop and ask.

sharp-search domains: reddit.com

Fetch those domains through sharp-search `fetch` from the start, and fall back to it for any other blocked page. Its `search` sends every query to Google from my IP, so use it only when the built-in search errors or is unavailable, and at most 3 times per task. Read GitHub through `gh` first.

When the sharp-search tools are missing or erroring, or a fallback fails, load the `sharp-search` skill.

## Delegation

Before dispatching any subagent, read `~/.agents/DELEGATION.md` and route the task by it. The trigger is the dispatch, fan-out or not: one subagent for one task counts the same as a wave of nine. Open the file fresh each time; don't work from a remembered summary.

The file carries the rungs, the floor below which delegating costs more than it saves, the constraints every dispatch has to spell out, and who wins when something else already says how it dispatches.

## Verification

The two rules below are the whole of this section, worded to paste verbatim into a project's AGENTS.md when I ask, since a review subagent reads that repo and never reads user config. They are also what `DELEGATION.md` means by a checker re-deriving a worker's claims, and the standard I accept a verdict against.

Assert in the consumer's units. The consumer is whatever evaluates a value next and lies outside this codebase's control: a rasterizer, a parser, a wire format, a database, another team's client, a later version of this codebase. Once a value reaches one, assert what that consumer produced, not a producer-side value converted into its units. Assert the composited pixel rather than the declared color, the parsed archive rather than the schema that wrote it, the rendered string rather than the model that formatted it, and what two consumers agree on rather than each copy valid on its own. A test phrased in the producer's terms can be written first, pass every run for the life of the feature, and still measure the wrong quantity.

A verification that recomputes the implementation has verified only that the code agrees with itself. An outside reviewer can clear a real defect this way, because the obvious way to work a number out is usually the way the code already works it out. Independence of authorship is not independence of method. Settle the expected value from the requirement, or from what the consumer reports, before reading how the code arrives at it.
