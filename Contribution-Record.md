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
| 2026-08-09 | Claude Opus 4.6 | @cheyras | Two cloud fixes: (1) bug_report.github_issue_number never persisted -- RLS blocked UPDATE via q1(); fix: RESET ROLE on rlsStore client (same txn, sees uncommitted INSERT, bypasses RLS), then restore 'authenticated'. Verified live: row ba3493cf has github_issue_number=13. (2) No logout control existed -- added sign-out button on Profile page (cloud-only, hidden in self-host), with logout icon in Icon.tsx. Playwright-verified: button visible, click -> /auth, reload stays logged out, re-login works. Closed GH issues #12 + #13 (test reports). |


| 2026-08-10 | Claude Opus 5 | @cheyras | Issue #15: removed the hand-drawn McDonald's Golden Arches SVG (a third-party trademark reproduced as app chrome). Established TCGdex publishes no logo for any of the 12 McDonald's Collection sets in any of 14 languages; rejected pokemontcg.io (serves McDonald's corporate logo, identical bytes across 9 sets) and Bulbagarden (2 of 12, fair-use tagged) on trademark grounds. Replaced with the real TCGdex set symbol on the series card via a rep/repHasLogo fallback (Trainer kits fixed too, 17 logo-bearing series unchanged) plus a typographic year tag for the rest. manifest:check clean on disk (47,924/47,924) and object (2,946/2,946) tiers; no bytes added. Browser-verified at 1440 + 390 locally; deployed deckscout.io render pending a QA account. |

_Last updated by Claude Opus 5 on behalf of @cheyras -- 2026-08-10_
