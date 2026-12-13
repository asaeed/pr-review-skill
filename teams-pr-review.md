---
name: teams-pr-review
description: Find PR review requests sent to the user in Microsoft Teams chats, let them pick one, then run /pr-review on it. Use when the user asks to check Teams for PRs to review, or types /teams-pr-review with optional guidance (a person, chat, repo or time window).
---

# Teams PR Review

Find GitHub PR links people posted to the user in Teams, drop the ones already handled, show what's left, and hand the pick to `/pr-review`.

Needs the claude.ai Microsoft 365 connector (`mcp__claude_ai_Microsoft_365__*` tools) and a logged-in `gh` CLI. If the connector's tools are missing, stop and say so.

## Inputs

Optional free-text guidance. Map it like this:

- **A person** ("from Dana") → `sender` filter on the search.
- **A chat or thread** ("the platform chat", "the release thread") → find the chat (Step 1b) and read only that chat.
- **A repo** ("billing-api") → keep only PRs in matching repos.
- **A time window** ("today", "past 24 hours", "this week") → `afterDateTime`. Default: `3 days ago`.
- **A PR URL or number** → skip everything and invoke `/pr-review` with it.

## MCP hygiene

One Microsoft 365 call at a time, never a parallel batch. If a call produces nothing for ~2 minutes, stop, say the Microsoft 365 connector stalled, and offer a retry.

## Step 1 — Collect candidate messages

Call `mcp__claude_ai_Microsoft_365__get_me` once to learn the user's own name and email.

**1a. Default (no chat named):** `mcp__claude_ai_Microsoft_365__chat_message_search` with

```
query: "github.com" AND "pull"
afterDateTime: <window, default "3 days ago">
sender: <person, if given>
limit: 25, offset: 0
```

Follow `nextOffset` up to 4 pages (100 messages). Stop earlier once results fall outside the window.

**1b. Chat named:** `mcp__claude_ai_Microsoft_365__teams_list_chats` and match the guidance against `topic` and member names. If more than one chat matches, list them and ask which. Then `mcp__claude_ai_Microsoft_365__read_resource` on `teams:///chats/<url-encoded chatId>/messages` (one page of 50 is enough unless the window needs older) and keep messages containing `github.com/.../pull/`.

## Step 2 — Extract PRs

- Skip messages the user sent (`from.email` matches `get_me`); those are their own asks to others.
- Pull every `https://github.com/<org>/<repo>/pull/<n>` from the text. Search `summary` fields are snippets and get cut off mid-URL (ends in `...` or a partial path): for those, `read_resource` the message `uri` to get the full body. A reply that quotes an earlier request only carries the quote's snippet; read the quoted original instead.
- Dedupe by URL, keeping the newest request for each (requester, time, chat).

## Step 3 — Drop what's already done

Get the user's GitHub login once: `gh api user --jq .login`. Then per PR (Bash calls can run in parallel):

```
gh pr view <url> --json number,title,author,state,isDraft,reviewDecision,latestReviews,commits 2>/dev/null | jq ...
```

Send stderr to `/dev/null` when parsing: for open PRs `gh` prints a `gh event listen` hint there that breaks `jq`. (`gh --jq` has no `--arg`; pipe to `jq` for variables.)

Drop a PR if `state` is not `OPEN`, or the user's latest review is `APPROVED` and no commit is newer than it. Keep it, marked "re-review", if the user's latest review is older than the last commit. If `gh` fails on a PR (no access, deleted), keep it and say why.

## Step 4 — Present and pick

- **None left:** say so, give the counts (messages scanned, PRs found, merged/closed, already approved by you), state the window, and offer to widen it.
- **Exactly one:** say which PR and who asked, then go straight to Step 5.
- **Several:** a numbered markdown list, newest request first, as plain inline text (not the multiple-choice popup):

  ```
  1. [org/repo#123](url) — <PR title> — asked by <name>, 2h ago — already approved by someone else (Note: "only 10% traffic")
  2. ...
  ```

  Include a few words of the requester's note when it adds context (urgency, "needs approval", "quick one"). Ask which to review; accept numbers, ranges or "all".

## Step 5 — Review

Invoke the `pr-review` skill with the chosen PR URL. For several picks, run them one after another, finishing each review (including the user's selection and posting) before starting the next.

## Common mistakes

- **Trusting truncated snippets.** Search summaries cut URLs off; read the full message before saying a PR number.
- **Listing merged or already-approved PRs.** Always check `gh`; requests often get approved by a teammate before the user looks.
- **Firing Microsoft 365 calls in parallel.** One at a time; a hidden permission prompt can block a batch.
