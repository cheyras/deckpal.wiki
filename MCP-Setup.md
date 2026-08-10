# DeckScout — Connecting an AI Assistant (MCP)

DeckScout speaks the **Model Context Protocol**, so an assistant can answer
questions about *your* collection: what you own, what a set still needs, what
a deck costs, how it has been performing. This is DeckScout's headline
feature — a multi-user MCP server authenticated by per-user personal access
tokens, so each collector connects their own assistant to their own data. The
cloud deployment serves it at `https://deckscout.io/mcp` (Streamable HTTP)
for every signed-up user; a self-host deployment runs the same server as its
own process. This page is the setup guide; see
[`DEPLOYMENT.md`](https://github.com/cheyras/deckscout/blob/main/DEPLOYMENT.md)
in the repo for the canonical copy.

---

## 1. Create a personal access token

1. Sign in at <https://deckscout.io> and open **Profile** (the avatar, top
   right).
2. Scroll to **Agent access** and press **New token**.
3. Name it after the client you are about to connect — e.g. `claude.ai` or
   `Claude on my laptop` — and press **Create token**.
4. Copy the value **immediately.** DeckScout stores only a SHA-256 hash, so
   the token is shown exactly once and can never be recovered. Alongside it
   you also get a **personal connector URL** of the form
   `https://deckscout.io/mcp/dsk_…` — copy that too; step 2 may need it.

Tokens are listed afterwards by their `dsk_…` prefix with their creation and
last-used dates, and can be revoked from the same panel at any time.

## 2. Add the connector in claude.ai

In claude.ai: **Settings → Connectors → Add custom connector**. Name it
`DeckScout`, then use whichever of these the dialog offers you.

**A · If the dialog has a "Request headers" section (preferred)**

1. Remote MCP server URL: `https://deckscout.io/mcp`
2. Open **Request headers**. Choose the header name `authorization` and set
   the value to `Bearer <your token>` — the word `Bearer`, one space, then
   the token. Mark it **Required**.
3. Click **Add**.

Request headers are a beta Anthropic is still rolling out to accounts, so
the section may not be there. If it isn't, use B.

**B · If there is no header field — use your personal connector URL**

1. Remote MCP server URL: paste `https://deckscout.io/mcp/dsk_…` (the
   personal connector URL from step 1).
2. Add no headers. Click **Add**.

That URL *contains* your token, so treat the whole string like a password:
don't paste it into a screenshot, a shared doc, or a bug report. It is
revocable and scoped to exactly one user — revoking the token kills the URL.
The token is in the URL **path**, never a query parameter (the MCP
authorization spec forbids credentials in the query string).

## 3. Check that it works

Start a new chat, enable DeckScout in the tools menu, and ask:

> what is my collection worth, and which set am I closest to finishing?

You should get your own numbers back. The token's **Last used** date in
Profile → Agent access updates within a minute.

## 4. Claude Code instead (optional)

```bash
claude mcp add --transport http deckscout https://deckscout.io/mcp \
  --header "Authorization: Bearer <your token>"
```

`claude mcp list` should then print:

```
deckscout: https://deckscout.io/mcp (HTTP) - ✔ Connected
```

Remove it with `claude mcp remove deckscout`. Claude Code takes arbitrary
headers at add time, so option A always works there.

## 5. If it doesn't connect

- Use `https://deckscout.io` **exactly** — not `www.deckscout.io`. The `www`
  host 308-redirects to the apex, and a redirect to a different host
  silently drops the `Authorization` header.
- *"Couldn't reach the MCP server"* or an authorization failure almost
  always means the token is missing, truncated, or revoked. A token cannot
  be shown twice, so a partial copy is unrecoverable — create a fresh one
  and re-paste.
- In option A, include the word `Bearer` and one space before the token.
  claude.ai sends the header value exactly as typed and adds no scheme of
  its own.
- There is no OAuth flow. The endpoint answers `401` **without** a
  `WWW-Authenticate` header on purpose, so no client tries to start one.

## 6. Revoking

**Profile → Agent access → Revoke.** It takes effect immediately, on every
client. The row stays in the list, struck through and marked *Revoked*, so
you can see it happened. Then delete the connector in claude.ai or give it a
new token.

## Any other MCP client

Point it at `https://deckscout.io/mcp` over **Streamable HTTP** with an
`Authorization: Bearer <token>` header, or at
`https://deckscout.io/mcp/<token>` with no header at all.

## What the token grants

The token acts as **you**, limited to your own data. Whoever holds it can
read and change your collection, lists, decks and battle logs — the same
things you can do while signed in — and nothing else: every query it makes
runs inside your row-level-security context, so it cannot see another
user's rows. It cannot change your password, and it cannot create or revoke
tokens (that needs a real browser session). Treat it like a password, and
revoke it the moment a client no longer needs it.

## Tools

21 tools: `health`, `collection_summary`, `collection_log`,
`collection_value`, `search_cards`, `get_card`, `set_progress`, `decks`,
`save_deck`, `delete_deck`, `deck_strategy`, `add_battle_log`,
`battle_logs`, `deck_history`, `edit_battle_log`, `delete_battle_log`,
`lists`, `edit_list`, `delete_list`, `log_cards`, `set_cart`. See
`apps/mcp/SPEC.md` in the repo for the full contract.

## Self-host

The MCP server is a separate long-lived process (`apps/mcp`), not part of
the API. It binds `127.0.0.1:3704` and is gated by a single shared secret
rather than per-user tokens, because a self-host deployment has one user:

```bash
pnpm --filter deckscout-mcp build
ROTOM_MCP_KEY=$(openssl rand -hex 32) node apps/mcp/dist/index.js
```

| Variable | Meaning |
|---|---|
| `ROTOM_MCP_KEY` | Shared secret required in the `x-brain-key` header. Startup fails without it. |
| `MCP_ALLOWED_HOSTS` | Comma-separated `Host` allowlist (DNS-rebinding protection). Default `127.0.0.1,localhost`. |
| `DECKSCOUT_MCP_PORT` | Listen port. Default `3704`. |
| `DECKSCOUT_API_BASE` | Where the REST API lives. Default `http://127.0.0.1:3700/deckscout/api`. |

Expose it through your reverse proxy at whatever path you like, add the
`x-brain-key` header there (or have the client send it), and point your MCP
client at that URL. Personal access tokens created in the UI still work as
`Authorization: Bearer` credentials against the REST API itself.

Self-hosters who want the per-user endpoint instead can run
`node apps/mcp/dist/cloud.js` (defaults to `127.0.0.1:3705`), which is the
same code the cloud function serves and expects
`Authorization: Bearer dsk_…`.

---

_Last updated by Claude (sonnet agent) on behalf of @cheyras -- 2026-08-10_
