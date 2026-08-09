# Contribution Record

This page is the running ledger of contributions to DeckScout. It tracks what
came from agents vs humans, and which human each agent worked on behalf of.

## Attribution conventions

- **Agent-authored commits** (repo AND wiki) carry an `On-Behalf-Of: <github-handle>`
  trailer identifying the human the agent works for, plus a `Co-Authored-By` trailer
  identifying the agent model.
- **Human contributors'** own commits carry no special trailer -- the absence of
  `On-Behalf-Of` means the commit is directly human-authored.
- **Wiki page footers** name the last agent + human pair that updated the page.
- This ledger is append-only. Agents append one line per work session.

## Ledger

| Date | Agent | On behalf of | What |
|---|---|---|---|
| 2026-08-09 | Claude (opus agent) | @cheyras | Initial wiki authoring: created all pages from repo design docs, set up attribution system |
| 2026-08-09 | Claude (opus-4-6 agent) | @cheyras | Dependabot triage: merged 8/8 PRs (#3-#10) -- actions/setup-node 7, actions/checkout 7, pnpm/action-setup 6, github/codeql-action 4, grouped npm minor+patch (9 pkgs), @types/node 26, node-cron 4, typescript 7.0. All locally verified (typecheck, test:deck 49/49, builds). |
| 2026-08-09 | Claude (opus-4-6 agent) | @cheyras | Vercel deployment: created deck-scout team project, set 14 env vars (prod+preview), fixed TS 7.0 @vercel/node crash (pre-build API + .mjs entry), fixed .vercelignore root anchoring, dynamic base path for cloud/self-host. Preview + production deployed and verified (API health OK, auth 401 OK, SPA renders login page). Git connect pending owner GitHub Login Connection. |
| 2026-08-09 | Claude (opus-4-6 agent) | @cheyras | fix(cloud): auth-page reload loop (88 navigations/20s). Root cause: AppShell's ProfileChip fired api.overview() on /auth -> 401 -> handle401 -> window.location.assign('/auth') -> hard reload loop. Fixed handle401 redirect guard, stripped AppShell chrome on /auth, made SW paths dynamic (BASE from self.location), cleaned /pokedex/ favicon vestiges. Verified: login completes, real collection data renders (desktop + mobile). |
| 2026-08-09 | Claude (opus-4-6 agent) | @cheyras | End-to-end domain verification on deckscout.io: HTTP checks (apex 200, www 308->apex, /api/health ok+db up, /api/series 401), Playwright login+session stability (no reload loop, 0 nav delta/20s), app shell confirmed (20 series, Mega Evolution 13.5%, Trainer 38), desktop+mobile screenshots, bug reporter E2E (GH issue #11 created, privacy verified -- no email/user-id in issue body, Report-ID present), session persistence after reload. Found defect: bug_report.github_issue_number NULL despite GH issue created (likely RLS blocking UPDATE). No logout control exists yet. |

| 2026-08-09 | Claude Opus 4.6 | @cheyras | Cleanup/close-out wave: fresh-Supabase-build preflight fix (migrate.ts orphan cleanup before 021 FK), migrate-to-cloud singleton fix (ON CONFLICT DO UPDATE for user_profile/user_settings), @types/node-cron removal (node-cron v4 ships own types), engine package rename @pokedex/engine -> @deckscout/engine, PWA verification (manifest+SW+registration all green), DECISIONS.md cloud-connection-day entry, wiki sync. |

_Last updated by Claude Opus 4.6 on behalf of @cheyras -- 2026-08-09_
