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

_Last updated by Claude Opus 5 on behalf of @cheyras -- 2026-08-10_
