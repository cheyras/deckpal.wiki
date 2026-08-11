**Snapshot** -- the living decision log is [`DECISIONS.md`](https://github.com/cheyras/deckscout/blob/main/DECISIONS.md) in the repo. Agents sync this page when appending entries to the repo copy.

# DeckScout — Decision Log

Running log of locked decisions. Each entry: date, decision, who decided, why.
[`ARCHITECTURE.md`](https://github.com/cheyras/deckscout/blob/main/ARCHITECTURE.md) is the synthesis; this file is the audit trail.

---

## 2026-07-24 — Remote access: existing reverse proxy + SSO
**Decided by:** user.
**Decision:** pokedex will be reachable remotely via a route on the existing
public-hostname nginx vhost, gated by the SSO layer — the same pattern the
other services on this host already use. Tailscale will **not** be installed.

**Implications:**
- No new daemon on the host; reuses a proven, already-operating pattern.
- The app binds to localhost / LAN only; nginx is the sole ingress.
- The app itself needs no login of its own — the SSO gate is the auth boundary.
  It must therefore never be bound to `0.0.0.0` on a routable interface.
- LAN access goes through the LAN vhost as usual.
- Requires a new `location` block in both the public and LAN nginx vhosts.
  **Do not reload nginx without asking the user** (other co-hosted services
  depend on it).

## 2026-07-24 — Users: single-user now, multi-user-ready schema
**Decided by:** user.
**Decision:** Ship as a single-user app — no login screen, one collection, one
profile. But every user-owned row (collection entries, lists, decks, profile,
trainer level, pokédex captures) carries a `user_id` FK from day one, seeded
with a single default user.

**Implications:**
- No auth code, no session handling, no user-management UI in any phase.
- Schema and API handlers thread `user_id` through from the start so adding a
  second person later is a config change plus an auth layer, not a migration of
  every table.
- Catalog tables (sets, cards, variants, prices) are global — never user-scoped.
- Do **not** let this leak into the UI as user-switching affordances.

---

## 2026-07-24 — Never run the self-hosted TCGdex API
**Decided by:** lead agent, on measured evidence ([Data Layer](Data-Layer)).
**Decision:** We do **not** run `tcgdex/cards-database`'s API server, in any
phase, even ad hoc. We extract the compiled catalog JSON from the published
image (`docker save` streamed through `tar`, no container ever created) and
import it directly into our own DB.

**Why:** their server statically `import`s all 18 languages' `cards.json`
(161 MB) into an in-memory dict **per cluster worker**, and forks one worker per
core. Measured JSON→object expansion is **6.4×** (27.24 MB → 172.6 MB
peak RSS). Stock defaults would want ~2.5–4.5 GB on a box with ~3.7 GB
available, alongside other co-hosted services.

**Implications:** the [Project Brief](Project-Brief)'s §3a instruction to "stand up a local TCGdex API
container as the upstream" is **superseded** — it is a live hazard,
not merely suboptimal. If it is ever genuinely needed for a one-off, the only
sanctioned form is `MAX_WORKERS=1` + `--memory=1.5g` on port 3702, stopped
immediately after. Extraction is only ~29.75 MB of English JSON, so there is no
real reason to.

## 2026-07-24 — Port block 3700–3709, localhost-bound
**Decided by:** lead agent. 3700 API, 3701 image service, 3702 reserved,
3703 dev server. All bound to `127.0.0.1`, fronted by the existing nginx vhosts.
Verified free via `ss -tln`. (Note: the [Project Brief](Project-Brief)'s Part B port list is stale in both
directions — 3597/4700/5250/9091 are listed as taken but are not bound, while
3600 and 36793 are bound and unlisted.)

## 2026-07-24 — microSD is not the constraint the brief assumed
**Decided by:** lead agent, on measured evidence. **No SSD purchase required.**
TCGdex serves **WebP natively**, so the full English corpus at both resolutions
is **1.87 GB** — not the 20+ GB the brief's PNG-based estimate implied
(`high.png` alone would be 19.2 GB). Measured over 59 random cards spanning
every era. AVIF re-encode was benchmarked and **rejected**: 620 MB saved
for 41 minutes of full 4-core load.

Write wear: the box already writes **6.84 GB/day at idle** (measured over a 180 s
`/proc/diskstats` window). pokedex adds ~55 MB/day steady-state, +0.8%, plus a
one-time ~2 GB ingest. **Wear from this project is not a real risk.**

Image cache: WebP only, both resolutions, eager full warm (43,656 GETs @ 5 rps
≈ 2.4 h), 4 GB cap, LRU eviction on `high` only.

## 2026-07-24 — Stack: match the box, not the brief
**Decided by:** user, at the Phase 1 checkpoint.
**Decision:** Node/TS API + a process manager + an nginx location block, matching
the existing first-party services. The [Project Brief](Project-Brief)'s Python 3.11 + FastAPI and its named
`docker-compose.arm64.yml` deliverable are **superseded**; the deliverable becomes
a process-manager config fragment + nginx config.

**Why:** same operational shape and debugging path as everything else the user
runs; no container memory overhead on a box that recently OOM'd; and it dissolves
the [Project Brief](Project-Brief) Part B constraint 7 (Python 3.13 vs 3.11) entirely. Docker remains in
use on this box only for third-party appliances.

## 2026-07-24 — Database: host Postgres, dedicated DB + role
**Decided by:** user, at the Phase 1 checkpoint.
**Decision:** a dedicated `deckscout` database and role on the existing host
Postgres 17.9, application pool capped at **3** connections. All tuning
role-scoped. **No `postgresql.conf` change and no Postgres restart.**

**Why:** `max_connections` is 20 with 10 already in use by other co-hosted
apps — a 3-connection pool fits with 7 spare, so blast radius is zero. Marginal
RAM 25–35 MB vs ~180–250 MB for a second instance. Postgres also gives the price
time-series range partitioning and BRIN, which SQLite cannot.

**Implications:** pokedex is now coupled to a shared Postgres cluster.
Mitigations: cap the pool at 3 and never raise it without re-checking headroom;
scope every setting to the role; and **backup/restore must cover the `pokedex`
database specifically**, not the whole cluster.

## 2026-07-24 — LAN HTTPS via split-horizon DNS
**Decided by:** user, at the Phase 1 checkpoint.
**Decision:** add a split-horizon DNS entry pointing the public hostname at the
host's LAN IP so the existing Let's Encrypt certificate serves LAN clients,
making the HTTPS URL a **secure context** on the LAN.

**Why:** the plain-HTTP LAN hostname is plaintext, so service workers, install,
and offline are impossible there on every browser — which makes the [Project Brief](Project-Brief)'s PWA
and offline-resilience requirements unmeetable on LAN. This is the cheapest fix:
no new certificate, no new port, no external dependency.

**Implications — this touches shared infrastructure, so treat it carefully:**
- It changes DNS resolution for **every** service on this box, not just pokedex.
- Before changing anything: record how each existing service resolves today, make
  the change, then verify each one still resolves and still serves. Roll back on
  any regression.
- The SSO gate still guards the route; LAN clients will now traverse it too.
  Confirm that is acceptable, or add a LAN bypass deliberately rather than by
  accident.
- Scheduled for the hardening phase, **not** done casually mid-build.

### Related, box-wide (not a pokedex decision)
nginx `gzip_types` is commented out in `nginx.conf`, so JS/CSS/JSON are served
**uncompressed for every service on this machine** today. `gzip_static` is compiled
in; brotli is not. Any fix should be scoped to pokedex's own location blocks rather
than editing the global config — raised to the user as a separate observation.

## 2026-07-24 — Brain DBs fully isolated from the deckscout role
**Decided by:** user. **Done and verified by lead.**
`REVOKE CONNECT ON DATABASE <co-hosted DBs> FROM PUBLIC`, with explicit
`GRANT CONNECT` to each DB's owner so the owners are unaffected. Verified: the
deckscout role now gets `FATAL: permission denied` connecting to either co-hosted DB
(it could before); owners retain CONNECT (`has_database_privilege` = true); both
apps' live connections held at 5+5 unbroken across the change. `datacl` is now
`{=T/<owner>,<owner>=CTc/<owner>}` — PUBLIC keeps TEMP only.

## Phase 2 progress (data backbone)

- ✅ **Task 1 — scaffold + DB.** pnpm workspace mirroring the host API layout; `pokedex`
  DB + non-superuser role on host Postgres; 60 tables / 5 views / 95 indexes from
  `SCHEMA.md`; role-scoped tuning only; `.env` 600 + gitignored; 2 commits on
  `main`. Independently re-verified by lead. Caught + fixed 5 real SCHEMA.md
  defects (2 would have hard-failed: `sync_run.kind` and `list_item.card_id`
  indexes on nonexistent columns; `is_synthesized` undeclared; price_source
  id/code inconsistency; append-only REVOKE is a no-op on an owner-held table —
  needs a trigger later).
- ✅ **Variant-coverage risk RESOLVED** (`research/TCGCSV-VARIANTS.md`). The
  ~6,275-card reverse-holo gap (Call of Legends / B&W / XY / Sun&Moon) is real and
  fillable from TCGCSV `subTypeName` at 89.6–100% join, **zero false positives** on
  controls. Cross-filled rows: `source='tcgcsv'`, `tcgdex_variant_id=NULL`, key on
  `(card_id, variant_kind_code)` so a later TCGdex backfill promotes in place via
  `ON CONFLICT DO UPDATE`. Numeric-join fills count immediately; cleanName-fallback
  fills marked provisional. See `ARCHITECTURE.md` §8.1.
- ✅ **Task 2 — catalog importer.** Whole catalog imported and **independently
  re-verified by lead**: 23,444 cards ✓, 35,719 variant rows ✓ (35,648 upstream − 4
  intra-card exact-dup facet tuples + 75 synthesized), 75 synthesized ✓, all
  `source='tcgdex'`, 0 dupes on `(card_id, variant_kind_code)`, exactly 1 primary
  per card, connections back to baseline.
  - **SCHEMA correction, verified:** `tcgdex_variant_id` is **not** a unique key —
    only **324 distinct values across 35,648 rows** (facet-tuple hash; `"generated"`
    sentinel = 10,296 rows). All three schema passes assumed it was the natural key.
    Repivoted onto `(card_id, variant_kind_code)`, the same key the cross-fill uses.
    Migration 014 dropped the bad UNIQUE and added `source`/`fill_confidence`.
    See `ARCHITECTURE.md` §8 correction note.
- 🔄 **Task 3 — image service :3701 + warmer** (in flight)
- ⏳ **Task 4 — dex importer** (held until catalog import completes; needs `card`).
- ⏳ **Task 5 — price ingest** (TCGCSV + Cardmarket + the reverse-holo cross-fill;
  needs catalog imported for the numeric join).
- ⏳ **Task 6 — offline proof** + two-set end-to-end demo for the user.

## Phase 3 progress (the app)

- ✅ **Task 1 — read API** (`apps/api` :3700, `/deckscout/api/*`). Lead-verified against
  live data.
- ✅ **Task 2 — React frontend** (browse MVP). React 19.2 + Vite 8.1 + Tailwind 4.3 +
  TanStack Router/Query/Virtual. Builds in ~0.4s, 114 KB gzip. Filter/
  sort/goal/view state in the URL (verified round-trip).
- ✅ **Task 3 — collection mutation.** Write endpoints + wired steppers, optimistic
  UI. **Lead-verified the tier arithmetic directly against the endpoints.**

**Phase 3 MVP is functionally complete:** browse (series→set→card→binder) + own
cards + live three-goal progress + search/filter/sort in URL + prices + dex + local
images.

## 2026-07-27 — Deployment (Phase 7, partial): LAN live; HTTPS/remote blocked by a pre-existing SSO failure

**Applied and verified (reversible):**
- **Process manager:** API :3700, image service :3701, sync (cron) — all online and
  persisted (survive reboot).
- **API serves the SPA** (`apps/web/dist` + client-route fallback).
- **nginx LAN vhost:** DeckScout location block added.
- **nginx public vhost** (:443): SSO-gated location block added.

## Phase 2 follow-ups (found during verification, non-blocking)

- ✅ **Task 4 — dex importer** and ✅ **Task 5 — price ingest + cross-fill**, both
  lead-verified against the DB. Cross-fill: 4,285 tcgcsv reverse rows,
  **0 false positives** on control sets; reverse-holo trap proven (`swsh3-136`
  `-holo` prices land on `reverse`); `captured_at` = source stamp not `now()`;
  re-runs add 0. Full catalog now priced:
  **32,948 distinct priced variants across 187 sets**.

## Open — pending Phase 1 research
- **Storage engine** — data-layer research recommends the **host Postgres 17.9**
  with a dedicated `deckscout` DB + role and a pool capped at 3 connections
  (marginal RAM 25–35 MB, vs ~180–250 MB for a second instance, vs ~0 for
  SQLite). **User decision.**
- **Backend language** — the [Project Brief](Project-Brief) says Python 3.11 + FastAPI, but all existing
  services are Node/TS. Leaning Node/TS. **User decision.**
- **Deployment shape** — Docker Compose (a named [Project Brief](Project-Brief) deliverable,
  `docker-compose.arm64.yml`) vs a process manager + nginx (this box's actual
  convention). **User decision.**
- **Fork `pokecollector` vs build clean** — [Prior Art](Prior-Art) verdict is *borrow
  heavily, do not fork, build the shell clean*. Lead agent concurs.

## 2026-07-24 — Sprites are fetched, never committed
**Decided by:** lead agent (flagged by dex research; user may override).
**Decision:** Pokémon sprites and official artwork are pulled at setup time by a
fetch script pinned to a specific `PokeAPI/sprites` commit SHA, into the same
kind of local cache as card art. They are **not** vendored into the git repo.

## Corrections to the [Project Brief](Project-Brief) forced by Phase 1 research

Recorded so they are not silently re-introduced later:

1. **"Main set vs master set" is stale.** pkmn.gg now has *three* goals —
   Complete / Master / Grandmaster. Model three.
2. **"Shinies via extra copies" is wrong.** Species level is driven by *unique*
   cards featuring that species, not duplicate copies. Species association is
   many-to-many (tag-team cards appear under both species).
3. **"Variants: 1st edition / shadowless"** — **Half retracted 2026-07-24.** They
   exist as **composed** names from TCGdex facets.
4. **TCGdex has no batch price endpoint** — pricing is one HTTP request per
   card. This reshapes the sync design and promotes TCGCSV from "redundancy" to
   a primary price path. Source: [Prior Art](Prior-Art).
5. **TCGdex Cardmarket `*-holo` fields mean *reverse holo*, not holo finish.**
   Verified live on `swsh3-136`. Reading them literally ships wrong prices.
6. **"Prefer forking pokecollector"** — verdict is *borrow, don't fork*; its
   variant and price-history schemas are structurally wrong for this brief.
   AGPL-3.0 is explicitly not the blocker for a private single-user box.
7. **"Both prior projects hotlink images"** — false. pokecollector caches into a
   Postgres BYTEA table with no eviction, TTL, or size cap.
8. **"Binder solved twice, don't differentiate"** — solved once, in the
   unlicensed project. The 9-pocket positioned binder is ours to build.

## 2026-07-27 — Feature-complete against the brief (Phases 1–6 + backup/restore)

All verified against the live deployed stack:
- ✅ Phase 4 Lists (dynamic/static/pokédex-binder, read-through progress)
- ✅ Phase 5 Deck builder (engine 27/27 tests; reprint-legality proven correct;
  PTCGL import/export; test-hand; buy-missing)
- ✅ Phase 6 Insights (Trainer Level, collection value USD/EUR, Pokédex 1025-grid,
  profile/showcase)
- ✅ Phase 7 backup/restore + CSV/JSON/PTCGL export

## 2026-07-27 — Split-horizon DNS + backup cron applied

- **Split-horizon DNS DONE.**
- **Backup cron DONE.**

## 2026-07-27 — "All of the above" complete + pristine baseline

Every remaining item done and lead-verified against the live stack:
- ✅ Split-horizon DNS + LAN HTTPS (valid cert) · ✅ nightly backup cron
- ✅ Set imagery filled (326 logos/symbols, series index, set headers)
- ✅ PDF export (deck/list/set checklist) + UI buttons
- ✅ PWA (manifest, SW, offline shell+visited-art, iOS mitigations)
- ✅ Card scanner (perceptual-hash, 21,828-card index, no native deps) + UI
- ✅ Stream overlay (transparent OBS source at /deckscout/overlay)
- ✅ **Demo data zeroed to pristine**

## 2026-07-28 — Collection migrated from pkmn.gg (100% faithful) + catalog gaps modelled

The user's real pkmn.gg collection is imported via an authenticated export. **389 (card,variant)
rows / 835 cards across 23 English sets — 0 in the review bucket.**

## 2026-07-28 — Tier boundary synced to pkmn + prices + runbook (23/23 sets exact)

Result: **23/23 owned sets now match pkmn.gg exactly on Complete + Master + Grandmaster**.

## 2026-07-29 — In-app bug reporter + `fix-issues` skill

Added a **Report a bug** button to the top nav.

## 2026-07-29 — rotom-mcp: MCP server over the deckscout DB (`apps/mcp`)

New workspace app **`deckscout-mcp`** ("rotom-mcp"): an MCP streamable-HTTP server on
**127.0.0.1:3704** giving Claude 14 tools + a `collection://summary` resource.

## 2026-07-30 — snapshot-collection + reconcile cron jobs wired (HTTP to deckscout-api)

The last two daily cron stubs in `apps/sync` are now real: `snapshot-collection`
(21:00 UTC) and `reconcile` (01:00 UTC).

## 2026-07-30 — Rarity sort: canonical rank ladder replaces alphabetical ORDER BY

`RARITY_RANK` maps **all 40 distinct rarities in the DB** to integer ranks.

## 2026-07-30 — Series index: mobile toolbar popover + completion rings

Mobile collapse breakpoint is `sm` (640px), not `nav`.

## 2026-07-30 — Purchase Set → TCGplayer Mass Entry deep links

Mass Entry's real contract verified and implemented.

## 2026-07-30 — PTCG Live export emitted codes Live rejects; fixed with verified vocabulary

Set-code authority stays the vendored JSON.

## 2026-07-30 — Deck intelligence: strategy guides, battle logs, version history
**Decided by:** user (feature + intent), agent (design).
**Decision:** decks now compound intelligence: a markdown **strategy guide** per deck,
**battle logs** (raw PTCG Live pastes, parsed server-side), and **version history** with
non-destructive revert.

## 2026-07-30 — Auth-bounce fix v1 was PWA-incompatible; recovery must navigate to the portal

**Rule:** any auth-recovery path in this app MUST navigate to the SSO portal's login URL
with a redirect parameter (outside the SW's scope), never reload an in-scope URL.

## 2026-07-31 — Battle-log parser: a wins line can carry any sentence prefix + agents can now correct logs

rotom-mcp gained `edit_battle_log` and `delete_battle_log`. SPEC §5 now 21 tools.

## 2026-07-31 — Issues pass + deck buy-missing overhaul (deep links, Missing filter)

Mobile chrome, scanner accuracy improvements, deck buy-missing deep links.

## 2026-08-01 — Local git server is the upstream + CI on every push
**Decided by:** user.

## 2026-08-01 — helmet's `upgrade-insecure-requests` broke LAN-by-IP access

**Decision:** drop only that directive.

## 2026-08-01 — first Ringer swarm: 12 small fixes via review-then-fix worker swarm

12 fixes applied via Ringer orchestration.

## 2026-08-07 — the image cache now documents where every byte came from

**Policy: `source_url IS NULL` ⇔ unknown provenance.** No invented URLs.

## 2026-08-08 — the header search was never wired; a deck card sheet that knows it's in a deck

Added `/search` route. The deck sheet was composed, not forked.

## 2026-08-09 — Privacy scrub for public repo (github.com/cheyras/deckscout)

**Decided by:** user (via agent audit). Removed personal account data,
reverse-engineered API scripts, third-party names, and infrastructure fingerprinting.

## 2026-08-09 — Open-source readiness pass (post-scrub)

**Decided by:** user directive. Security/portability, docs, contributor surface, CI.

## 2026-08-09 — /deckscout nginx cutover (user approved)

Both vhost fragments now route `/deckscout/*` with a permanent `301` from legacy
`/pokedex/*`.

## 2026-08-09 — Original app icons (user approved)

Replaced trademark-bearing icons with original artwork.

## 2026-08-09 — Original single-host deployment decommissioned, host-specific machinery removed

Pivot to a Vercel + Supabase cloud-first, open-core direction.

## 2026-08-09 — Cloud pivot: Vercel + Supabase, multi-user RLS, open core (user directive)

**Decided by:** user. DeckScout is no longer a self-hosted personal project: it is an
**open-core platform**, cloud-first on Vercel + Supabase, fully multi-user, heading
toward a paid subscription. Forks can self-host the open core on plain Postgres.

**What landed:** host-specific machinery purged; migrations 020 (BIGINT->UUID owners)
and 021 (Supabase-only: RLS on all 56 tables); Vercel catch-all entry; JWT auth
middleware; per-request RLS context; SPA auth; docs rewritten.

## 2026-08-09 — Cloud connection day: Supabase wired, data migrated, deckscout.io live

Full cloud deployment completed: Supabase project wired (migrations 001-024,
buckets, RLS verified), owner data migrated + integrity-verified (bit-for-bit,
one singleton gap healed via ON CONFLICT DO UPDATE), ES256/JWKS auth finding +
fix, Vercel deploy (3 build fixes: TS7 builder crash prebuild, vercelignore
anchoring, dynamic base), login reload-loop root cause + fix, deckscout.io wired
(Supabase auth URLs updated), bug reporter live with private mapping,
open-signups decision. Follow-ups: custom SMTP before real signups,
Vercel-GitHub login connection for auto-deploys.



## 2026-08-10 — Public marketing landing at `/` for logged-out visitors

`/` used to redirect straight into the app. It now resolves three ways:
self-host keeps that old behavior (no signup flow to send a CTA to); cloud with
a persisted Supabase session still redirects to `/series`; cloud with no
session renders a new marketing `Landing` route. The session probe runs in
`beforeLoad` rather than an effect, so a signed-in user never sees a flash of
marketing on their own homepage. The landing is added to both public-path
allowlists (`RootComponent` and `AppShell`) to avoid the same 401 → redirect →
reload loop `/auth` hit on 2026-08-01 — verified with Playwright: zero
`/api/*` requests on a logged-out load. The five product illustrations are
DOM/CSS/SVG built from existing design tokens, not screenshots or card art —
no Pokémon character names or Poké Ball/wordmark, with a trademark disclaimer
in the footer. Motion is one IntersectionObserver plus CSS transitions, fully
neutralized under `prefers-reduced-motion`. Shipped with no image bytes (the
imagery lane was blocked on a Vercel billing precondition) — `MarketingImage`
unmounts on load error so nothing renders as a broken image. `/auth` also
gained a `?mode=signup` param for the landing's CTA.

## 2026-08-10 — Landing copy quotes English-only catalog counts, not raw table counts

The landing shipped quoting the raw catalog totals — 23,444 cards / 40,107
variants / 218 sets / 21 series — but the app's own series index reports 20
series, because `GET /api/series` excludes Pokémon TCG Pocket (`tcgp`), a
separate digital game whose 15 sets / 2,480 cards aren't browsable anywhere
in the product. Quoting the raw figures would overstate what the app actually
covers by ~12% and be falsified on the first click in. Landing now quotes the
English-only figures instead: 20,964 cards, 37,627 printings, 203 English
sets, 20 series, 1,025 Pokédex species, verified against the live Supabase
DB. If TCG Pocket is ever surfaced as browsable, four numbers in
`Landing.tsx` and three in `index.html` need revisiting together.

## 2026-08-10 — The auth surface is a product surface: /auth polish, reset, change-password, /signed-out

Cloud DeckScout shipped with a bare sign-in/sign-up screen and nothing else —
no password reset, no way to change a password from inside the app, Sign out
dumped you back at the login form, and GoTrue's raw developer error strings
("Invalid login credentials") rendered verbatim. Auth was rebuilt to the
landing page's visual bar: `/auth` now keeps its mode in the URL
(`?mode=signup`, `?mode=forgot`) so the CTA, toggle, and browser history
can't disagree; `/auth/reset` and `/signed-out` are new, cloud-only routes;
Profile gained an Account card for changing password; and `lib/authErrors.ts`
maps GoTrue error codes to one actionable sentence — raw API strings never
reach the UI. Password policy (min length 6, no required character classes,
2 emails/hour rate limit) was read from the Supabase Management API rather
than assumed. Recovery-link handling accounts for a real auth-js race —
`PASSWORD_RECOVERY` fires on a `setTimeout(0)` that React can miss — by
treating any session on `/auth/reset` as permission to set a new password.
`isPublicPathname` in `landingRoute.ts` now owns the full public-path set for
all three call sites (RootComponent, AppShell, `handle401`), closing the
class of bug that caused the 2026-08-01 auth-bounce loop. Two bugs found
while verifying: Profile's Sign-out row could collapse into the banner and
become unclickable when the insights query failed (fixed with
`min-h-[96px]`); the landing's drifting hero glow was made static behind the
auth forms.

## 2026-08-10 — Cloud image tier: lazy cache-on-demand out of Supabase Storage

Card art and set imagery never got a cloud image service — self-host answers
`/deckscout/images/*` from a local WebP cache (`apps/images` :3701), but on
deckscout.io every image URL fell through the SPA's catch-all rewrite and
returned `200 text/html` (the index shell) for every `<img>` on every page,
silently. The user chose lazy cache-on-demand over a 2.1 GB up-front
backfill: a new serverless function (`api/images.mjs`) now fills a public
Supabase Storage bucket (`card-art`) on demand — HIT redirects (302) to the
object URL with a one-year immutable cache; MISS fetches from the recorded
`source_url`, writes bytes + manifest row, then redirects; FAIL serves the
existing ~1 KB placeholder for cards or 404 for set art — an image URL must
never answer with HTML again. Path validation (`parseImagePath`) is the same
allow-list `apps/images` already used, with 29 tests wired into CI. The pure
path/cache-key/content-type logic moved into a new shared package,
`@deckscout/storage`, so disk and object tiers can't drift. Writes are
idempotent (`x-upsert`, unique constraint on `relative_path`) so racing cold
requests are safe — verified with six parallel requests producing one intact
object. Existing manifest rows are not rewritten when the cloud copy differs
in size from the disk copy (upstream re-encodes), which is accepted as a
known imprecision pending a `tier` column. A full 2.1 GB backfill remains
available and cheap (object key = relative path) but is gated on Supabase Pro
($25/mo, 100 GB) since Free's 1 GB can't hold the corpus. Noted, not fixed:
the service worker's image cache doesn't engage on cloud because of a
base-path mismatch.

## 2026-08-10 — Image tier, round two: sprites, extension fallback, targeted backfill

Follow-up to the lazy image tier, prompted by the owner noting sprites still
weren't served and card art was still missing in places (e.g. the Pitch
Black set logo). Three fixes: (1) Pokédex sprites now fill from the pinned
`PokeAPI/sprites` commit into the bucket — deliberately given no per-file
manifest row (the tree's provenance is the pinned SHA, not ~4,100 duplicate
rows), with a test that fails if the SHA drifts between the fetch script and
the path builder. (2) A `.webp` 404 is no longer treated as proof an asset
is gone — TCGdex re-encodes and can serve `.png` at the same base (confirmed
for the Pitch Black/me05 set logo, 131 KB PNG). The cold fill now walks
`.webp → .png → .jpg` on 404 and records the URL and content type that
actually served bytes, so a PNG is never stored under a lying `.webp` name.
(3) `storage-backfill.mjs` mirrors local-cache subtrees straight into the
bucket by relative path: `--prefix sets` uploaded all 326 logos/symbols
(3.70 MB), and `--prefix images --missing-source` uploaded the 1,854 cards
(~121 MB) whose art exists only on the Pi with no recoverable upstream URL.
Remaining gap: 1,346 (card, quality) pairs have no manifest row and no
upstream asset at all — concentrated in `tcgp/B2a`, `sv/mfb`, and the twelve
Trainer Kit sets — because TCGdex simply hasn't published art for those
cards yet; they render the placeholder correctly and need a future catalog
re-sync, not a backfill.

## 2026-08-10 — Page-load perf: kill the per-tile N+1 and the round trips nobody counted

The owner's complaint was that every page felt slow. Measured against prod
(commit `f9358de`), the DB round trip alone cost ~90 ms and most routes were
paying for far more of them than anyone had counted — an authenticated
`/api/` index that touches no table cost 270 ms more than the unauthenticated
one purely from overhead. Four fixes: (1) the per-request RLS wrapper
(`BEGIN` / `set_config` / `SET LOCAL role`) was three sequential round trips;
collapsed into one batched statement. (2) `GET /cards/:cardId` ran ten
sequential queries disguised as a `Promise.all` — under `SUPABASE_MODE` all
queries share one pooled connection, so node-postgres serialized them anyway
(confirmed by prod's own deprecation warning); folded into one statement of
independent subqueries, ten round trips to two. (3) `GET /series` fanned out
to ~21,000 rows before a per-row LATERAL that couldn't be memoized, costing
661 ms (20,968 loops per `EXPLAIN ANALYZE`); aggregating counts in a CTE
first dropped it to 46 ms. (4) The set page fired one `GET /cards/:id` per
rendered tile just to read owned quantities — up to 18 extra requests,
~900 ms each, blocking until the set response landed; `GET /sets/:setId`
now returns each card's variants with quantities inline. Measured page-load
results (Playwright, cold context): the set page's LCP went 2416→1180 ms at
desktop width and its `/api/` request count went 18→2. All four fixes were
verified against prod field-by-field with zero unexpected diffs. Found but
explicitly NOT fixed here (needs a migration and the owner's call):
`user_set_progress` has RLS with a SELECT-only policy, so every collection
write 500s on cloud — the root cause resolved two entries later, in
migration 028.

## 2026-08-10 — One manifest row described two physical copies; `image_object` splits them

Follow-up to the cloud image tier: the same `image_asset` row was being
asked to describe both the disk-tier bytes (what TCGdex served when
originally warmed) and the object-tier bytes (what TCGdex serves today,
which can differ in size after a re-encode) — one field, two truths,
whichever writer touched it last won. Migration 025 adds
`image_object(cache_key, tier, byte_size, content_type, etag, stored_at)`,
one row per physical copy, FK'd to `image_asset` so a stored copy with no
provenance record is unrepresentable. `image_asset` keeps its original
physical columns as the historical record of the first copy. `manifest:check`
gained a `--object-store` mode that reconciles `image_object` against a real
listing of the bucket — the first time bucket/manifest agreement became
falsifiable on the cloud side rather than taken on the manifest's word.
Backfilled 47,924 disk-tier rows (each one measured, never copied from the
old column, so the check retains the ability to notice divergence) and 2,835
object-tier rows from the bucket's own metadata. Two upstream facts found by
probing: Supabase's upload API returns no ETag header, but the object's
served etag is provably the MD5 of its content (verified against all 1,854
backfilled objects), so the choke point hashes bytes locally instead of a
HEAD round trip; and the upload helper had no retry/backoff, so a bulk
mirror at 6 parallel uploads (already past Supabase's throttle) silently
dropped assets — fixed with exponential backoff, a 13/13 re-run confirming
it.

## 2026-08-10 — The 1,854 unrecoverable card images, and an audit of how they arrived

1,854 `image_asset` rows have `source_url IS NULL` — their canonical TCGdex
URL 404s, so the cloud lazy fill can never recover them (121.01 MiB, 927 low
+ 927 high). Investigating found the bytes already sitting in the bucket: an
out-of-band run of the now-superseded `storage-backfill.mjs` (from another
concurrent session) had uploaded all 1,854 directly, bypassing the
`image_object` choke point. Rather than trust that, every one was audited:
all 1,854 object sizes matched their on-disk file, and all 1,854 local-file
MD5s matched the object's stored etag (Supabase's etag is a content MD5) —
nothing needed re-filling, and zero objects were found outside the expected
`images/`/`sets/`/`sprites/` prefixes or lacking a manifest row.
`scripts/storage-backfill.mjs` was left in place rather than deleted, since
it belongs to a concurrent session's committed work — deleting a peer's code
was escalated rather than assumed. It's since been formally superseded by a
module command, `pnpm --filter deckscout-images storage:backfill`, proven
idempotent and resumable. Also corrected a prior report: Supabase Storage
objects were flagged as serving `cache-control: no-cache` — that's a
HEAD-request artifact of the public endpoint, not a real header; GET on the
same object in the same second returns `public, max-age=31536000`. Nothing
was re-uploaded to fix a non-bug.

## 2026-08-10 — 028: `user_set_progress` had RLS on and no write policy; every collection write 500'd on cloud

Root cause of issues #18/#19 (reported through the in-app bug reporter):
migration 021 enabled RLS on `user_set_progress` with a SELECT-only policy,
because the table reads as a derived cache rather than user-authored data.
But it's rewritten on every collection mutation via
`recomputeSetProgress()`'s `INSERT … ON CONFLICT DO UPDATE`, run as the
`authenticated` role — with no INSERT policy, Postgres rejected it
(`42501`), so increment/decrement/set-quantity/have-toggle all 500'd: the UI
painted its optimistic count, the request failed, the count reverted.
Migration 028 (`@supabase-only`) adds the missing INSERT and UPDATE
policies, both scoped `WITH CHECK (auth.uid() = user_id)` so a user can't
write or retarget another user's progress row. Verified in production
against a throwaway confirmed user: every write path returned 2xx and was
read back in a separate request (increment/decrement/set-quantity/have-toggle
all confirmed), and a counterfactual run against the pre-028 RLS state
reproduced the exact rejection. A sibling audit checked every other table an
`authenticated`-role request can reach for the same gap (RLS on, write
policy missing) — none found; `collection_event` and `bug_report` are
correctly scoped, and `user_profile`/`app_user` rows are only ever written
by a SECURITY DEFINER trigger, not application code.

## 2026-08-10 — MCP goes multi-user: per-user personal access tokens at /mcp

rotom-mcp (21 tools, previously single-user behind a shared key) is now
served to any signed-up user at `https://deckscout.io/mcp`, authenticated
per-user by a personal access token — self-host keeps the old shared-key
process unchanged. Migrations 026/027 add `api_token` (user_id, token_hash,
prefix, timestamps). The raw token (`dsk_` + 32 CSPRNG bytes) never touches
the DB — only its SHA-256 is stored (not bcrypt/argon2, deliberately: the
secret is machine-generated with no dictionary to stretch against, and the
lookup sits on every tool call's hot path). The raw value is shown exactly
once, at creation. Each request resolves token → user_id → an RLS-scoped
transaction (`SET LOCAL role = 'authenticated'`, claims set to that user),
so every tool has two independent locks: its own `WHERE user_id = $1` and
migration 021's row-level policies underneath it. The token can be supplied
as a header or as the last path segment of the URL — researched against
current Anthropic docs rather than memory, since claude.ai's header-auth
support is still beta/allowlisted; the path form is undocumented territory
but disclosed honestly in the UI as "this whole URL is a password." Two real
bugs surfaced during the tool audit: `ctx.userId` had been
`Number(app_user.id)` — NaN on every deployment since the column became a
UUID in migration 020 — and `Ctx.pool` was typed as `pg.Pool`, which
prevented running tools on a per-request RLS client; both fixed. Isolation
was proven adversarially in production: a throwaway user's token, given the
real owner's deck/battle-log/variant ids explicitly as arguments, failed
closed on all ten attempted cross-user writes/reads with "No deck" rather
than a permission error — the row is invisible, not merely unwritable. The
owner's 7 decks, 30 battle logs, 426 collection items were unchanged after
the adversarial run.

## 2026-08-10 — Landing imagery shipped, libpq `sslmode` semantics, `storage-backfill.mjs` removed

Three independent fixes in one session. (1) The marketing landing's imagery
shipped: 18 Flux-2-Pro candidates ($0.83 via Vercel AI Gateway, not to be
regenerated) were reviewed and one per asset picked, producing 23 optimized
derivatives (~800 KB total, 87 KB actually downloaded at 1440px). Two traps
found while wiring it up: `.vercelignore`'s blanket `*.webp`/`*.avif` rules
(meant for the image cache) were silently dropping every marketing asset
from the Vercel upload — a deploy would 404 into the CSS fallback with a
green build; fixed with the same negation pair `.gitignore` already carried.
And `.gitignore` negations were verified by `git check-ignore`'s exit code,
not its printed text, since a matching negation still prints a rule. (2)
`packages/db/src/pool.ts` was implementing pg's `sslmode` semantics, not
libpq's — pg maps `prefer`/`require`/`verify-ca`/`verify-full` all to
full-verification TLS, so the exact command DEPLOYMENT.md told operators to
run against Supabase died with "self-signed certificate in certificate
chain". `pool.ts` now derives `ssl` itself to match libpq exactly (`require`
encrypts without verifying unless `PGSSLROOTCERT` is set; only
`verify-ca`/`verify-full` verify), and an unrecognized `PGSSLMODE` now
throws instead of pg's previous silent fallback to plaintext. Proven on all
four sslmode paths against real Supabase and local Postgres connections. (3)
`scripts/storage-backfill.mjs` (the one that bypassed the `image_object`
choke point, per the unrecoverable-images entry above) was deleted now that
the supported module command fully supersedes it; DEPLOYMENT.md and the
manifest-check diagnostic no longer reference the deleted file.

## 2026-08-10 — One accessor for "who is the current user" (self-host regression)

The cloud pivot (commit `730339c`) rewrote ~30 routes from
`await defaultUserId()` to `req.user!.id`. Correct in cloud, but
`authMiddleware` is deliberately a no-op in self-host (the reverse proxy is
the auth boundary), so `req.user` was `undefined`, the `!` erased at compile
time, and `undefined` went straight into `WHERE user_id = $1` —
`/insights/overview` and every collection/deck write 500'd, and nothing
caught it because CI runs only pure suites and the one route that kept a
fallback (`/tokens`) kept working, making the breakage look partial. Fixed
with a single seam, `apps/api/src/identity.ts`: a `resolveIdentity`
middleware settles identity once per request (verified credential wins; no
credential + Supabase configured → 401, no fallback; no credential + no
Supabase → the single local user), and all 50 `req.user!.id` call sites
across 10 route modules now read `currentUserId(req)`, which returns a real
string or throws rather than ever handing SQL an `undefined`. A second,
unrelated defect surfaced while chasing test failures: migration 020 added
`deck_version.user_id`/`battle_log.user_id` as NOT NULL with no default, but
no writer was updated to supply it, so every deck create/edit/revert and
battle-log write violated the constraint — on both self-host and cloud
equally, just never exercised on cloud since existing rows predated the
migration. Fixed by having `recordDeckChange` read `user_id` off the owning
deck row. A pure CI test (`identity.test.ts`, no DB) now scans route sources
and fails the build if `req.user` is ever reached for directly again,
mutation-tested by reintroducing the bug and confirming CI goes red.
`test:collection` went from 34/52 passing to 66/66.

## 2026-08-10 — The deck/battle-log cloud fix, verified through a real session; and #17: the bug reporter's screenshot had three independent breaks

Two unrelated pieces of work in one session. Part 1: the previous entry's
`deck_version.user_id`/`battle_log.user_id` fix had never been exercised
against the cloud database through a real session. A throwaway confirmed
user was driven through the deployed app (create deck → add cards → log a
battle → edit → revert): zero 500s, zero console errors, and Postgres
confirmed a populated `user_id` on every resulting row, with the
version-bump/revert semantics behaving as documented. Part 2, issue #17: the
in-app bug reporter's promised screenshot had been shipping as "Screenshot
omitted" for reasons that turned out to be three stacked client-side
defects, each invisible until the one before it was fixed. (1) html2canvas
1.4.1 predates CSS Color 4 and can't parse the `oklab()` color functions
Tailwind 4 compiles `/opacity` utilities to — fixed by switching to the
maintained `html2canvas-pro` fork. (2) With that fixed, card art (fetched
same-origin but 302-redirected cross-origin to Supabase Storage) tainted the
canvas, since html2canvas decides CORS mode from the request URL rather than
the final origin — fixed in the `onclone` hook by inlining every image as a
`data:` URL before capture. (3) With inlining in place, images already
`no-cors`-cached by the page's own `<img>` tags failed a subsequent CORS
re-fetch — fixed by routing the capture's re-fetch through a distinct
`?bugshot=1` marker URL. Also: the capture's silent `catch {}` was replaced
with logging, since it was the reason #17 could only be reported as "no
longer works" with no visible cause. Verified end-to-end: a report filed as
a throwaway user produced a real issue with an attached screenshot showing
actual card art, at both 1440 and 390px.

## 2026-08-10 — The catalog was never refreshed, and could not have been

Issue #21 reported a missing Binacle (#087) in MEP Black Star Promos, and
guessed it wasn't the only gap — it wasn't. `data/catalog/en/*.json` was a
point-in-time extract pulled 2026-07-24 and never refreshed since; both
local and cloud databases agreed exactly because both were faithfully
importing the same stale file. Against current upstream, the snapshot was
short 222 card ids; 102 of those were genuinely missing cards (not renamed
ones) across six sets — 29 in each of two HS Trainer Kits, 29 in MEP itself,
11 in an SM Trainer Kit, 3 in SWSH promos, 1 in Aquapolis. The catalog
hadn't simply gone stale, it was un-refreshable: two latent importer defects
each aborted the entire import rather than skipping a row. (1) Upstream had
silently re-keyed four Trainer Gallery subset ids (`swsh9.5tg`→`swsh9tg` and
three siblings) without renaming — the importer's upsert-on-`(series_id,
tcgdex_id)` treated the re-keyed set as new and collided with the old row's
still-held unique slug. (2) Retired variants keep their `sort_order`
forever, so the first time upstream reshuffled a card's variant order, a
live variant collided with a dead row's slot at COMMIT time (5,081 retired
rows across 77 sets, 847 colliding). Both were fixed in
`apps/sync/src/catalog/import.ts`: renames are detected and re-keyed in
place; retired variants are parked above the live sort range rather than
pruned, since collection/deck/list rows point at `card_variant` and an
import must never destroy user-owned data. Cloud went 23,444 → 23,546 cards
with zero orphaned collection rows. `scripts/refresh-catalog.sh` now encodes
the whole runbook, but there is still no automation — the sync stub for
`catalog` is a no-op with no scheduled workflow, which is exactly why this
rotted for 2.5 weeks before surfacing as a bug report rather than a sync
log. Known follow-up: the four re-keyed sets left 240 `image_asset` rows
stranded under the old set path, serving placeholders for 120 Trainer
Gallery cards.

## 2026-08-10 — Profile photos: a public avatar bucket, a random key, and a B1 exception that is written down

Feature requested through the bug reporter (issue #14). Users can
upload/replace/remove a profile photo; bytes live in a new public Supabase
bucket (`user-avatars`) under a random 32-hex-char object key — not derived
from the user id, since a public bucket with a derivable key would let
anyone enumerate accounts by probing. Public rather than private/signed,
since the header chip renders on every page load and a signing round trip
there wasn't worth it. Uploads are validated by magic bytes (never the
client's Content-Type or filename) and re-encoded server-side to 256×256
WebP with `sharp` — which is simultaneously the real content check (a
polyglot can't survive decode→resize→re-encode), the privacy fix (strips
EXIF/GPS from phone photos before storing in a public bucket), and a size
win (178 KB test PNG → 9.2 KB). Body cap is 3 MB, under Vercel's 4.5 MB
function limit, so rejections carry our own error rather than a bare
platform 413. Provenance is a documented exception to contract B1: avatars
get their own record (migration 029, on `user_profile`) rather than an
`image_asset` row, because `image_asset` is world-readable (would leak
every user's key), participates in `manifest:check --object-store` (would
read as permanent drift) and has LRU-eviction semantics that don't apply to
an avatar. Found and fixed while building it: `user_profile` had no INSERT
policy (rows are normally created only by the signup trigger), so a missing
profile row would make an avatar UPDATE silently affect zero rows and orphan
the uploaded object — migration 029 adds the policy. Account deletion
cascades cleanly through Postgres but does not reach Storage, confirmed by
deleting a throwaway account and finding its avatar object still in the
bucket — a manual, deliberately-not-scheduled reaper query exists for this.
Self-host has no object store, so the feature answers `enabled:false` and
renders no UI at all rather than failing halfway.

## 2026-08-10 — The hosted card scanner matched nothing: it died at `spawn magick` (#20)

Issue #20: the scanner detected nothing at all on a deployed session.
ARCHITECTURE.md had parked the scanner on grounds of its in-memory hash
index being incompatible with serverless — true, but not what users were
hitting. Every scan was dying at the decode step: the scanner shelled out to
`magick` (ImageMagick), which doesn't exist on a Vercel function, so every
scan since the cloud pivot failed 100% of the time with `spawn magick
ENOENT`. It read as "not detecting anything" rather than an error because
the live camera loop silently swallowed non-abort errors by design (to
survive transient blips) — now it stops and surfaces a message after three
consecutive failures. Fixed by decoding with `sharp` (ships prebuilt
binaries for both deployments) and matching in SQL against Postgres's native
`bit_count`, rather than an in-memory index — meaning the scanner is no
longer parked at all. But `sharp`'s grayscale field isn't bit-identical to
ImageMagick's (measured 0–9 bits off, median 2, against a 9-bit threshold),
so this forced a full re-index of all 22,652 hashes under a new algorithm
version (`dhash8v3`), guarded by an `algo` column so a half-migrated index
can under-report but never mis-report matches. Two Postgres-specific perf
traps found and fixed: bytea has no native XOR (only `bit` does — a
generated `bit(64)` mirror column cut per-probe cost from 190 ms to 64 ms),
and an unfenced query parameter isn't a plan-time constant, so the probe
hashes needed a `MATERIALIZED` CTE to avoid re-converting per row. Live:
22,652 rows × 34 geometry probes in 69 ms server time. Threshold
re-validated against 389 degraded test scans (re-encode, tilt, keystone,
glare) plus 5 synthetic no-card frames: p95 distance to the correct card is
9, no junk frame scores below 10, so threshold 9 holds at a 96.9%
correct-scan match rate. Upload path also fixed to handle iOS HEIC and
oversize bodies via client-side canvas re-encoding. Known gap: 120 Trainer
Gallery cards still carry stale v2 hash rows and are excluded from matching,
pending the same set-rename re-key logged below.

## 2026-08-10 — Re-keying stranded card art, and scheduling the refresh that prevents it

Closes the two follow-ups left by the catalog-refresh entry above:
upstream's silent rename of four Trainer Gallery subset ids
(`swsh9.5tg`→`swsh9tg` and three siblings) had stranded 240 `image_asset`
rows (120 cards × two tiers) under the old set path, all with `source_url IS
NULL` — those bytes were originally warmed from pkmn.gg because TCGdex never
had them, so a re-warm would have deleted the art rather than restored it.
Decision: re-key the rows in place rather than refetch. Supabase Storage's
server-side `/object/move` renames without moving bytes, preserving the
measured size/etag; the disk tier uses `fs.rename`. `cache_key` (a derived
path, not an identifier) had to change too, requiring an
insert-new/repoint-children/delete-old sequence inside one transaction,
since `image_object`'s FK cascades on delete with no ON UPDATE action.
Verified 240/240 on both tiers with byte-identical row snapshots before and
after; `manifest:check` and `manifest:check --object-store` both came back
clean. Cloud cards with no art dropped from 894 to 774 — the remaining 774
are genuinely absent from both tiers (upstream 404s on all three
extensions), a third-party-sourcing problem, not a mirroring gap. Second
half: added `.github/workflows/catalog-refresh.yml`, Sundays 04:30 UTC plus
manual dispatch, turning the sync stub that let this rot for 2.5 weeks into
a real scheduled job. It calls the existing `refresh-catalog.sh` rather than
reimplementing extraction, and a rename is now a deliberate job failure (not
swallowed) so a future re-key can't recur silently behind a green run — the
importer prints the exact `rekey:set` commands needed. Not executable-tested
(no `act`/`actionlint` on this box) but the underlying pipeline was run
end-to-end locally as a clean idempotent no-op, and the rename/crash/
unconfigured branches were exercised against crafted inputs. Owner still
needs to add five DB secrets to GitHub Actions before the workflow can run
for real. Flagged, not fixed: two PTCGL deck-import alias files still
reference the old pre-rename set ids — left for a separate lane.

## 2026-08-10 — Dark-inked set logos: measuring which ones vanish, and plating only those (#16)

Report from /series on a 428px iPhone: the Pokémon Organized Play logo
renders as a bare Poké Ball, because its black wordmark disappears against
the dark `#282d38` surface — not a missing asset, a rendering problem, and
not unique to POP: most TCG set logos are inked for white cardboard and any
of them can lose their wordmark on a dark UI. Needed a rule, not a one-off
asset swap. Two candidate detection metrics were tried and rejected on
evidence — alpha-weighted mean luminance and light-vs-dark structure ratio
both false-positived on Mega Evolution Pitch Black and Destined Rivals,
which read perfectly despite being dark overall. The metric that held:
composite each logo onto the surface color, mark every pixel whose
max-channel color distance from the surface clears 27%, dilate that legible
mask by 2px (so outlined dark ink reads as legible, only truly isolated dark
ink counts), and score the fraction of ink falling outside the mask.
Chromatic distance rather than luminance was essential — a luminance test
wrongly condemned every red/magenta wordmark (Team Rocket, Lost Origin) as
unreadable. Flagged at ≥0.25 against all 157 cached logos: 20 sets, all 9
POP variants, 8 black-star promo sets, plus `base4`/`gym2`/`ex8`. Computed
offline by `scripts/set-logo-contrast.sh` into a static id list — no
per-request image analysis. Flagged logos render inside a new off-white
plate (existing `--color-surface-on-light` tokens); a universal plate for
every logo was rejected because it would have broken the lightest logos in
the catalog (e.g. Silver Tempest's near-white wordmark). Verified locally at
1440/428 with a pixel diff showing changes confined to the POP card only;
not verified on deployed deckscout.io, since /series sits behind Supabase
auth and this agent had no account.

## 2026-08-10 — The McDonald's mark was a trademark we drew ourselves (#15)

The McDonald's Collection card on /series rendered a hand-authored SVG of the
McDonald's Golden Arches in McDonald's brand yellow — app chrome reproducing a
third-party corporate trademark, the same exposure the Poké Ball / POKÉMON
wordmark icons were replaced for. It existed because **TCGdex publishes no logo
for any of the twelve McDonald's Collection sets in any of its fourteen
languages** (CDN 404s on `en|univ/mc/<set>/logo`), so `card_set.logo_url` is
empty and the `rep` LATERAL left the series with no mark.

The fallback ladder was walked and both rungs rejected on trademark grounds, not
availability: pokemontcg.io's `mcd*` "logos" are byte-identical across nine sets
and are McDonald's *corporate* logo used as a placeholder; Bulbagarden has
genuine per-year product logos ("Match Battle" 2022, "Dragon Discovery" 2024)
for two of twelve, under a fair-use trademark tag. **The line: a set's own logo
as published by the catalog source is nominative use; the brand owner's
corporate mark is not, however obtained.**

Resolved with the real TCGdex set *symbol* (`univ/mc/2021swsh/symbol`, already
warmed in both tiers with provenance) shown on the series card's white tile, a
`rep`/`repHasLogo` change so logo-less series fall back to their rep set's
symbol (Trainer kits benefits too; 17 logo-bearing series unchanged), and a
typographic year tag (2011 … 2024) for the sets with no symbol. No image bytes
added; `manifest:check` clean on both tiers.

## 2026-08-10 — The deck lane also had the swsh*.5tg rename stranded (#21 sibling)

Sibling fix to the set-rename re-keying above: the deck-import data files
(`ptcgl-set-alias.json`, `banlist-expanded.json`) still mapped the four
PTCGL Trainer Gallery aliases (`BRS-TG`/`ASR-TG`/`LOR-TG`/`SIT-TG`) to the
retired `swsh9.5tg`-style ids — a separate reference the earlier image
re-key pass had missed. Reproduced the real bug through the actual resolver:
parsing a decklist line like "1 Flareon BRS-TG 1" silently resolved to the
wrong card (a Scarlet & Violet promo Flareon) via the name-only fallback,
with no warning, because the exact-match and name-in-set steps both no-oped
against a set id that no longer existed. Fixed by re-keying all five stale
references (four aliases plus one banlist entry) to the current ids;
verified the same decklist line now resolves correctly. Requires a rebuild +
redeploy of `deckscout-api` to reach production — not done here since
another lane had `apps/api` mid-edit — left for the orchestrator to
sequence. Added a pure regression test that pins the four aliases and
sweeps every set reference in the alias table and all banlists for a
reappearance of the retired ids, so a future upstream re-key of this kind
fails CI instead of silently mis-resolving a decklist.

## 2026-08-10 — The catalog goes public, and the leakage audit that made it safe

Owner-approved product change: logged-out visitors can now browse the whole
catalog on deckscout.io (series, sets, cards, search, Pokédex) while
everything per-user — collection quantities, completion percentages, lists,
decks, battle logs, insights, scanner, profile, bug reports, MCP tokens —
stays gated exactly as before. The hard part wasn't routing, it was that
catalog responses had quietly grown per-user fields over time (`/series`'s
completion rollup, `/sets/:setId`'s per-card ownership, the Pokédex's
capture/level state) — opening those routes naively would have leaked
whichever user the route happened to resolve to an anonymous visitor. Three
independent layers now sit between an anonymous request and anyone's
collection: a new `optionalUserId()` accessor (distinct from the existing
`currentUserId()`, which still throws for a real user-scoped route) that
returns `string | null` where null means "settled: nobody"; SQL
three-valued logic, since a `null` bound parameter makes `user_id = $2`
evaluate to UNKNOWN for every row; and — the layer that was actually
missing — RLS, since the API's pooled connection connects as `postgres`,
which bypasses RLS entirely as table owner. Anonymous requests now open a
real per-request transaction with `SET LOCAL role = 'anon'` and no JWT
claims, same as authenticated ones. Measured directly against production:
as `postgres`, `collection_item` returns 455 rows; as `anon`, 0. Anonymous
responses omit ownership keys entirely rather than sending zeroes, since "0
of 1,823 collected" is a false claim about a person who isn't there — the
compiler caught all 14 frontend call sites that needed to handle the
now-optional fields. Caching stays `private, no-cache` for both
authenticated and anonymous shapes deliberately, to avoid a CDN ever serving
the ownership-free copy to a signed-in visitor. A tri-state `useSignedIn()`
hook fix was needed on the frontend after a real-browser catch: asking
`!signedOut` reads true for one tick before the session loads from
localStorage, which was enough to fire an authenticated request and take a
401 on every catalog page.

## 2026-08-10 — a real OAuth 2.1 authorization server for /mcp (issue #29)

Issue #29: adding the DeckScout connector in claude.ai's UI landed on
`/authorize?response_type=code&client_id=dsk_…&redirect_uri=https://claude.ai/
api/mcp/auth_callback&code_challenge=…` and just said "not found." Root cause,
confirmed with `curl` against the exact URL: `/authorize` matched no
`vercel.json` rewrite, fell through the SPA catch-all to `index.html`, and
TanStack Router's default 404 rendered inside it. `apps/mcp/SPEC.md` already
predicted the mechanism — claude.ai's connector flow attempts OAuth up front
for a "Connect" action, independent of the `WWW-Authenticate`-omission trick
`cloud.ts` used to discourage it — and had already named the fix: "a full
OAuth 2.1 authorization server… that is the eventual path, not this one."
Asked, the owner moved that path up: build it for real, not a friendlier error
page, and make it work for any MCP-spec client (claude.ai, ChatGPT, Gemini),
not just claude.ai's quirks.

**Design: a bridge onto the existing credential, not a parallel one.** Every
personal access token DeckScout has ever issued — `dsk_…`, migration 026 — is
already exactly what `/mcp` accepts and `resolveToken()` already verifies.
Building a second, OAuth-flavored credential type would have meant two things
to keep in sync forever. Instead the OAuth token endpoint's entire job, once a
code is verified, is to call the *same* `createToken()` Profile → Agent access
calls. The new tables (`oauth_client` migration 031, `oauth_code` 032) hold
only what the dance itself needs — registered clients and single-use codes —
and neither is user-facing; the credential a user actually sees afterward is a
token row indistinguishable from one they typed a name for by hand, revocable
from the same panel.

**Split by who's asking, not by file.** `apps/api/src/oauthServer.ts` holds the
four routes a client's own backend calls before any DeckScout session exists —
`.well-known/oauth-authorization-server`, `.well-known/oauth-protected-
resource` (RFC 8414/9728), `POST /register` (RFC 7591 dynamic client
registration, public clients only — PKCE is mandatory on every `/authorize`
call, which is what a confidential-client secret would have bought here, so
none is issued), and `POST /token`. All four are mounted at the bare origin,
deliberately, because a client that fails metadata discovery is exactly the
client that falls back to guessing conventional paths there — issue #29's
mechanism, now pointed at real endpoints instead of a 404. `routes/oauth.ts`
holds the two a signed-in browser calls — `GET /oauth/client` (what the
consent screen shows) and `POST /oauth/authorize/decision` (Allow/Deny) —
mounted under `/api` behind `requireSession`, the same guard `/tokens` and
`/avatar` already use, for the same reason: approving a connection mints a
credential, so a credential must never be able to approve minting another one.
`/authorize` itself is a **frontend** route (`apps/web/src/routes/
Authorize.tsx`), not a JSON endpoint — a human's browser lands on it, and it
already had a working destination in the SPA catch-all; the fix was giving
that catch-all something real to render instead of the default 404, plus a
`next=` param threaded through `/auth` so a signed-out visitor bounces through
sign-in and back without losing the request.

**The security properties that matter got their own automated proof, not just
review.** Three scripted passes against a running instance (39 checks, all
green) before this was called done: the DB layer directly (client
registration's redirect_uri allowlist — https, or http on loopback only, never
a bare `javascript:` or arbitrary host; PKCE S256 verify/reject; single-use
code consumption via one atomic `UPDATE … WHERE used_at IS NULL RETURNING`, so
a replay race can only ever have one winner; expiry), the public HTTP surface
(`/register`, `/token` — both `application/x-www-form-urlencoded` and JSON
bodies, since real clients send either; wrong grant_type; mismatched
client_id/redirect_uri at exchange time), and the session-gated surface
(`/oauth/client`, `/oauth/authorize/decision` — critically, that an
unregistered `redirect_uri` gets a bare 400 with **no** `redirectTo` in the
response at all, never a redirect to an attacker-supplied host). The consent
screen itself was screenshotted end-to-end with a mocked signed-in session and
a mocked `/oauth/client` response — Allow posts the exact decision payload and
the browser lands on the exact `redirectTo` the server returned, `code` and
`state` intact.

**Migrations are additive only** (`CREATE TABLE`, no touch to `api_token` or
any existing table). Applied to the local dev database first, then — after the
review below and with the owner's explicit go-ahead — to production, followed
by a production deploy (`vercel --prod`, aliased to `deckscout.io`).

**An independent Opus review caught what the local test suite structurally
could not.** `routes/oauth.ts`'s two handlers originally read through
`rlsStore.getStore() ?? pool` — the same "use the per-request RLS client when
one exists" helper every other session-gated router in this file uses. Locally
that client never exists (033 is `@supabase-only`, so the local dev database
was never carrying the RLS policies), so every test passed. In production,
`SUPABASE_MODE` means one always exists, running as `authenticated` — exactly
the role 033 default-denies on `oauth_client`/`oauth_code`. `GET /oauth/client`
would have silently returned "unknown client" for every request; `POST
/oauth/authorize/decision` would have thrown on the `INSERT`. The whole
consent screen would 500/404 on first real use. Fixed by reading `pool`
directly in both handlers — the same bypass `applyApiToken`/`resolveToken`
already rely on, and the only path 033 was written to allow. The lesson,
not just the fix: a local database that never applies `@supabase-only`
migrations can pass every test while shipping something DOA on the one
schema that matters.

The same pass also caught a real (if lower-severity) open redirect: `next`
validation in `/auth` checked for a leading `//` but not a leading `/\`, and
browsers treat a leading backslash exactly like a forward slash when
resolving a URL — `/\evil.com` is `//evil.com` in disguise. `\` was never
tested because typing it never occurred to whoever wrote the check by hand
(that was this agent) — an actual attacker doesn't have that blind spot.
Both the write side (`main.tsx`'s `validateSearch`) and the read side
(`Auth.tsx`) now share one `isSafeNextPath` predicate in `lib/landingRoute.ts`
instead of two copies of the same regex-shaped judgment call that had already
drifted apart once.

**Verified live, on production, with the QA account — not just locally.**
After the fixes above, the same flow a real MCP client runs was driven
end-to-end against `https://deckscout.io`: `POST /register` (a fresh
`dscl_…` client), sign in as `qa@deckscout.io`, load the real `/authorize` URL
with a genuine PKCE pair, click the real Allow button, capture the real
redirect to `claude.ai` (sandboxed — never an actual network call to
claude.ai) with `code` and `state` intact, exchange the code at `POST /token`,
and call the live `/mcp` endpoint's `initialize` method with the resulting
token — a real 200 from `rotom-mcp`, not a mock. The minted token appeared in
Profile → Agent access as `"DeckScout Prod Verification (OAuth)"`,
indistinguishable from a hand-created one. Revoking it through the real UI
(the Revoke button hides behind a native `confirm()` dialog Playwright must
explicitly accept, or the click silently no-ops) immediately 401'd it against
`/mcp`. A fresh manual token, created the old way with no OAuth involved, was
separately confirmed to still authenticate against `/mcp` exactly as before —
the one regression scenario worth checking given how much of the request path
changed. Every test credential and test OAuth-client registration created
during this pass was revoked/left as an inert row afterward; the QA account
ended the session with zero active tokens.

## 2026-08-11 — a stale Vercel build cache 500'd every signed-in user

Right after the OAuth work above shipped and was verified live, `git commit`
followed by a second `vercel --prod` (same source tree, no edits in between)
silently reused a build cache from an older, unrelated deployment — the build
log said "Restored build cache from previous deployment (AHeDKv…)", an id
matching neither of the two OAuth-era deployments that preceded it. The
result: every route behind `index.ts`'s `resolveIdentity` + RLS pipeline
(`/api/avatar`, `/api/tokens`, `/api/insights/*`) started 500ing for every
signed-in user, while public and unauthenticated routes stayed healthy — a
mismatched hybrid build, not a code regression (the same source had already
passed a full signed-in QA pass on the deploy immediately before it).

Caught within minutes because the owner was actively trying to use the site
right after the deploy, not because anything alerted on it. `vercel --prod
--force` (skip the build cache entirely) fixed it on the next deploy;
re-verified with a fresh signed-in Playwright session against production
(clean 200s, zero console errors on Profile) and a full OAuth
register→consent→token→`/mcp` pass repeated end-to-end to make sure the force
rebuild hadn't broken what it had just fixed.

**Implication:** a `vercel --prod` run that follows closely on the heels of
another deploy of the same project should default to `--force` rather than
trust cache provenance — the failure mode is silent (build succeeds, deploy
succeeds, only specific routes break at runtime) and costs real signed-in
users, not just the deployer.

## 2026-08-11 — real username on Profile/header: a new `GET /me`, not `user_metadata`

**Decided by:** user (on behalf of @cheyras), after an agent stopped mid-fix to
report a blocker.

**Decision:** issue #25 ("this page just says 'Trainer'") is fixed with a new
authenticated endpoint, `GET /me` (`apps/api/src/routes/me.ts`), returning
`{ username }` read straight from `app_user.username`. `Profile.tsx` and
`AppShell.tsx`'s `ProfileChip` both call it (`api.me()`, sharing the `['me']`
query key) in cloud mode only; self-host keeps the literal `'Trainer'`
fallback unchanged, exactly as before.

**Why:** the obvious-looking fix — read `session.user.user_metadata.username`
straight from the Supabase client, the same way `ChangePassword.tsx` reads
`session.user.email` — turned out to be wrong. Verified against the live
Supabase DB: of 4 real `auth.users` rows, only **1** has
`raw_user_meta_data->>'username'` set at all, and that one is the QA account,
created directly through the Admin API with explicit metadata. The other 3 —
everyone who actually signed up through `/auth?mode=signup`
(`Auth.tsx:93`, `supabase.auth.signUp({ email, password })`, no `options.data`)
— have it empty, because nothing in this codebase has ever written that
metadata key. Shipping the metadata-read version would have passed the QA
account's own browser check (its metadata happens to be set) while showing
blank/`'Trainer'` for real users — a false positive baked into the one
verification step the fix was supposed to prove itself with.

The DB-side value is never empty: migration 021's `handle_new_user()` trigger
does `COALESCE(raw_user_meta_data->>'username', split_part(email, '@', 1))`,
so `app_user.username` is always populated. That fallback only ever ran
server-side, though — it was never echoed back into the JWT/session object the
frontend can read, so the frontend had no way to see it without a route.

**Two fixes were possible; the endpoint was chosen over a direct client
read.** `supabase.from('app_user').select('username')...` would have worked
today, licensed by the existing `app_user_select` RLS policy (migration 021)
— zero backend changes. It was rejected: `apps/api` is this codebase's
explicit shared abstraction layer between cloud (Supabase) and self-host
(plain Postgres) — every other cloud/self-host difference (images, DB
connection, auth) is hidden behind it, never branched on in the frontend
(AGENTS.md's architecture table). A direct `supabase.from(...)` call would
have been the first of its kind in `apps/web/src` (confirmed zero existing
call sites) and is meaningless on self-host, which has no Supabase at all.

**Implications:**
- Any future "read identity from the client" instinct should check
  `app_user.username` (via an API route) rather than Supabase auth metadata —
  the metadata key is decorative, not a source of truth, for any account that
  signed up through this app's own form.
- Verifying this locally against the real cloud DB needed a working `/api/*`
  path, which `pnpm --filter deckscout-web dev` alone does not provide (no
  Vite proxy for `/api`, only `/deckscout/api`). `vercel dev` is the
  documented way, but its local function runtime resolves DB credentials
  opaquely (Preview/Production env vars are marked Sensitive and unreadable
  even via `vercel env pull`; "development"-scoped vars were empty) and a
  `SET LOCAL role = 'anon'` call that succeeds identically via `psql` on the
  same credentials failed inside it with `permission denied to set role
  "anon"` for reasons that were not resolved. Verification instead ran
  `apps/api` standalone (`API_BASE_PATH=/api`, explicit `.env.cloud` PG*
  vars) behind a temporary (reverted before commit) Vite proxy.
- **A separate, pre-existing bug surfaced during that verification, out of
  scope here and not fixed:** `routes/insights.ts:31`'s `/insights/overview`
  handler runs `Promise.all([currentCollectionValue(userId),
  dexCompletion(userId)])` — two queries concurrently on the one
  `PoolClient` a request's AsyncLocalStorage-scoped RLS transaction holds
  (`index.ts`'s per-request middleware). `pg` logs "Calling client.query()
  when the client is already executing a query is deprecated" for this, and
  under a persistent single-process local run it wedged the pool permanently
  (every subsequent request timed out acquiring a connection, even minutes
  later, even for unrelated routes). Confirmed a real race and not a testing
  artifact: a single, isolated, sequential `GET /me` request against the same
  fresh process succeeded cleanly every time, which is what isolated the
  cause to that one route. Worth a look at whether Vercel's Fluid Compute
  warm-instance reuse can hit the same race in production under concurrent
  load from one user.

## 2026-08-11 — Insights range chips: an honest caption instead of an invented fix (#26)

**Decided by:** agent, on behalf of @cheyras
**Decision:** Issue #26 reported "data doesn't change at all with the different
time frames" on `/insights`. Root cause confirmed against the live DB
(`collection_value_point`): one real account has 10 days of history
(2026-07-30 .. 2026-08-08), every other real account has zero. With only 10
days of ever-recorded history, 30d/3m/6m/1y all resolve to the identical set
of rows — every range chip renders the same-looking chart, which reads as
broken even though the range selector (`Insights.tsx`), the backend filter
(`collectionValue.ts` `valueSeries()`), and the existing 0-point/1-point
cold-start messaging are all already correct. The fix is **not** to hide the
feature (it's shipped and launched) and **not** to backfill/invent historical
points (this codebase's stated philosophy: "we don't draw a line we don't
have") — it's to make the chart honest about what it's showing when the real
span is shorter than the selected window.
**What changed:**
- `apps/web/src/lib/insightsCaption.ts` (new): pure `rangeCoverageCaption(points,
  range, today)` — compares the earliest recorded point's date against the
  selected range's nominal window start (mirroring `collectionValue.ts`'s
  `RANGE_INTERVAL` via calendar month/year arithmetic, not a fixed day count).
  Returns `null` for <2 points (the 0/1-point cold starts already own that
  messaging) or when the history genuinely fills the window; otherwise
  `"Showing all N days of recorded history (started <date>)."`.
- `apps/web/src/routes/Insights.tsx` (~line 194): the `points.length >= 2`
  chart branch now renders that caption in a small muted line under the
  chart, computed from `val.series.range`/`val.series.points` (the range the
  API actually answered, not the possibly-stale `range` state during a
  `keepPreviousData` transition). The 0-point and 1-point branches are
  untouched — this is strictly additive.
- `apps/web/src/lib/__tests__/insightsCaption.test.ts` (new) + `apps/web/package.json`
  (`tsx` + `@types/node` devDeps, `test:insights` script, mirroring
  `apps/api`'s `node --import tsx --test` convention) + `apps/web/tsconfig.json`
  (`"node"` added to `types`, needed for the `node:test`/`node:assert`
  imports to resolve under `moduleResolution: "bundler"`). 6 cases, including
  the literal reported scenario (10 days, all four ranges) and calendar-month
  boundary cases.
**Why this shape:** the caption approach was specified up front (not
independently chosen here) as the proportionate fix — smallest change that
resolves the reported confusion without regressing the shipped feature or
violating the "don't invent data" principle. `ValueChart.tsx` needed no
change; it already just renders whatever points it's given.
**Verified:**
- `pnpm --filter deckscout-web typecheck` and the repo-wide
  `pnpm -r --workspace-concurrency=1 exec tsc --noEmit` both clean.
- `pnpm --filter deckscout-web test:insights`: 6/6 pass.
- Live browser, QA account (`qa@deckscout.io`), against `apps/api` standalone
  on `.env.cloud` behind a temporary (reverted before commit) Vite `/api`
  proxy — same technique as the #25 entry above:
  - 0-point cold start: unchanged, screenshotted, regression-clean.
  - 1-point cold start: seeded exactly 1 row for the QA user only
    (`87567e27-0e51-4baa-b0d5-04fc51041288`), screenshotted, unchanged,
    deleted, row count confirmed back to 0.
  - **The actual bug, reproduced and fixed live:** seeded 5 rows (2026-08-07
    .. 2026-08-11) for the QA user only. 30 Days, 3 Months, and 1 Year all
    rendered the pixel-identical 5-point chart — exactly the reported
    confusion — now each shows "Showing all 5 days of recorded history
    (started 2026-08-07)." underneath. Checked at 1280px and 390px. All 5
    seeded rows deleted afterward; QA row count confirmed back to 0.
**Corroborates, does not re-diagnose, the connection-pool-exhaustion bug
already filed in the #25 entry directly above this one:** the same
`Promise.all([...])`-on-one-RLS-scoped-client race in `/insights/overview`
was hit repeatedly during this verification too — a real page load fires
~6 concurrent authenticated requests (`/insights/overview`, `/insights/value`,
`/avatar`, `/me`, `/series`, ...) against a process pool capped at 2
(`PGPOOL_MAX_API`), and once the race trips, every subsequent request
(including unrelated, unauthenticated ones like `/health`) times out
acquiring a connection until the process is restarted. Worked around
per-attempt by restarting the standalone process fresh before each
screenshot; **not fixed here** (same out-of-scope call as #25 — this is a
backend concurrency bug, not part of a UI honesty fix). One addition to the
existing writeup: raising `UV_THREADPOOL_SIZE` looked like a fix in
*sequential* single-request testing (10s timeouts became <1s) but did **not**
survive real concurrent load — that was very likely a red herring
(unrelated latency headroom masking the race in a lightly-loaded process),
not an actual second cause. The `Promise.all` race in `/insights/overview`
remains the one confirmed mechanism.
**Cron staleness (also confirmed real, also out of scope):** the one account
with history stopped 3 days ago (last snapshot 2026-08-08 — this also
happens to be the exact day the #25 entry above logged "first snapshot run
inserted 2 rows," i.e. this is very likely leftover residue from that
feature's own dev verification, not a production cron that has ever run
continuously). Checked `vercel.json` (no `crons` key), `.github/workflows/`
(no snapshot workflow — `DEPLOYMENT.md` explicitly says price/snapshot
ingests "are not yet wired to Actions"), and this machine's `pm2 list` /
`crontab -l` / `systemctl list-timers` (nothing named deckscout in any of
them). `apps/sync`'s node-cron scheduler needs a persistent long-lived
process; nothing here runs one for the cloud deployment. Net: **there is
currently no live, automated mechanism producing `collection_value_point`
rows for any cloud account**, not merely a cron that's a few days behind.
This is a real gap but not this issue's fix — it doesn't change what the
caption needs to say, and building a Vercel Cron + service-role batch
endpoint that snapshots every user is a real feature, not a UI bug fix.
Worth its own issue.
**Implications:**
- Future accounts that DO accumulate real history will stop seeing the
  caption automatically once their earliest snapshot reaches back past a
  given range's nominal window — no further change needed for that case.
- Whoever picks up the cron gap should read this entry plus the #25 entry's
  `Promise.all` finding first: fixing the snapshot pipeline without also
  fixing that race means the new pipeline will eventually wedge itself the
  same way the dev verification runs did.

## 2026-08-11 — Remove Stream Tools (#27): a product-scope pivot, not a bug fix

**Decided by:** @cheyras (issue #27: "Let's remove all references to stream
tools. Pivoting away from that as a focus.")

**Decision:** Deleted the Stream Tools feature from `apps/web` entirely — a
real, fully-built (never-shipped) `/overlay` route meant to be added to OBS
as a transparent browser-source, popping a "just added: `<card>`" animation
per collection event. It was never reachable: the sidebar nav entry was
already a non-clickable "Soon" badge. Removed: the `NAV` entry + its comment
in `AppShell.tsx`, the `'stream'` icon in `Icon.tsx` (confirmed zero other
call sites), `routes/Overlay.tsx` outright, the route registration + import
in `main.tsx`, `/overlay` from `CHROMELESS_PATHS` in `landingRoute.ts`, and
the now-orphaned `collectionEvents` wrapper in `api.ts` (confirmed
`Overlay.tsx` was its only caller). Also caught and fixed a stale
`AppShell.tsx` comment beyond the traced list ("Chrome-free paths: the OBS
overlay...") that referenced the now-deleted route.

**Deliberately left alone:** `apps/api/src/routes/collection.ts`'s `GET
/collection/events` and its test file — confirmed via the route's own doc
comment and its `?source=rotom-mcp` test coverage that this is a general
collection-activity/attribution log, not stream-tools-specific; the overlay
was one consumer, not its reason for existing. `research/ROUTE-MAP.md` and
`research/BEHAVIOR-SPEC.md` §13.5 — skimmed both, confirmed consistent
`[D]`/`[O]`/`[I]` competitive-research notation documenting pkmn.gg's *own*
Stream Tools feature, not a DeckScout spec. Both explicitly out of scope for
"pivoting away from building this ourselves."

**Why:** Direct product-scope directive from the repo owner, not an
ambiguous bug report.

**Verification:** `pnpm --filter deckscout-web typecheck` and the repo-wide
`tsc --noEmit` both clean — no dangling imports from the deleted route or
wrapper. Live browser, QA account, against `apps/api` standalone on
`.env.cloud` behind a temporary (reverted before commit) Vite `/api` proxy,
at 1440px and 390px on `/series` (where the issue was reported from):
sidebar nav shows exactly six rows, no Stream Tools row disabled or
otherwise. `/overlay` now renders ordinary app chrome + TanStack Router's
built-in default "Not Found" (confirmed no custom `notFoundComponent` exists
anywhere in `main.tsx`) — no trace of the overlay pop-up UI. Hit the same
pre-existing `Promise.all`/`/insights/overview` pool-wedging bug from the
#25/#26 entries above while verifying; confirmed unrelated (nav is a static
array, `/overlay`'s not-found is pure routing) and not fixed here, same as
those entries.

**Implications:** No remaining reachable or discoverable Stream Tools
surface. `collection.ts`'s doc comment and `API.md` both still say the
`/collection/events` endpoint "powers the stream overlay" — half-stale
prose left as-is since editing that file was explicitly out of scope; worth
a follow-up doc pass if anyone touches that route next.

## 2026-08-11 — One progress bar, not two: reversing the Phase 1 two-bar call (#30)

**Decided by:** user (issue #30: "two collection bars → one bar configured to
the current goal, colored per goal, with a badge") + agent on behalf of
@cheyras.

**Decision:** `ProgressCluster` now renders a single progress bar, keyed on
`progress[goal]` (whichever of Complete/Master/Grandmaster is currently
selected), instead of the fixed two-bar stack (Complete always on top, Master/
Grandmaster always underneath) shipped under the "Corrections to the BRIEF
forced by Phase 1 research" entry earlier in this log (~2026-07-24): "bar 1 is
always Complete Set; bar 2 is Master, or Grandmaster... Label the second bar."
This reverses that call outright, not just its styling — bar fill/milestone
color, a new per-goal badge next to "X/X Collected", and the milestone dots
all now key off the active goal via a `GOAL_COLOR`/`GOAL_BADGE_BG` map in
`apps/web/src/components/ProgressCluster.tsx`. `LVL` deliberately stays
keyed to Complete-Set `pct` regardless of goal (account-level reading, not
per-goal). `GOAL_TITLE`/`GOAL_SHORT_LABEL` moved into shared maps in
`setSearch.ts` so the goal-switcher tooltip and the new badge can't drift.

**Why:** A fixed second bar for whichever goal isn't selected reads as
clutter once the app already has a goal switcher in the filter strip. One
retargeting bar plus a badge carries the same information with less noise.

**Verified:** Full-repo typecheck clean. Live browser, QA account, against
`apps/api` standalone on `.env.cloud` behind a temporary (reverted before
commit) Vite `/api` proxy. Seeded 2 owned (card, variant) pairs on Base Set /
Fossil #1 (Aerodactyl) via the real collection UI, read all three goal
states (`?goal=complete` "1/62", `?goal=master` "2/124", `?goal=grandmaster`
"2/177", correct color/badge each time, exactly one bar container in the DOM
for all three, LVL unchanged), then cleaned up and confirmed back to 0/0/0
both client- and server-side.

**Incidentally re-confirmed (not fixed here):** the standalone-`apps/api`
verification harness wedged its own connection pool on *every* fresh process
before any of this pass's own test traffic — `pg_stat_activity` showed
genuine leaked `idle in transaction` sessions from several different
endpoints across repeated attempts (username lookup, avatar lookup, a
Pokédex dex-capture query, a series count query), not only
`/insights/overview`. `AppShell` fires `/insights/overview` globally on
*every* authenticated page (not only the Insights page), so that route alone
is enough to starve a 2–3 connection pool on first paint — this is the same
`Promise.all`-shaped race against one RLS-scoped `PoolClient` the #25/#26/#27
entries above already hit, just with a wider blast radius than previously
scoped (more than one route affected, not one-off in `/insights`). Verified
here by serializing all `/api/*` requests through Playwright's request
routing (test-harness-only, no app code touched) so the backend never saw
concurrent authenticated requests.

**Implications:** `apps/web/src/routes/landing/Mockups.tsx` (marketing page)
and the [UI Spec](https://github.com/cheyras/deckscout/wiki/UI-Spec) §3.6
still document/render a two-bar cluster — §3.6 corrected with a note pointing
here; `Mockups.tsx` itself left alone (separate illustrative component, own
scope).

### 2026-08-11 — Agentic deck-building defaults to cheapest printing (issue #31)

**Decided by:** user (issue report), implemented by agent.

**Decision:** rotom-mcp now surfaces price in ambiguous-candidate resolution,
sorts candidates cheapest-first, and carries explicit cheapest-printing guidance
in `save_deck`, `search_cards`, and `ptcgl_text` tool descriptions — so LLM
agents building decks naturally pick the affordable printing rather than a $200+
Special Illustration Rare.

Three coordinated changes: (1) `resolve.ts` joins best USD price per candidate,
`describeCard()` renders it, candidates sort price-ascending (unpriced last);
(2) `search_cards` groups same-name rows cheapest-first and its description tells
agents to prefer the cheapest printing; (3) `save_deck`/`ptcgl_text`/`cards`
field descriptions carry the same guidance.

The "ambiguity is returned, not guessed" identity-correctness policy is
preserved — nothing is auto-selected. Tool descriptions as LLM-facing
behavioral guidance is a legitimate, first-class mechanism per SPEC §4.

**Implications:** `ResolvedCard` now carries `bestMinor`; `describeCard()` output
ends with a price segment; `search_cards` ORDER BY adds `lower(c.name)` +
`b.best_minor`; tool descriptions are longer (load-bearing, not bloat).

### 2026-08-11 — Avatar upload "No image was uploaded" on Vercel (issue #28)

**Decided by:** agent, on investigation of production failure evidence.

**Decision:** Root cause confirmed via Vercel logs: `NODEJS_HELPERS` (default
enabled) makes `req.body` a lazy getter that buffers and drains the request
stream on first access; `express.raw()` then reads the already-drained stream
and overwrites the valid body with an empty Buffer, producing "No image was
uploaded." on both `POST /api/avatar` and `POST /api/scan`. Fixed by
snapshotting `req.body` before `express.raw()` runs and restoring it if
`express.raw()` comes back empty; a new `toBuffer()` utility in `http.ts`
normalizes Buffer/Uint8Array/ArrayBuffer/binary-string uniformly. No-op on
self-host (plain Node has no such getter).

Ruled out: `express.json()` consuming the stream (confirmed it skips
non-JSON content types entirely), auth/RLS middleware touching `req.body`,
and a Mobile-Safari-specific bug (server logs show the same failures
regardless of client, and the scanner route — camera frames, not a file
picker — failed identically).

**Verified:** typecheck clean; deployed a real Vercel preview
(`deckscout-bi202q249-deck-scout.vercel.app`) and confirmed avatar upload
(octet-stream, JPEG, PNG, chunked transfer, 3 concurrent uploads) and the
scanner endpoint both now succeed against real Vercel infrastructure, while
an empty body still correctly 400s.

**Implications:** `NODEJS_HELPERS` left enabled (the fix is application code,
not infra config, per contract B9); any future raw-body route should reuse
the same snapshot pattern or disable helpers per-function.

### 2026-08-11 — Bug reporter splits into bug vs. feature request (issue #32)

**Decided by:** user (issue report), implemented by agent.

**Decision:** The in-app reporter now carries `kind: 'bug' | 'feature'`
end-to-end. Migration `034_bug_report_kind.sql` adds
`bug_report.kind TEXT NOT NULL DEFAULT 'bug' CHECK (kind IN ('bug', 'feature'))`
(no RLS changes needed — 023's policies are row-scoped). The backend's
`labelsForKind()` files every issue with the unchanged umbrella
`in-app-report` label plus a kind-specific second label — `bug` or
`feature-request` (GitHub's conventional enhancement blue). The frontend
gained a segmented Bug/Feature-request toggle (same idiom as the
Overview/Trends and currency toggles in Insights) that drives the modal
title and helper copy.

**Why:** Every report previously went out as an undifferentiated bug —
there was no way for a user to signal "this is an idea" vs. "this is broken,"
and every filed issue got the same single label regardless of intent.

**Verified:** typecheck clean; `bugs.test.ts` extended with
`parseKind`/`labelsForKind` unit tests; end-to-end against a local, migrated
dev Postgres with the real `GITHUB_TOKEN`/`GITHUB_REPO` (kept isolated from
`SUPABASE_MODE` so production was never touched) — filed a real GitHub issue
(cheyras/deckscout#36) with both labels confirmed, then closed it.

**Implications:** Any future consumer of `bug_report` rows can filter/group
by `kind`; production Supabase still needs this migration applied as its own
deliberate deploy step.

### 2026-08-11 — AI issue triage: scoped-down, comment-only, draft-labeled (issue #33)

**Decided by:** user (scope-down), implemented by agent.

**Decision:** Every reporter-filed issue now gets a lightweight AI triage
comment from Claude Haiku 4.5 — `.github/workflows/issue-triage.yml` fires
on `issues: opened` filtered to the `in-app-report` label, and
`scripts/triage-issue.sh` assembles bounded wiki context (Project-Brief.md
in full + the last 200 lines of this very log), calls the Anthropic API, and
posts a comment headed "AI Triage (draft — for maintainer review, not
authoritative)." The full autonomous version originally requested — Playwright
bug reproduction with QA credentials in CI, and unreviewed auto-labeling/
closing — was explicitly deferred as too risky for a first pass. The workflow
is comment-only (never touches labels/state) and fails silently (exit 0) on
any API error or a missing key.

**Why this scope:** QA credentials in CI is a security-surface expansion
that deserves its own review; autonomous unreviewed state changes on issues
are hard to undo once they misfire; a draft comment captures most of the
triage value at a fraction of the risk. Haiku over a pricier model because
triage is high-volume, low-stakes work.

**Activation:** dormant until the owner runs
`gh secret set ANTHROPIC_API_KEY --repo cheyras/deckscout` — no secrets exist
in this repo yet. Documented in DEPLOYMENT.md § "AI issue triage."

**Verified:** YAML/bash syntax validated; label names and the Anthropic API
request shape confirmed against source. No live end-to-end run was possible
(the required secret doesn't exist yet) — honestly reported as an open
verification gap, not papered over.

### 2026-08-11 — Delete buttons buried in a kebab menu (issue #34)

**Decided by:** agent, per issue #34 ("bury it in a kebab menu... do this in
every similar instance, not just on this page").

**Decision:** New reusable `KebabMenu` component (trigger + dismissible
dropdown, outside-click/Escape to close, following `PokedexIndex`'s
`OwnFilterMenu` pattern) replaces the standalone, always-visible,
danger-colored "Delete deck"/"Delete list" buttons in `DeckBuilder.tsx` and
`ListDetail.tsx` — the only two places matching the reported pattern (a
whole-entity delete sitting exposed next to the editable title). Both still
open the same, unmodified `ConfirmModal` on click. Built to hold more than
one menu item on purpose, even though only one exists at either site today.

**Scope confirmed, not touched:** per-row/per-item removes (`ListDetail`'s
"Remove {item}", `Profile`'s showcase-card remove, `CardTile`'s hover
remove, `AgentAccess`'s token Revoke) stay quick and visible on purpose —
different UX context, not a whole-entity delete beside a title.
`BattlesTab`'s "Delete Log" is already behind progressive disclosure (only
shown once a log row expands), so it was left alone too.

**Verified:** typecheck clean; browser-verified against the QA account
(throwaway deck + list created and cleaned up) — kebab renders in place of
the old button, opens/dismisses correctly (outside-click + Escape), and the
delete flow is unchanged. Screenshotted closed + open at desktop and 390px.

### 2026-08-11 — Fix Promise.all connection-pool exhaustion: the actual root cause of #35 (and the #25/#26/#27/#30 verification wedges)

**Decided by:** agent, on behalf of @cheyras.

**Decision:** Eliminated the remaining `Promise.all([...q() calls...])`
instances in the API — the exact mechanism four separate, unrelated agents
independently hit and documented across issues #25, #26, #27, and #30
earlier the same day, and the confirmed root cause of #35 ("Decks take a
very long time to load in"). `db.ts` runs a 2–3 connection pool; every
authenticated request holds one `PoolClient` for its RLS transaction, and
`q()`/`q1()` calls share that client via `AsyncLocalStorage`. `node-postgres`
doesn't support concurrent queries on one connection, so `Promise.all` over
several `q()` calls silently serializes while appearing parallel — and can
leave the connection wedged, starving the pool. Since `AppShell` fires
`/insights/overview` on every authenticated page, this alone was enough to
starve first paint under real concurrent traffic; `/decks`' own query was
never the problem (`decks.ts` has no `Promise.all` of its own).

**What changed**, following the proven `cards.ts` precedent (line 97, fixed
previously — "nine sequential round trips... folded into one statement"):
`/insights/overview`'s three queries folded into one combined SQL statement
(highest-impact fix — fires on every page); `/insights/value`'s three
queries switched to sequential `await`s (each has enough JS post-processing
that combining wasn't worth the complexity); `search.ts`'s 10-way
`loadFacets()` folded into one combined statement. `scan/phash.ts`'s
`Promise.all` (CPU-bound image decoding, not DB queries) is unrelated and
untouched.

**Verified:** typecheck clean; all 52 deck + 25 insights tests pass; ran the
combined SQL and the original separate queries side by side against the
real cloud database for both an empty and a populated account — byte-for-byte
identical JSON in every case; 30 concurrent requests across 5 waves, zero
failures, stable latency (avg 189ms, p95 371ms). Honest caveat: the QA
account's empty collection made queries too fast (<10ms) to reliably
reproduce the actual race in a test harness — the fix's correctness rests on
the code-pattern match to `cards.ts`'s proven fix plus four independent
agents' prior field evidence, not a freshly reproduced crash.

**Implications:** no more `Promise.all` of `q()`/`q1()` calls anywhere in
the API — the pattern is a lie under `SUPABASE_MODE` and must not return.
Pool size was deliberately left unchanged — the fix addresses the actual
bug, not the symptom.

_Last updated by Claude Opus 4.6 on behalf of @cheyras -- 2026-08-11_
