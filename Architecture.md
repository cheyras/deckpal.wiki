**Canonical copy:** [`ARCHITECTURE.md`](https://github.com/cheyras/deckpal/blob/main/ARCHITECTURE.md) in the repo is the source of truth. This wiki page mirrors it and adds deep-dive context from the research documents.

---

# DeckPal — Architecture

**Status:** Target architecture for the cloud pivot, drafted 2026-08-09. This
document supersedes the prior self-hosted architecture. Historical design
decisions are preserved in `DECISIONS.md`.

This document is the synthesis. It states *what we are building and why*, and
points at the research documents that justify each choice. It deliberately does
not repeat their evidence -- where a number appears here, the citation tells you
where it was measured.

| Document | What it settles |
|---|---|
| [Data Layer](Data-Layer) | Catalog ingest, prices, images, storage engine, sync jobs |
| [`research/SCHEMA.md`](https://github.com/cheyras/deckpal/blob/main/research/SCHEMA.md) | Tables, DDL, indexes |
| [`research/DECK-FORMATS.md`](https://github.com/cheyras/deckpal/blob/main/research/DECK-FORMATS.md) | Legality rules, PTCGL grammar, format data sources |
| [Dex Data](Dex-Data) | Species mapping, sprites, capture semantics |
| [`research/BEHAVIOR-SPEC.md`](https://github.com/cheyras/deckpal/blob/main/research/BEHAVIOR-SPEC.md) | Product behavior -- the three goals, variants, lists |
| [`research/ROUTE-MAP.md`](https://github.com/cheyras/deckpal/blob/main/research/ROUTE-MAP.md) | URL structure / IA |
| [UI Spec](UI-Spec) | Design tokens, components, layout |
| [Frontend Research](Frontend-Research) | Frontend stack + performance plan |
| [Prior Art](Prior-Art) | What to borrow, what to avoid, license posture |
| [`DECISIONS.md`](https://github.com/cheyras/deckpal/blob/main/DECISIONS.md) | Locked decisions + corrections to the original brief |

---

## 1. The one-paragraph version

DeckPal is a multi-user Pokemon TCG collection platform deployed on Vercel
(serverless API + SPA) and Supabase (Postgres with RLS, Auth, Storage CDN). It
holds its own copy of the card catalog, cached card art, and accumulating price
history -- so it keeps working if every upstream vanishes. Card data is imported
from TCGdex's open database, prices come from TCGCSV and Cardmarket bulk dumps,
and both are pulled by scheduled GitHub Actions jobs. The repo is open-core
(AGPL-3.0) and can also be self-hosted with plain Postgres.

## 2. Guiding constraints

1. **Cloud-first, self-host-compatible.** The primary deployment is Vercel +
   Supabase. The repo must also work with plain Postgres and no Supabase (see
   section 9).
2. **Offline resilience is structural, not a fallback.** The read path is
   Postgres + Supabase Storage CDN (or local image cache for self-host). There
   is no proxy-on-demand, so there is no network failure mode to handle in the UI.
3. **Own the data.** Every sync is additive and writes to the database. Price
   history accrues to us and is never re-fetched from a provider's retention.
4. **Multi-user with row-level security.** Every user sees only their own
   collection, decks, and lists. Catalog and pricing data is shared.

## 3. Target topology

```
Clients (browser, PWA, MCP agents)
       |                     |                      |
       | Auth (JWT)          | Data (JWT Bearer)    | Images (public CDN)
       v                     v                      v
Supabase Auth        Vercel Serverless       Supabase Storage
(email + OAuth)      Functions               card-art bucket (~1.9 GB)
                     Express catch-all       CDN + image transforms
                     (api/index.ts)
                            |
                            | service-role or user JWT
                            v
                     Supabase Postgres (RLS)
                     Supavisor connection pool
                            ^
                            | service-role (direct)
                     GitHub Actions
                     Scheduled sync (catalog, prices)
```

**Only the sync jobs cross the network boundary to upstream data sources.**
A user request never leaves the Vercel + Supabase perimeter.

## 4. Repo and deployment shape

**Decision: Keep the Vite SPA + mount the Express app as a single catch-all
Vercel serverless function.**

The Vite SPA (React 19 + TanStack Router + TanStack Query + Tailwind 4) is
mature and explicitly out of scope for a framework migration. The ~55 Express
API endpoints are served by a single catch-all function (`api/index.ts`) that
imports the Express app and exports it as a Vercel serverless handler.

```
api/
  index.ts              <- Vercel catch-all: imports Express app
apps/
  api/src/              <- existing Express app (unchanged)
  web/                  <- Vite SPA (Vercel static output)
vercel.json             <- rewrites + function config
```

**Base path:** The API serves at `/api/*` (previously `/deckpal/api/*` behind
a reverse proxy). The SPA serves from the domain root.

**Why not individual functions or Hono?** The existing SQL is complex (multi-CTE
queries, views, generated columns). Rewriting routes gains nothing -- the SQL
stays the same. Cold-start cost is acceptable for a collection tracker. Hono
migration is documented as a follow-up once the port is stable.

## 5. Auth and multi-user

**Decision: Supabase Auth (email + OAuth) with JWT-based RLS enforcement.**

### Auth flow

1. The SPA uses `@supabase/supabase-js` for auth flows (signIn, signUp, token
   refresh, OAuth providers).
2. API requests carry the Supabase JWT as `Authorization: Bearer <token>`.
3. API middleware verifies the JWT and extracts the user UUID (`sub`).
4. Database queries execute with RLS context set per-request.

### Per-request RLS enforcement

The existing SQL is too complex for PostgREST or the supabase-js query builder.
The API uses raw SQL via the Supavisor connection pooler with per-request
role-switching:

```typescript
async function withUserContext(userId: string, fn: (client) => Promise<T>): Promise<T> {
  const client = await pool.connect();
  try {
    await client.query(`SELECT set_config('request.jwt.claims', $1, true)`, [
      JSON.stringify({ sub: userId, role: 'authenticated' })
    ]);
    await client.query(`SET LOCAL role = 'authenticated'`);
    return await fn(client);
  } finally {
    client.release();
  }
}
```

For catalog-only reads (search, series list without user progress): the service
role is used (bypasses RLS, since catalog tables are world-readable).

### Request identity — the one accessor

**Correction (2026-08-10):** the original plan below (rewrite ~40 call sites to
read `req.user!.id`) shipped and then had to be replaced — it is correct on
cloud and silently `undefined` on self-host, where `authMiddleware` is
deliberately a no-op (DECISIONS.md 2026-08-10, "One accessor for `who is the
current user`"). `defaultUserId()` was never deleted; it became one branch
behind a single seam, `apps/api/src/identity.ts`:

```ts
const userId = currentUserId(req);   // string, always — the only supported read
```

`resolveIdentity` (mounted once in `index.ts`, ahead of every user-scoped
router) settles it per request:

| | Cloud | Self-host |
|---|---|---|
| Credential present | JWT `sub`, or the personal access token's owner | same |
| No credential | **401** — no fallback exists | the single local user (`defaultUserId()`) |

The self-host branch is gated on *any* Supabase environment being absent
(`SUPABASE_URL`, `SUPABASE_JWT_SECRET` **or** `SUPABASE_MODE`), so a
half-configured cloud deployment fails closed instead of serving one tenant's
rows to anonymous callers. `currentUserId()` returns `string` or throws — there
is nothing for `!` to assert. A pure test (`__tests__/identity.test.ts`, run in
CI via `test:auth`) exercises all branches without a database and fails if a
route reaches for `req.user` directly again.

### Anonymous identity (public catalog reads)

Nine routes are readable without a session (see [§10, Public catalog
browsing](#10-cloud-only-features-shipped-2026-08-10)): `resolveOptionalIdentity`
+ `optionalUserId()` is a second, explicit seam beside `currentUserId()` whose
answer is `string | null`, where `null` means *settled: nobody* — distinct from
*nobody has asked yet*, which still throws the loud 500 `currentUserId()`
always threw. It is a separate function rather than a widened `currentUserId`
on purpose: widening would make ~30 existing user-scoped call sites nullable,
and a nullable user id inside a `WHERE` clause is exactly the bug this seam
exists to prevent. The `null` is bound as a real SQL parameter
(`ci.user_id = $2`), which evaluates to `UNKNOWN` for every row under
three-valued logic — the anonymous result set is empty by the semantics of the
language, not by an application-level filter someone could forget. Self-host
never sets this branch: `optionalUserId()` always returns the single local
user there, because the reverse proxy is the auth boundary and there is no
signed-out state to model.

## 6. RLS schema model

### Classification

Every table is either **catalog (shared)** or **per-user**:

- **Catalog tables** (card, series, card_set, card_variant, price_current,
  price_observation, sync_run, image_asset, etc.): world-readable, service-role-
  writable. No `user_id` column. RLS policy: `SELECT: true`.
- **Per-user tables** (collection_item, deck, deck_card, deck_version,
  battle_log, card_list, list_item, binder_placement, user_settings,
  user_profile, etc.): readable/writable only by the owning user. RLS policy:
  `user_id = (SELECT auth.uid())`.

### The user ID migration

`app_user.id` transforms from `BIGINT GENERATED ALWAYS AS IDENTITY` to
`UUID REFERENCES auth.users(id)`. Migration 020 handles this type change across
all FK columns. Migration 021 (Supabase-only) adds the FK to `auth.users`,
enables RLS on all tables, and creates the policies.

The `(SELECT auth.uid())` wrapper (rather than bare `auth.uid()`) is deliberate:
benchmarked at ~95% improvement because the query planner treats the subselect
as a constant.

### Views

Catalog views (`variant_tier_resolved`, `master_required_variant`,
`set_variant_coverage`, `card_without_standard_variant`) have no user_id and
need no RLS change. `collection_dupe_predicate` reads through the RLS'd
`collection_item` table and works correctly.

## 7. Image storage

### Cloud: Supabase Storage

**Bucket:** `card-art` (public)

**Path contract (preserved from the disk cache):**
```
card-art/images/<lang>/<serie>/<set>/<localId>/low.webp
card-art/images/<lang>/<serie>/<set>/<localId>/high.webp
card-art/sets/<setId>/logo.webp
card-art/sets/<setId>/symbol.webp
```

**Provenance choke point:** All writes go through a `putAsset()` wrapper
(`packages/storage/src/put-asset.ts`) that uploads to Supabase Storage via the
service role and upserts the `image_asset` row with provenance. The contract is
identical to the disk-based version: no direct writes to the bucket, every byte
has an `image_asset` row. `provenance` is a required argument.

**Per-tier metadata: `image_object` (added 2026-08-10, migration 025).**
`image_asset` records an asset's *identity and provenance* — shared across
tiers, because where the bytes originally came from does not change when you
copy them. It does **not** record one physical copy: the disk cache and the
Storage bucket can genuinely disagree in size, because TCGdex re-encodes
between the day the disk cache was warmed and the day the bucket was filled
(one measured example: `card:sv03.5-102:low` is 14,906 bytes on the Pi, 17,954
in the bucket). `image_object` is a second table, one row per `(cache_key,
tier)` with `tier IN ('disk','object')`, holding that specific copy's
`byte_size`, `content_type` and storage `etag`. `image_object.cache_key` is a
foreign key to `image_asset`, so a stored copy with no provenance record is
unrepresentable, not merely discouraged. Each choke point writes only its own
tier: `apps/images/src/store.ts` writes `tier='disk'`,
`packages/storage/src/put-asset.ts` writes `tier='object'`.
`manifest:check --object-store` reconciles the object tier against a real
listing of the bucket — the first time B1 ("every byte has a row") is
falsifiable on the cloud side rather than self-reported.

### Cache-on-demand: the Vercel image function (added 2026-08-10)

The cloud deployment does **not** eagerly mirror the ~1.9 GB image corpus into
Supabase Storage. `/deckpal/images/*` is served by a serverless function
(`api/images.mjs` → `apps/api/src/images/handler.ts`), routed **first** in
`vercel.json`'s rewrites (ahead of `/api/(.*)` and the SPA catch-all):

- **HIT** — the bucket already has the object → `302` to the public object URL
  with `public, max-age=31536000, immutable`. Bytes are never proxied through
  the function; the CDN caches the redirect.
- **MISS** — read the `image_asset` row for that logical path, fetch the bytes
  from its recorded `source_url`, write bytes + `image_object` row through the
  `putAsset()` choke point, then `302`.
- **FAIL** — upstream won't serve it → the same ~1 KB placeholder WebP
  `apps/images` serves for cards, `404` for set imagery, both `max-age=60` so
  they self-heal. An image URL never answers with HTML — that invariant is what
  this function exists to restore: before it shipped, every image URL on the
  cloud deployment fell through to the SPA's `index.html` and served
  `200 text/html` as if it were a picture.
  *(Until 2026-08-26 "no row" was also a FAIL, and a permanent one: the fill
  declined to try the canonical derivation of the request path, so 585 cards
  served the placeholder on every request forever and no re-warm could heal
  them. A card-shaped path now falls back to that derivation — it is a
  documented derivation of a path our own API emitted from our own catalog, not
  a guess, and nothing is written unless the fetch succeeds.)*

Path validation (`parseImagePath()` in `@deckpal/storage`) is an allow-list
regex with no separator character, so the parsed relative path — which becomes
the Storage object key — cannot escape its subtree via `..` or percent-escape
tricks.

**The MISS also has a destination control now (2026-08-27, issue #96).** The path
validation above only ever covered the *request*; the fetch on a MISS took
whatever URL `image_asset.source_url` held, with `redirect: 'follow'` and no host
check at all — so a `302` from an otherwise-trusted CDN was followed
cross-origin, in a function that holds `SUPABASE_SERVICE_ROLE_KEY` and
republishes what comes back to a public bucket at a derivable path.
`packages/storage/src/upstream.ts` now holds an explicit allow-list —
`assets.tcgdex.net` and `raw.githubusercontent.com`, the only two hosts any code
path derives — enforced with `redirect: 'manual'` and re-checked on **every hop**,
with the resolved addresses screened for loopback, RFC1918, CGNAT and link-local
(`169.254.169.254`). The magic-byte / content-type checks are unchanged and sit
alongside it: they catch a bad *body* from a good host, this catches a bad *host*.
Separately, `assertSafeObjectPath` puts the same segment allow-list at each
exported Storage function, so the bulk paths that address the bucket from
database rows (`storage:backfill`, `rekey:set`, the warmers) get the guarantee a
request already had. `SECURITY.md` records what these do and — as importantly —
what they do not cover: the allow-list is checked on the hostname and on what it
resolves to at check time, so DNS rebinding against one of the two CDNs is
narrowed rather than excluded.

### The SPA skips this function for art that is already there (2026-08-26)

The section above describes what still happens on a MISS, and it is still the
only way a cold asset ever gets into the bucket. What changed is that a HIT no
longer goes through it at all: since DECISIONS.md 2026-08-26 the browser derives
the public object URL itself (`apps/web/src/lib/cardArt.ts`, using the same
`parseImagePath` above via the `@deckpal/storage/paths` subpath export) and
requests the object directly.

The reason is that a HIT was never as cheap as "the CDN caches the redirect"
suggests: the function still had to be **invoked**, and still probed Storage,
before it could answer `302`. Measured on production beforehand — 89–320 image
requests per page, **100 % of them 302s**, card art at p50 1954 ms / p90 4154 ms
/ slowest 12.6 s, with 7 of 22 tiles blank six seconds after the page settled.
The proxied path remains as the fallback on any failure, so cold assets still
fill and self-host (which has no object origin) is untouched.

"until then the bucket only ever holds what a real visitor actually requested"
was also true, and was the second half of the same problem: **18 840 of 21 066
cards had no object at all**, because no bulk warm path for the cloud tier
existed — the other warmers target the self-host disk cache, and
`storage:backfill` only mirrors one that already exists.
`pnpm --filter deckpal-images warm:cloud` is that path now; run it after every
catalog import and set release.

**CDN:** Supabase Storage includes a CDN. The SPA references Storage public URLs
instead of relative paths. Image transforms (resize, format conversion) are
available on Pro.

### Self-host: local disk cache

Unchanged from the original design. `apps/images/src/store.ts` is the write
choke point. Card art lives at
`<IMAGE_CACHE_ROOT>/images/<lang>/<serie>/<set>/<localId>.<low|high>.webp`.
`apps/images` serves the cache. `apps/images/src/layout.ts` is authoritative
for all paths.

### Storage cost

| Supabase tier | Storage included | ~1.9 GB image corpus |
|---|---|---|
| Free | 1 GB | Exceeds free tier |
| Pro ($25/month) | 100 GB | Included |

The free tier cannot hold the full image cache. Options: start on Pro
(recommended), serve only low-res images on Free (~400 MB), or defer image
migration and serve from upstream CDNs.

## 8. Data ingest and sync

### Catalog -- direct import, never the TCGdex API

The weekly catalog job pulls the published container image, streams
`docker save` through `tar`, extracts `generated/en/{cards,sets,series}.json`
and imports it. No container is ever created. The TCGdex API server must never
be run -- it loads all 18 languages into memory per worker (measured 6.4x
JSON-to-object expansion) and would OOM most environments.

### Prices -- daily, and the UI must say so

The TCGplayer feed comes from TCGCSV, once daily. Cardmarket is likewise daily.
Every price in the UI renders "as of {date}" -- honest by construction.

### Sync jobs -- GitHub Actions

The existing importers (`apps/sync/src/`) are idempotent, resumable, and use
exactly 1 connection each. They run unchanged as GitHub Actions scheduled
workflows with the Supabase connection string. Docker is available on GHA
runners for the TCGdex catalog extraction.

**Correction (2026-08-10):** the paragraph above describes the target, and it
was not true in practice until this date. The `catalog` entry in
`apps/sync/src/index.ts` was a logging stub and no GitHub Actions workflow
called it, so the catalog snapshot rotted silently for 17 days — surfaced as a
bug report (issue #21, a missing MEP promo) rather than a sync log, after which
an audit found 102 cards genuinely absent from the app across six sets
(DECISIONS.md 2026-08-10, "The catalog was never refreshed, and could not have
been"). Re-running the import blind would also have failed outright: upstream
had re-keyed four Trainer Gallery subsets without renaming them
(`swsh9.5tg`→`swsh9tg` etc., colliding on a `UNIQUE` constraint) and retired
variants kept their `sort_order` forever (colliding on commit, 5,081 rows
across 77 sets). Both are now fixed in `apps/sync/src/catalog/import.ts`.

`.github/workflows/catalog-refresh.yml` is the real, currently-live schedule:
Sundays 04:30 UTC (`cron: '30 4 * * 0'`, matching `SCHEDULE.catalog`'s existing
stub value) plus `workflow_dispatch` for "a set just dropped and I want it
now". It calls `scripts/refresh-catalog.sh` rather than reimplementing the
extraction, so the "never run the TCGdex API server" rule has one enforcement
point; `PGPOOL_MAX=1`, one non-cancelling `concurrency` group, no
`continue-on-error`. A set rename now fails the job **on purpose**, after the
import has already committed — the catalog is correct at that point but the
cached art is stranded under the old set id until an operator runs the printed
`rekey:set` command, and a green run nobody reads is exactly how that would
recur silently again. The repository secrets (`SUPABASE_DB_HOST/NAME/USER/
PASSWORD`, taken from `.env.cloud`) must be added by the owner; the job fails
fast on whichever is missing rather than timing out against `127.0.0.1`.

### Sync invariants

- **Skip-if-unchanged** is the first step of every job, gated on the upstream's
  own stamp.
- **`captured_at` is the source's timestamp, not `now()`.** Re-running a day's
  sync is a genuine no-op.
- One transaction per group, a resumable cursor, and a `pg_advisory_lock` so a
  manual run cannot race the scheduler.

## 9. Self-host story

**The repo must work with plain Postgres + no Supabase.** The Supabase
integration is an additive layer, not a hard dependency.

### Migration split

```
migrations/
  001-019:  Core schema (any Postgres 15+)
  020:      Multi-user UUID transformation (any Postgres 15+)
  021:      RLS policies + auth.users FK (Supabase-only)
  022:      Storage integration + bug_report (Supabase-only)
```

Self-host deployments run 001-020 and skip 021+. Auth is handled by the reverse
proxy. Images are served by `apps/images`. Sync jobs run via cron or any
scheduler.

## 10. Cloud-only features shipped 2026-08-10

Everything in this section was listed as "parked" in an earlier draft of this
page (Scanner, MCP server, both "Wave 3"). Both shipped on 2026-08-10, along
with two more cloud-only features from the same day. Note that the repo's own
canonical `ARCHITECTURE.md` §10, as of this writing, still describes the MCP
server as parked -- that line is stale versus the code and versus
`DECISIONS.md`; what follows here is verified against `apps/mcp/`,
`apps/api/src/routes/`, `apps/api/src/scan/`, and the relevant migrations.

### Card scanner -- unparked, matching in SQL

See [§12, Card scanner](#12-data-model) below for the full mechanism
(`dhash8v3`, `card_image_phash`, threshold 9, 96.9% accuracy). The short
version of why it was parked and how it got un-parked: the in-memory
typed-array index really was incompatible with serverless, exactly as this
page used to say -- but that was never what broke it in production. The hosted
scanner matched *zero* cards because it shelled out to `magick`, and a Vercel
function has no system ImageMagick (`spawn magick ENOENT` on every request,
100% of the time, since the cloud pivot). Fixing the decoder (`sharp`, which
ships prebuilt binaries for both deployments) forced a full re-index, because
`sharp`'s hash differs from ImageMagick's by 0-9 bits -- most of a 9-bit
threshold budget. See DECISIONS.md 2026-08-10, "The hosted card scanner
matched nothing: it died at `spawn magick` (#20)".

### The agent tool layer -- one definition, two front-ends (added 2026-08-21)

`packages/agent-tools` (`@deckpal/agent-tools`) is now the single definition of
what an agent may do in DeckPal: 23 `ToolDefinition`s (12 read, 11 write, 4 of
those also destructive), each a zod input schema, `readOnlyHint`/
`destructiveHint`/`idempotentHint` annotations, and a handler written against
`Ctx` (`{ db, api, userId }`) alone, with no protocol import anywhere in the
package. Before this it was `apps/mcp/src/`'s alone -- 5,574 lines and 23
tools on one side, `apps/api/src/decke`'s 337 lines and 6 cosmetic tools on the
other, two unrelated answers to the same question. Reads go straight to
Postgres; writes and every deck/list operation go through deckpal-api, so
write logic (upsert → `collection_event` append → `recomputeSetProgress`, one
transaction) stays defined exactly once regardless of how many surfaces call
it.

Two adapters turn that one definition into a protocol: `apps/mcp/src/adapters
/mcp.ts` (the only file that still knows MCP exists -- it walks the
definitions and calls `server.registerTool(...)` per tool) and
`apps/api/src/decke/adapters/aisdk.ts` (the AI SDK's `tool()`, wrapped so a
thrown error becomes a sentence the model can react to instead of a killed
turn, and clamped to a character budget for Deck-E's chat tier only). A tool
added or changed for Claude over MCP now appears for Deck-E in the same
commit, and vice versa. The move was proven behaviour-preserving three ways
(a byte-identical `tools/list` JSON-RPC response before/after, a static dump of
every tool's schema, a whitespace-insensitive diff of the nine tool modules)
rather than merely asserted -- see DECISIONS.md 2026-08-21, "One definition of
what an agent can do in DeckPal". The one deliberate behaviour change made in
the move: `search_cards`, `get_card` and `set_progress` now append a trailing
`series <slug>` field to every row, because the set route
(`/series/<seriesSlug>/<setId>`) needs a slug no tool previously returned and
no field elsewhere in the line supplies it.

### MCP server -- multi-user, live at `/mcp`

`deckpal-mcp` (23 tools, now served through the adapter above) is no longer
single-user. It is served to any signed-up
user from a Vercel function at `https://deckpal.app/mcp`
(`api/mcp.mjs` → `apps/mcp/src/cloud.ts`), authenticated per-user by a personal
access token rather than the old shared `x-brain-key`. Self-host is unchanged
and keeps `x-brain-key` (`apps/mcp/src/index.ts`).

**Tokens.** Migration **026** adds `api_token` (portable Postgres), migration
**027** its `@supabase-only` RLS. A token is `dsk_` + 32 CSPRNG bytes
(base64url, 256 bits); only its hex SHA-256 is stored (`token_hash`) --
deliberately SHA-256 rather than bcrypt/argon2, since the secret is
machine-generated (no dictionary to stretch against) and the lookup sits on
the hot path of every tool call. The raw value is returned exactly once, at
creation, and is unrecoverable after. `POST /tokens` and the rest of token
*management* sit behind `requireSession`, so a leaked token can call tools but
can never mint or revoke a credential (403).

**Request path:** `Authorization: Bearer dsk_…` (or the token as the last path
segment of `/mcp/dsk_…`, which the UI also hands out as a personal connector
URL — the query string is avoided on purpose, since both the MCP spec and
Anthropic's docs prohibit access tokens there) → SHA-256 → `api_token` row
(`revoked_at IS NULL`) → `user_id` → `withUserContext(user_id)`: one
transaction with `request.jwt.claims.sub` set and `SET LOCAL role =
'authenticated'` → one `McpServer`, one exchange, commit. Every tool call is
therefore checked twice: the `WHERE user_id = $1` it already had, and
migration 021's RLS policies underneath it. Verified in production with a
throwaway user against the real owner's data: all ten hostile cross-user write
attempts (deck rename, add-card, battle-log edit/delete, deck delete) failed
closed with "row not found" rather than a permission error -- the row is
invisible, not merely unwritable.

### Public catalog browsing (logged-out visitors)

The catalog -- series, sets, card detail, search, the Pokédex -- is now
readable without an account: `GET /search`, `/series`, `/series/:slug`,
`/sets/:setId`, `/cards/:cardId`, `/dex`, `/dex/:speciesId`,
`/insights/pokedex(/:speciesId)`, plus `/health`. Everything per-user
(collection, decks, lists, binders, battle logs, insights, the scanner,
profile, bug reports, MCP tokens) still 401s exactly as before. See
[§5, Anonymous identity](#5-auth-and-multi-user) for the identity/SQL/RLS
mechanism that keeps ownership data out of an anonymous response, verified
live against production: as the pool-owning `postgres` role, `collection_item`
held 455 rows; as `anon`, the same query returned **0**. Anonymous JSON also
*omits* ownership keys rather than sending zeroes -- "0 of 1,823 collected" is
a claim about a specific person, and there is no person. Self-host has no
signed-out state (the reverse proxy is the auth boundary), so none of this
branch is reachable there.

### Profile photos (avatars)

Users can upload, replace and remove a profile photo (migration **029**).
Bytes live in a new **public** Supabase Storage bucket, `user-avatars`, under
a random 32-hex-character object key (never derived from the user id, so it
can't be enumerated) — served straight off Supabase's CDN,
`max-age=31536000, immutable`. Uploads are validated by magic bytes (not
`Content-Type`, not the filename) and unconditionally re-encoded server-side
to 256×256 WebP with `sharp`, which also strips EXIF/GPS and rejects anything
that isn't a real, decodable JPEG/PNG/WebP (GIF and SVG are refused outright).
Body cap is 3 MB, below Vercel's 4.5 MB function-request limit, so the
rejection is DeckPal's own message rather than the platform's.

The avatar record deliberately does **not** live in `image_asset` (a
documented, written-down exception to the "every stored byte has a provenance
row" contract): an avatar's source is *this user, at this time*, which fits no
member of the `Provenance` union, and `image_asset` is world-readable, which
would leak every user's avatar key. It lives on `user_profile` instead, with
its own per-object metadata (byte size, sniffed content type, stored-at) in
the same shape `image_object` uses for card art. Self-host has no object
store, so the feature is absent rather than broken: `GET /avatar` answers
`enabled:false` and the write verbs answer `501`.

## 11. Correctness traps that shape the design

These are verified findings that a reasonable implementation would otherwise get
wrong. They are listed here because each one is silent when wrong.

| Trap | Consequence if missed |
|---|---|
| TCGdex Cardmarket `*-holo` fields mean **reverse holo**, not holo finish | Wrong prices sitewide, no visible error |
| `legal.standard` is per-print; reprints confer legality | Deck validator rejects most real decks |
| `dexId[0]` does not follow the card name on multi-species cards | Wrong species captured |
| 4 **Trainer** cards carry `dexId` | Trainers silently capture Pokemon; gate on `category='Pokemon'` |
| TCGdex uses both apostrophe codepoints for Farfetch'd | Naive join drops half the prints |
| PTCGL section headers are **line counts**, not card counts | Importer rejects valid decks |
| `assets.tcgdex.net` 200s with HTML for unsupported extensions | Cache fills with garbage |
| TCGdex `card(id:)` prefix-matches; `localId` padding is inconsistent | Wrong card returned; join numerically |
| No upstream English-image fallback exists (hard 404) | Must be application logic |

## 12. Data model

Full DDL, indexes and worked SQL: [`research/SCHEMA.md`](https://github.com/cheyras/deckpal/blob/main/research/SCHEMA.md).

**Variants are the atomic unit.** `card_variant` is the ownership, pricing and
buy-link row. The natural key is `(card_id, variant_kind_code)`.

**The taxonomy is an open enum implemented as data.** A `variant_kind` lookup
table carries typed facet columns decomposed from `variants_detailed`, so a new
stamp is one `INSERT` and never a migration.

**Set progress is split by scope:** single-set derived on read; all-sets
materialized into `user_set_progress`.

**Price history** is append-only and partitioned, keyed
`(variant, source, currency, captured_at)` with `captured_at` from the source.

`user_id` is on every user-owned row; catalog and pricing tables are global.

### Card scanner -- the table is the index

A photo becomes a 64-bit dHash; the catalog's ~22.7k hashes live in
`card_image_phash`; the match is one SQL query that ranks them by Hamming
distance, computed natively with Postgres 14+'s `bit_count()`. There is no
in-process index and no vector extension:

```sql
LEAST(bit_count(hash_bits # probe.p0), …, bit_count(hash_bits # probe.pN))
```

**Column names, exactly as migrated:** `card_image_phash.hash` is the raw
64-bit hash as an 8-byte `BYTEA` (that's what round-trips cleanly to a JS
`bigint`). `hash_bits` (migration **030**) is a `GENERATED ALWAYS ... STORED`
`bit(64)` mirror of it — added because Postgres has bitwise XOR for `bit` but
not for `bytea`, and converting per row per probe inline in the query measured
3x slower than the stored generated column (190 ms vs 64 ms over the live
22,771-row index). `algo` (default `'dhash8'` at the table's creation in
migration 016) is now **`dhash8v3`** for every current row — bumped and fully
re-indexed on 2026-08-10 when the decoder changed from a shelled-out
ImageMagick to `sharp` (a Vercel function has no system ImageMagick binary,
which is what made every hosted scan fail outright — issue #20). The `algo`
column is what makes a re-index safe: the matcher filters on it, so a
half-migrated index under-reports matches rather than mis-reporting them.

**Threshold and accuracy — corrected 2026-08-10.** An earlier draft of this
page (and of `ARCHITECTURE.md` itself) cited **~99.6%** accuracy as the target
for a SQL-based matcher. That figure described the superseded v2
(ImageMagick-based) pipeline against a different degradation set and **does
not carry over** to `dhash8v3`. The verified number for the current pipeline,
measured against the live cloud index (not a fixture) over 60 cards × 7
realistic degradations (re-encode, JPEG noise, 4°/8° tilt, off-centre, 7.5%
keystone, dim+glare — 389 scans total): p50 distance 3, p90 distance 8, p95
distance 9, p99 distance 12. Five synthetic no-card frames (gradient, plasma,
noise, bare mat, printed text) bottom out at distance 10-15. The threshold
therefore stays **9**: **96.9%** of correct scans fire, every junk frame is
still rejected, and a threshold of 10 would already admit a false positive
(the plasma frame). Live query cost: 22,652 rows × 34 geometry probes ≈ 770k
popcounts, ~69ms of server time. See DECISIONS.md 2026-08-10, "The hosted card
scanner matched nothing: it died at `spawn magick` (#20)" for the full
measurement writeup, including the byte-identical cross-architecture proof
(arm64 Pi vs. x86-64 Vercel function) that the shared index depends on.

## 13. Frontend

Built against the [UI Spec](UI-Spec). Full rationale: [Frontend Research](Frontend-Research).

**Stack:** React 19, TanStack Router, TanStack Query, TanStack Virtual, Vite,
Tailwind 4. Charts via `d3-scale`/`d3-shape`; drag-and-drop via `@dnd-kit`
(both lazy-loaded).

**Offline is tiered, and honest about phones.** Tier 0: app shell, ~5-6 MB,
always. Tier 1: visited art, LRU-capped ~2,000 images. Tier 2: opt-in pack
(owned cards + tracked sets). Offline means full metadata browse, search and
edit everywhere; real art for what you own.

**Nothing may block first paint without a deadline, and the auth session is the
one that did** (issue #75, 2026-08-27). `supabase.auth.getSession()` reads
localStorage only while the stored access token is more than 90 s from expiry;
otherwise it refreshes over the network first, and `@supabase/auth-js` puts no
`AbortSignal` and no timeout on that fetch — so a request that never *settles*
held it open forever. Three places awaited it before anything rendered: the
index route's `beforeLoad`, `AuthGuard`, and `api.ts`'s `authHeaders()` before
every request. `lib/sessionDeadline.ts` bounds the read, `lib/authSession.ts` is
the only module allowed to call the client, and
`apps/web/scripts/check-auth-deadlines.mjs` fails the build if a raw
`auth.getSession()`/`auth.refreshSession()` reappears elsewhere. **A timeout
means UNKNOWN, never "signed out"** — every fallback is non-destructive, and a
late answer settles the UI with no reload. An inline watchdog in `index.html`
replaces a still-blank page with a message and a Reload button after 12 s,
whatever the cause. Full rationale: [Frontend Research](Frontend-Research) B.5.2.

## 14. Design system and the /design editor

The visual language is a token system in `apps/web/src/theme.css`: three brand
hue scales (cyan / pink / amber, Tailwind-4 values) feed ~77 flat semantic
roles (surfaces on the warm stone scale, text/borders re-derived in OKLCh to
match, actions, status, energy types, variant accents, z-layers). Two type
roles — Figtree (body/UI) and Fraunces (display, reserved for the app's
proper nouns) — with a 14px floor and named exceptions. Shared primitives
live in `apps/web/src/components/ui/` (Button, Tabs, Progress, StatTile,
SelectableCard, EmptyState, CounterBox, Field/FormAlert/StatusPanel,
useDismiss), each with a co-located `*.gallery.tsx` that type-checks its
catalog entry against the real prop surface. The premium visual pass
(`premium.css`) is scoped entirely under `[data-skin='premium']` — a
reversible skin, toggleable live (`?skin=classic`), same for the top-bar
treatment (`?topbar=flat`).

**The `/design` surface** renders the token panel, the gallery catalog, and
the componentization ledger. It has two modes with one structural rule:
*write capability exists only in the dev server.*

- **Dev:** a Vite dev-server plugin (`apps/web/vite-plugins/design-editor.ts`)
  serves `/__design/*` endpoints — token reads, anchored single-declaration
  writes to `theme.css` (Lane A), and a JSON change-request queue drained by
  an agent with judgment (Lane B, `design-requests/`). The endpoints exist
  only while `vite dev` runs; they are absent from build output by
  construction, not by configuration.
- **Production:** the route ships in the bundle but is gated to the owner:
  `GET /me` returns a server-verified `designEditor` flag (cloud: the account
  named by `DESIGN_EDITOR_USER_ID`; self-host: the single user), and the
  route's `beforeLoad` renders not-found for anyone else. The page detects
  the missing dev endpoints and runs read-only — tokens parsed client-side
  from the bundled `theme.css` text by the same parser the plugin uses
  (`routes/design/themeTokens.ts`), saves and composers hidden, live
  ephemeral overrides still available.

---

## 15. Deck-E — the 3D character runtime

**Status: complete. Ships to production, owner-only.** (Corrected here
2026-08-21 -- this page had lagged the repo's canonical copy since the
`/dev/decke` gate moved from dev-only to a server-verified owner check; see
`d42337c` (pre-rewrite SHA; resolves against deckpal-mirror-2026-08-31), "Document the owner-only gate on /dev/decke".) Route `/dev/decke`,
gated the same way as `/design`: `beforeLoad` checks the server-verified
`owner` flag on `GET /me` and throws `notFound()` for everyone else, so the
route is indistinguishable from one that never existed for anyone but the
owner. Shipping it still means the chunk (~945 kB of three.js) and 5.6 MB of
assets sit in the bundle -- neither is downloaded by anyone who does not open
the route, because the import is lazy and both stay out of the PWA precache
(`vite.config.ts` excludes `models/**` and `assets/Decke-*.js` by name; the
precache is unchanged at 25 entries / 1964 KiB with the route shipping).
`ARCHITECTURE.md` §15 in the repo is the canonical short
version; this page carries the reasoning.

Deck-E is a stylized robot Pokemon TCG deck box who will eventually be the AI
assistant's body: the LLM drives his animation from the conversation, and when he
presents part of the UI he parks beside that element facing inward. He is
authored in Blender in a separate working directory (`~/Documents/DeckPal
Character/`) which carries its own extensive wiki.

### The authority problem

That character wiki is a genuinely good design record, and it is **stale in
places that matter**. Its own regeneration chain — the Python that generated the
Blender timeline — died on 2026-08-17 and cannot be rebuilt, so the `.blend` is
now the authority and several pages describe a build that no longer ships.
Verified wrong while porting:

| The page says | The file contains |
|---|---|
| environment strength 2.6 | **0.6**, with no multiply node between the Environment Texture and the Background |
| HDRI rotation 215 deg, static | **261 deg**, and *driven by facing* to 341.4 deg |
| gaze flit amplitude 0.16 / 0.11 | **0.68 / 0.46** — recalibrated; the documented value moved the pupil about one pixel |
| pupil roam 0.0570 x 0.1420 | **±0.115 x ±0.225** |
| `Eye_Stabilize` exists, defaults 0 | **does not exist in the file at all** |
| `thinking` is a stepped 7.5 Hz register | rebuilt as a spring rock with **zero** step beats |
| the grain normal map "was never wired" | it **is** wired — a different 2-node material had been inspected |
| the brow sockets are lid riders placed at `H_mouth · field(P)` | they are children of `Eye_Rig`, and their world position is measurably not `field(P)` |
| the 115 deg gape is the hinge angle | carried by **two objects**, but not as a share of the gape - the second is a pivot correction (below). At frame 1834 it reads 105.10 + 9.85 deg, which is what made the share reading look right |

The upstream playbook generator has also been broken since 2026-08-16 (it reads
Catmull-Rom profile tables that were deleted when the flight timing became a
runtime controller), so the committed `playbook.json` there is stale by four
states. We regenerate our own.

### The load-bearing decision: no AnimationMixer

The `.glb` carries geometry, materials and morph targets **only**. All motion is
a 47-channel normalised pose evaluated per frame.

The authored animation is not TRS tracks on nodes. It is channels — `bend`,
`mouth`, `lid_u`, `alert`, `m_curve` — that each fan out to morph influences,
hinge angles, shader uniforms and node transforms through non-linear mappings.
`mouth` alone drives a hinge rotation, a whole-body tip and a back-arch morph
simultaneously. Baking to clips would throw away exactly the semantics the LLM
driver needs (you cannot ask an `AnimationClip` for "40% of the way to a frown"),
would require exporting ~5211 frames of sampled object animation for the rider
system, and would lose the per-channel interpolation overrides.

Crossfading *resolved poses* rather than clips also makes "blend from wherever he
actually is" the natural implementation, which is what makes interrupting an emote
mid-way look right instead of snapping to rest first.

Corollary decisions: **vanilla three.js, not react-three-fiber** (the character is
driven imperatively; the controller never imports React); the deformation field is
**evaluated live** so continuous channel values produce a correct rig; the eyes are
a **custom analytic shader**, since the 215-node Blender graph exports as a flat
useless material.

### Parity is measured, not asserted

Three fixtures are generated by **executing the character wiki's own Python**
rather than re-transcribing it, so the port is compared against ground truth
instead of against a second copy of the same possible mistake. The deformation
field matches to 1e-9 on position and 1e-6 on the Jacobian-derived rider matrix;
the PRNG, idle float and blink curve to 1e-12.

For images, `/dev/decke?parity=1` reproduces Blender's exact camera and backdrop,
and `markers.json` maps all 55 Blender timeline frames to their states, which is
what makes frame-by-frame comparison possible at all. Silhouette IoU across **14 reference poses** runs 0.90-0.99, and the numbers are
reproducible — two consecutive runs are bit-identical:

| state | IoU | state | IoU | state | IoU |
|---|---|---|---|---|---|
| `alert_star` | 0.991 | `curious_hold` | 0.964 | `travel_far` | 0.934 |
| `boot_pop` | 0.985 | `thinking` | 0.961 | `point` | 0.928 |
| `loading` | 0.983 | `rest` | 0.957 | `confused` | 0.920 |
| `card_present` | 0.983 | `sad_hold` | 0.947 | `happy_peak` | 0.912 |
| `sleep` | 0.982 | | | `card_stash` | 0.904 |

Getting that reproducibility took pinning two pieces of procedural state that
survive the page warm-up — the blink schedule's monotonic cursor and the idle
float's integrated clock. Unpinned, two identical runs differed by **up to 0.045
IoU**, which is enough to hide a real regression or invent one; `card_stash`
alone swung 0.907 to 0.952 between runs. That is a measurement fix, not a
character fix: it does not make the port match Blender's baked float, and
nothing can.

Three clips are also compared **frame-by-frame**, because a pose error shows up
in a still and a timing error does not. `alert_dizzy` — a spin, so any phase
error is obvious — tracks to under a pixel of centroid drift for 1.7 seconds.
That instrument is what caught `travel_far`.

### Three hierarchy facts that each cost a day

Every one of these is the same mistake twice over - modelling a relationship
analytically when the file expresses it as **parentage** - and each was found by
measuring one pose against the file rather than by reading the rig.

**The lid pivot is a matrix pair, not an angle pair.** The two nodes carry

```
Lid_Hinge.basis   = Cf * MouthRot
DeckBox_Lid.basis = Cf^-1 * T(H_rest)
```

where `Cf` is the deformation field's full frame at the hinge. Their product is
`Cf * MouthRot * Cf^-1 * T(H_rest)` - a rotation about the *deformed* hinge that
collapses to `T(H_rest)` at mouth 0, so the closed seam is untouched at every
deformation value. The port originally set only `rotation.x` on each node and
left both positions at rest. But `DeckBox_Lid.location` is **keyed** in the file
and reaches `(0, 0.152263, -0.117046)` at the full gape; it is
`R(-Cf) * (H_rest - F)`, the counter-translation that keeps the lid's origin on
the hinge once the field has moved the hinge to `F`. Ignoring it put the lid
**0.313 blender units** out of place, which is why `card_stash` was by a wide
margin the worst-scoring frame (IoU 0.830, centroid 18.5 px out). Driving both
nodes as full local matrices reproduces the file to 2e-6 at frame 1834 and to
4e-6 at frame 716, and took that frame to 0.904 / 10.0 px.

Taking only the X euler of `Cf` also silently discards its lean and twist
components. Frames 300 and 700 carry real Y and Z rotations on both nodes, and
they are exact negatives of each other - the signature of the `Cf` / `Cf^-1`
relation, and the cheapest way to confirm the model is right.

**`Eye_Rig` is VERTEX_3-parented to the morphed lid.** It follows three specific
lid vertices (Blender indices 1975 / 2095 / 1935), so it tracks the shape keys,
which no analytic field can represent. Left on the rider system it sat about
0.05 BU proud of the lid panel - and since the eyeball is a shallow lens only
0.012 BU behind that panel, 0.05 is enough to push it through and **draw the
face on the inside of the open lid**. Two details make a portable implementation
possible:

- Blender's `ob_parvert3` builds the frame from **local** vertex coordinates and
  premultiplies the parent's world matrix, so the lid's non-uniform world scale
  (0.92 / 1.12 / 0.99 at the gape) has to be applied *after* the frame is built,
  not before. Building the frame from world-space vertices is wrong by exactly
  that scale.
- An orthonormal basis built from the triangle in the obvious way turns out to
  equal Blender's `tri_to_quat` **exactly**. Solving for the residual rotation
  between the two gives the identity at rest and a pure uniform scale of 0.97971
  at the gape - and that scale is the rig's own `delta_scale` driver, not a frame
  mismatch at all. So no axis convention has to be reproduced.

With those two, the port reproduces the file's `Eye_Rig` world matrix to **1e-6**.

**The brow sockets hang off `Eye_Rig`, not off the lid.** `Brow_{L,R}_Socket` are
children of `Eye_Rig` and so inherit that morph tracking for free. The port had
them in the lid-rider list, placed analytically, which cost up to **0.36 BU** -
and at `card_stash` the error was 0.2602, exactly equal to `Eye_Rig`'s own morph
displacement there, which is the giveaway. Letting them inherit dropped 23 of the
27 states below 0.07 BU and most below 0.02.

They also carry a small keyed **follow-through** on top of that: as the body
bends, the sockets counter-rotate. Nothing upstream describes it, so this is the
one part of the port that is a FIT rather than a transcription, and it is
labelled as one in the code. Measured across all 27 states,
`rot.x = -0.10395 x effective_bend` with R^2 = 0.941, and the translation is a
rigid rotation about a fixed pivot (`dy = -0.42276 x rot.x`, R^2 = 0.999;
`dz = -0.60428 x rot.x`, R^2 = 0.944). Three things make it trustworthy rather
than a curve through points: the six states with zero bend AND zero mouth all
read exactly 0.0 in the file, so the model's zero is confirmed six times
independently; the translation fitting a single rigid rotation is a structural
prediction the data did not have to satisfy and does; and it is driven by the
same clamped effective bend the field and the hinge pair use, so the three
cannot disagree. It took the worst brow error from 0.067 BU to 0.006, and 25 of
27 states are now under 0.023.

Note also that the per-side `Ctrl_Brow_{L,R}` are fully **driven** - all six
loc/rot channels - by the facing mirror `(1+f)/2*a + (1-f)/2*(+/-1)*b`, reading
source properties off `SRC_ShapeKeys` with `f = DeckE_Control["facing"]`. The
same driver shape appears on `Body_Twist_{L,R}`. Drivers do not export, so every
one of them has to be reimplemented rather than inherited.

### What is knowingly not matched

Understood and bounded, not open bugs.

| Residual | Size | Why |
|---|---|---|
| idle float phase | ~0.069 BU | `DeckE_Float` is a **seeded sum-of-sines** in the port and a baked curve in the file. It cannot be frame-matched, and should not be - he has to idle indefinitely. This is most of the remaining centroid error on every frame. |
| blink phase | up to 0.05 IoU on two frames | same reason, same layer |
| right-brow offset on `happy` / `sad` | <= 0.11 BU | a slow sway in the `.blend` over frames ~240-540 that drifts monotonically **across three state markers**, coupled to `Body_Twist_R`. It is not per-state data, so a per-state playbook cannot carry it. |
| `confused` brow phase | up to 0.04 IoU | the state alternates its brows every 140 ms, so sub-frame jitter flips which brow is up |
| `travel_far` timing | the `.blend` runs 2x fast | and the port is the correct one — see the flight note below |
| hinge twist at frames 153 / 298 | <= 1.7 deg | `Lid_Hinge` has a small Z rotation there that is **not** the twist morph - `Body_Twist_*` reads exactly 0 at frame 153. Source not yet identified. |

One disagreement is worth stating separately, because the port is the side that
is right. **`travel_far`'s flight is baked into the `.blend` at 2x speed** and
finishes 4.4 s early, leaving the rest of its slot idle. The port at t = 667 ms
reproduces the file's frame 2262 to four decimal places, and at t = 1334 ms its
frame 2272 — an exact factor of two, so the path is identical and only the time
parameterisation differs. Marker spacing settles which is intended: across the
whole timeline markers sit at `duration + ~900 ms` (happy 1560 -> 2467, curious
1420 -> 2300, point 1920 -> 2833), and `travel_far`'s 7833 ms slot implies a
duration of ~6933 ms against the playbook's 6917. Compared at matching POSE time
the frame scores 0.926 with a 1.6 px centroid delta, against 0.263 and 69 px when
compared at matching wall-clock.

### Traps worth knowing before touching it

- **Cameras convert differently from objects.** An object is `C·R·C⁻¹` (both the
  world axes and the local frame remap); a camera is `C·R` only, because Blender
  and glTF cameras already share the −Z-forward convention. The two differ by 90
  degrees and the wrong one renders an empty frame.
- **The deformation field is a body-space operation.** Applied as an absolute
  world transform, the parent-inverse cancels the root's travel and every rider
  stays behind at the origin — on screen, two characters.
- **`Ctrl_Brows_anim` is not the brows' parent.** It sits under `Brows_Root_anim`,
  a sibling of the brow sockets, and reaches the brows through drivers, which do
  not export. Writing brow height there moves a node with no children.
- **Drive morph targets by name across every mesh.** `DeckBox_Base` exports as two
  primitives split by material, each with its own full copy of all ten targets;
  drive one and not the other and the shell tears down the mouth.
- **Facing resolution must run after the procedural layers**, or gaze flits bypass
  the `gx` negation and every glance goes the wrong way at `facing = -1`.
- **Blender's EEVEE firefly clamp has to be ported onto the HDRI TEXELS.**
  `clamp_surface_indirect = 10.0` acts per sample, not on the result: capping the
  finished IBL lookup moves this scene 0.08%, while capping the source texels
  before PMREM changes it enormously, because `studio_small_09` runs to radiance
  560 against a sphere mean of 0.86. Unported, his up-facing surfaces were 7.3x
  too bright in linear terms.
- **Diagnose lighting residuals by SURFACE NORMAL, not by pixel.** That is what
  identified the above: the up-facing lid top was +44% while the front face was
  +5%, a shape no occlusion term can produce. On a per-pixel read the same
  residual had been mis-filed as "missing shadows" for weeks.
- **Draco cannot carry morph targets** — `KHR_draco_mesh_compression` structurally
  bypasses them. Use meshopt, and never run bare `gltf-transform optimize`
  (`--simplify` defaults on and would average away the facial detail).
- **The SDF glyph atlas must stay 16-bit.** At 1.07 MB (2560x1024 RGB16) it is
  the most obvious asset to shrink, and an 8-bit greyscale version is 0.18 MB. It
  does not work: the eye shader maps the glyph edge over `[0.4985, 0.5020]`, a
  band **0.0035** wide — narrower than one 8-bit step (0.0039) — so the whole
  antialiased edge collapses to a single quantisation level. `.r` is the glyph,
  `.g` a second layer, `.b` unused.
- **Never quantize the mesh either.** `KHR_mesh_quantization` normalises each
  mesh's positions and parks the inverse transform on that mesh's **node** - and
  the rider system computes an absolute placement and writes the whole TRS of
  those same nodes, throwing the de-quantisation away. It shows up as
  `Hinge_Pin_R` inflating into a cylinder wider than the character, and measures
  as every parity frame losing 5-10 points of IoU at a uniform area ratio of
  1.08. meshopt *without* quantize takes the asset 7.48 MB -> 2.92 MB, which is
  where it ships. Quantizing would reach 1.39 MB and is not worth it.
- **`Ctrl_Line_*` follows the pupil** through a `COPY_LOCATION` constraint
  (local/local, Z only) off `Ctrl_Pupil_*`. Bind the node but never drive it and
  the pupil's dark line stays stranded across the eye as a hard black bar.
- **The alert reel travels one drum, not the gap between drums.** Travel is
  `-symbol.position.y` = 1.30, read off the unconstrained glb bind. Deriving it
  from the inter-drum gap (1.4579) is circular, because the line only matches the
  pupil in the first place by copying it.

## 15b. Deck-E — the assistant layer (added 2026-08-21)

Where §15 above is the body, this is what decides what the body does --
`POST /api/chat` (`api/chat.mjs`, a standalone Vercel function, not an Express
route: production needs streaming under an RLS-authenticated request, and the
two did not compose). Repo canonical: `ARCHITECTURE.md` §15b.

**None of this section is production behaviour yet.** It lives on the
`decke-agent` branch and is exercised on preview deployments; PR #74 is open and
unmerged at the time of writing. `main` carries none of
`apps/api/src/decke/{ctx,rls,entitlement,meter,focus,grounding,narration,deep}.ts`
or the AI SDK adapter, so production still runs the original ship's cosmetic
tools and nothing below describes what deckpal.app does today.

**The command channel is invisible.** The model never emits animation syntax
into its prose; it calls an `express` tool whose `execute` writes the commands
to a **transient** data part, which reaches the browser and never enters
message history -- there is no token for a half-parsed command to leak
through. `showScreen` uses the same mechanism, onto a closed palette of block
kinds (`screens.ts`) with no field anywhere that carries HTML, a class name, a
style, a URL or a selector.

**Everything he can point at is allowlisted**, not selected: `uiTools.
resolveTarget` only resolves inside `[data-decke-landmark]`, and navigation
only within `ROUTE_ALLOWLIST`.

**Who may talk to him, and how much, is decided on the server, not the
browser** (`/api/chat` had no server-side check at all until 2026-08-21 -- an
ordinary signed-in account got a full model turn billed to the owner's Gateway
key, by asking for one; see DECISIONS.md 2026-08-21, "`/api/chat` had no
server-side entitlement, rate limit or spend cap"). `DECKE_ENTITLED_USER_IDS`
plus the owner gates the route before the body is parsed; a durable daily
meter in Postgres (`decke_usage`, migrations 039/040) caps chat turns and deep
calls separately, checked and charged in one `ON CONFLICT ... DO UPDATE ...
WHERE` statement so two concurrent requests cannot both slip under the cap.
`GET /api/health` reports `deckeEntitlement` (a status, never the ids) and
`deckeLimits`.

**Data access.** He carries the caller's own Supabase JWT -- no service-role
credential exists on this path, and RLS applies to him exactly as it does to
the person he is talking to. `ctx.ts` builds a `Ctx` from that JWT; `Ctx.db` is
**lazy**, checking out a connection only on a tool's first query and releasing
it the instant the call returns (roughly half the 23 tools never touch
Postgres at all -- writes go through deckpal-api). `rls.ts` opens the same
per-request RLS session shape the REST API and MCP server use, and adds a
watchdog neither of those needs: aborts are routine here (the client aborts
the previous stream on every send), and when the socket dies mid tool-call
Vercel freezes the instance with a connection still checked out. On timeout or
abort the connection is **destroyed**, not returned to the pool -- a shared
connection carrying a stranger's RLS claims would be a cross-user leak, a
destroyed one costs one reconnect.

**The connection story.** `api/chat.mjs` is a separate Vercel function from
the Express catch-all, with its own small pool (`PGPOOL_MAX_CHAT`, default 2).
It shares no memory with the main API, so `/api/health`'s live pool census
cannot see it and does not pretend to -- it reports the chat pool's
*configured* size instead (`deckeLimits.chatPoolMaxConfigured`).

**All 23 tools now reach the conversational model, the write half held behind
an approval round trip** (`include: () => true` in `api/chat.mjs`, which is not
"no filter" -- every write is still held). The adapter's read-only default
survives for the sub-agents, and the filter it applies is
`annotations.readOnlyHint` and never the verb in a tool's name (`set_cart`
sounds like a write and only composes a URL; `deck_history` sounds like a read
and can roll a deck back). What needs approval is derived the same way, from
annotations and schema: anything `destructiveHint` always, any real write
always, and a preview never -- being made to authorise something before being
told what it would do is the opposite of the point. The server writes
`dry_run: true` into a preview's arguments explicitly rather than trusting the
tool's default, and only an explicit boolean `false` reads as permission to
write, because `'false'`, `0`, `null`, `''` and a missing field are the values a
model actually produces when it stringifies a boolean.

The hold is the SDK's, not the prompt's, and was verified against the pinned
`ai@7.0.66` rather than read from a changelog: with `needsApproval: true` a
tool's `execute` ran exactly **0 times** while the wire carried
`{"type":"tool-approval-request","approvalId":"…","toolCallId":"call_w"}`. A
denial goes back as an answer rather than a silence, so he can say "alright,
left it alone"; an abort resolves the question as a denial, so pressing stop
with an approval on screen does not park the turn's promise for ever. The prompt
the reader clicks through shows the dry run's OWN output, not his description of
it.

**The answer travels back as the whole tool call replayed with the verdict
attached, and that construction has produced two shipped defects.** The first
sent a bare `{type:'tool-approval-response', …}` part, which `isToolUIPart`
matches on `type.startsWith('tool-')` -- so `convertToModelMessages` read
consent as a call to a tool NAMED "approval-response", and the next leg died in
`standardizePrompt`. The second captured the approval off the wire and dropped
its `signature`; with `DECKE_APPROVAL_SECRET` set (it is, in Production and
Preview) `validateApprovedToolApprovals` throws
`InvalidToolApprovalSignatureError: missing signature` and **every approved
write fails** -- turning the security control on is what broke it, so no test
that ran without the secret could have seen it. Both look identical to a reader:
preview, "Go ahead", an apology, nothing written.

Neither was findable because the logic lived inside a React hook that does its
own `fetch` and its own `supabase.auth.getSession()`. It is now two pure
functions in `apps/web/src/character/host/approval.ts` --
`pendingApprovalFromChunk` and `approvalReplayPart` -- and the separate module
is load-bearing rather than tidy: `useDeckeChat.ts` imports `lib/supabase`,
which reads `import.meta.env` at module scope, so under `node --test` there is
no Vite and importing the hook throws before a single test runs. Exporting from
it would have left the code exactly as untestable as it was when it shipped both
bugs. The tests drive both functions through the REAL `convertToModelMessages`
from the pinned package, and one of them feeds the bug-1 shape in and asserts it
is STILL broken, so an SDK upgrade that fixes it fails the test rather than
leaving a stale explanation behind. Both bugs were re-introduced to check the
tests are load-bearing: 3 red and 2 red.

**Open defect: the model does not currently reach that gate for collection
writes.** Verified against a live preview on 2026-08-22 -- asked to add one
specific card, with the variant named and consent given in the same breath
("Normal variant. Go ahead and do it."), he calls `get_card` and answers
"Confirm and I'll log it?". Zero `log_cards` calls, zero approval requests,
nothing written. It is specific to that tool: `write_strategy_guide`, which also
requires approval, is called readily and does emit a signed approval request. So
the round trip above is the mechanism that exists and is verified at the wire
level -- a signed approval is accepted and the approved tool's `execute`
genuinely runs, falsified by stripping the signature, at which point the leg
dies with `start`, `error`, 2 chunks -- while the collection-write path does not
work end to end. Gate 9 of `scripts/decke-gates.mjs` pins it, and the
investigation is in flight.

**Fabrication is bounded, not cured, and the bound is where the work went.**
Nine defects were found by deploying the branch to a preview and asking it real
questions; none were caught by tests (88 API, 183 web, clean typecheck, CI,
CodeQL and an adversarial review all green) and several could not have been.
They share one shape: **wherever a tool's output cannot answer the obvious next
question, the model fills the gap.** He announced "No Basic Grass Energy in
Pitch Black -- checked the catalog, nothing matches" because he had guessed
`set_id: 'pbp'` and an unknown id was just another WHERE clause; that is the
same claim as the fabrication this whole effort started from, now worse, because
it looks sourced. He drew five card ids the account does not own -- twice, with
different ids each run -- because `collection_summary` returned names and
`cardGrid` requires ids. So the fixes are in the tools rather than the prompt
(and, living in `packages/agent-tools`, reach the MCP front-end in the same
commit): `search_cards` leads its description with what it does NOT match and
says an empty result under an unknown set is not evidence a card does not exist,
`collection_summary` returns ids, `set_progress`'s unknown-id error names the
recovery. A contract gap is findable, fixable and testable; an instruction not
to guess is none of those.

Fixing the reason does not remove the capability, so there is also a control.
`apps/api/src/decke/grounding.ts` collects the card ids tools actually returned
this turn and `sanitizeScreen` drops any grid id that was not among them -- a
Set lookup, no model call, sub-millisecond, chosen over chain-of-verification
and self-consistency on cost for a latency-critical path. With nothing observed
everything passes: it checks for CONTRADICTED ids, not unproven ones. One
consequence worth knowing before touching it: `search_cards` on an unknown
`set_id` returns `fail`, not `ok`, because `grounding.observe` harvests
card-id-shaped tokens from every SUCCESSFUL result and the error message echoes
the model's own guessed id back at it. A guess of `sv1-25` is card-id-shaped, so
through `ok` it would have grounded itself and a grid built on it would have
been waved through.

**He still narrates, and the filter says so.** Asked to add 4000 of a card the
preview emitted `<express><commands>…</commands></express>` as visible prose and
produced zero `data-decke` chunks, so the reaction never fired.
`apps/api/src/decke/narration.ts` strips tool syntax out of visible text; its
stream transform moved there out of `api/chat.mjs` (which keeps only a
`console.warn`) because a Vercel function is untyped, unimportable and driven
only by a live deployment -- and the ordering bugs were in that half, including
a held tail flushed under a literal `id: 'narration'`, a block no `text-start`
ever opened, which a conformant reader drops along with the end of a real
sentence. It is deliberately narrow, anchored on our own tool names in any
namespace and in the `name="…"` attribute form the gate suite caught, so `<b>`
and `10% < 15%` survive. That list is DERIVED from `COSMETIC_TOOLS` in `tools.ts`
rather than written out. It was a hand-written seven while `buildTools` exposed
nine, so a leaked `<journey>` or `<xai:escort>` walked straight past the filter
for as long as those two tools had existed -- no type error, no failing test, and
the only symptom a reader seeing markup in a speech bubble (issue #90).
`tools.test.ts` pins `COSMETIC_TOOLS` to the tools that factory actually returns
and `narration.test.ts` asserts every one of them is stripped in all three
shapes, so a tool cannot be added without the filter learning it. The 23 data
tools and 4 deep tools stay deliberately out of scope: their names are ordinary
English (`decks`, `lists`, `health`, `revert`) and the attribute rule strips a
whole element on a bare `name="…"` match. It also records its own boundary: four of five observed
failures were bare prose (`flyTo [data-decke-goal-switcher] point=true`), which
no pattern catches without also eating sentences he is supposed to say.

The only thing that moved that behaviour was the model. Five prompt rewrites
scored 0/5 each on `flyTo`; the same prompt with the same 34 tools on
`spacexai/grok-4.20-non-reasoning` called it 5/5 with zero narration across 32
turns, so that is the chat model now. `models.ts` keeps the inconvenient half
too -- 7.49x the cost rather than the pricing page's 6.25x (the gap is caching:
98.4% cache-hit against 67.1%), ~340 ms slower TTFT in every scenario rather
than on average, and a restraint regression accepted as a direction by the
owner. Alongside it, `focus.ts` recomputes `activeTools` per step so the first
step shows 24 of the 34 tools (everything but the ten heavy deck-and-list
writes; `log_cards` stays, because "add these cards" is the request the feature
exists to serve) and step two shows all of them. The bisection that motivated
that -- 34 tools narrated 5/5, 23 tools 1/5, 10 tools 3/5, so fewer was NOT
better -- **did not replicate**, and the file says so. It stays because it
removes no capability and costs nothing measurable, not because the numbers are
settled.

**The deep tier.** Four sub-agent tools (`apps/api/src/decke/deep.ts`) give him
an escalation path rather than answering everything with the fast
conversational model: `plan_deck` and `analyze_collection` (Claude, read
tools), `write_strategy_guide` (Claude, read tools plus the one write --
`deck_strategy`, dumb idempotent storage), and `research_meta`
(`openai/o3-deep-research`, **no tools at all**). Escalation is a tool call the
model chooses, not a router in front of every turn, so a call appears in the
log rather than silently answering a hard question with a cheap model.
`research_meta` sends query text -- card and archetype names only, never
collection context -- to that third-party model; holding no tools is the
actual control on it, since the least trustworthy input in the system cannot
become an action if the thing reading it has no action to take. Metered
against `deep_calls` before the sub-agent runs, wall-clocked below the
function's own `maxDuration` (raised 60 → 300 for this reason -- see
DECISIONS.md 2026-08-21, which argues explicitly why this does not reopen the
2026-08-19 decision against raising it for writes), and streamed so a timeout
returns partial findings labelled as incomplete rather than nothing.

_Last updated by Claude Opus 5 on behalf of @cheyras -- 2026-08-27_

## 2026-08-29 — Two agent-layer flows from the agentic pass

**Card rules text**: `get_card` renders abilities, attacks, effect text and
weakness/resistance from the migration-003 tables (`card_ability`,
`card_attack`, `card_matchup`, `card.effect`/`retreat`), making the catalog
the grounding source for rules claims on both agent front-ends (MCP and
Deck-E).

**Battle-log deck inference**: `add_battle_log` with no `deck_id` calls
`POST /decks/log-preview` — parse the pasted log, score it against every
deck's current-version card list (`scoreDeckMatch`: name overlap plus
normalized PTCG Live card codes, both players considered) — and returns
ranked candidates as a pure read (capped at 40 recent decks, per-user rate
limited). The write happens only on a second, explicit call, and Deck-E's
approval card is where the reader confirms. Deck-E additionally gained
turn guards (`apps/api/src/decke/turnGuards.ts`): empty-answer,
truncation, cross-tool error-budget, phantom-action and ungrounded-card-id
detectors wired into the chat loop, each answering a failure mode mined
from the owner's real conversation history (see the repo's
`roadmap/plans/decke-agentic-pass/HISTORY-MINE.md`).

## 16. Billing — a cache in front of Stripe, and a schedule for one question

*(added 2026-09-05; canonical copy in the repo's `ARCHITECTURE.md`)*

`billing_account` (migration 053) is one row per account and is **not a
licence**. There is deliberately no entitlement column: the hosted tier is
pay-what-you-want with $0 a valid permanent answer, and nothing in the product
reads this row to decide what somebody may do.

It holds two unrelated things, which is why the table has a divider in it:

1. **A cache of Stripe.** Amount, status, period end, and a card's brand/last
   four/expiry. Stripe is the source of truth; if the two disagree, this row is
   stale and `stripe_synced_at` says how stale. No money is ever computed from
   these columns — they exist to render a page without a round trip to Stripe on
   every profile load. There is no `amount_owed`, no `paid_through` and no
   invoice history: invoices live in Stripe and are reached through its portal.
2. **When to ask again.** `visit_count` (sessions, not page loads — at most one
   per six hours, counted in SQL), `prompt_last_shown_at`, `onboarded_at`. This
   is per-ACCOUNT rather than per-device on purpose: clearing site data must not
   restart the cadence, and signing in on a phone must not re-ask what was
   answered on a laptop.

**Writes have two paths and both are narrow.** The Stripe webhook
(`POST /api/stripe/webhook`) is mounted on the bare Express app ahead of the
JSON parser — signature verification hashes the exact bytes Stripe sent — and
outside the RLS middleware, since a Stripe delivery carries no session; it runs
as the connection's owning role and writes by customer id. The billing routes
run as `authenticated` and write through three `SECURITY DEFINER` functions that
derive the row from `auth.uid()`. The alternatives — a second pooled connection
per request, or a `RESET ROLE` dance on the request's own client — are
respectively a B2 violation and a way to leave a whole request running with RLS
off.

**Every webhook handler is a full re-sync, not a delta.** Stripe events are not
ordered; an `updated` can arrive after the `deleted` that superseded it. So no
handler reads its event's object — it takes the customer id and asks Stripe for
the current truth. Out-of-order delivery becomes harmless, a missed event repairs
itself on the next one of any kind, and `billing_event` makes a replay a no-op.

**The subscription has no Price object.** A pay-what-you-want amount cannot be a
fixed Stripe Price, so each subscription item carries inline `price_data` against
one Product (`STRIPE_SUPPORT_PRODUCT_ID`). Every invoice then reads "DeckPal
Support $5.00/month" and the dashboard still groups supporters under one product
— unlike the quantity-of-dollars trick, which invoices as "25 × $1.00".

**No card data reaches this system.** The card is typed into Stripe's own
cross-origin iframe (the Payment Element). DeckPal receives a brand, four digits
and an expiry; migration 053 has no column that could hold anything more. See
`SECURITY.md` → Payments.


_Last updated by Claude Opus 5 on behalf of @cheyras -- 2026-09-05_
