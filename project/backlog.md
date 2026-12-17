# Backlog

STATE — budget 900 words. Status: todo / doing / blocked / done.
Blocked items name who and since when. Done items are cleared when
their phase closes.

## Phase 1 — Content gathering
- [done] facts.md founded 1870 — 2026-12-01
- [done] Church email doublebranchbaptist@gmail.com on Contact page —
  Kevin set up, 2026-10-21
- [done] Bylaws + statement of faith on About (2026-12-01). No
  mission statement exists; dropped for now (Kevin, 2026-12-01)
- [todo] Church history for About, incl. where the name "Double
  Branch" comes from (two creeks?) — ask an older member — Kevin
- [done] About draft tags removed (Kevin, 2026-12-07); leadership
  reviews the wording in the full-site review
- [doing] List ministries + recurring events with times and contact role
  — Monday (usually 6:30 PM, calendar) and youth (6/7 PM) times done
  2026-11-28; events live in the calendar. Golden Days: events only,
  Kim Standridge leads (name OK 2026-12-01)
- [done] Pastor bio + photo on About; "Meet Pastor Travis" card on
  Plan a Visit (Kevin agreed) — 2026-12-07
- [done] Aerial building photo on Plan a Visit, and as the link-share
  preview (og:image, share.jpg 1200×630) — Kevin, 2026-12-07.
  Road sign / entrance / sanctuary shots still welcome
- [done] Leader names on About — Nov 8; regrouped 2026-12-05
- [done] About blurbs, 1–2 sentences, each person's OK. On site:
  all six done (Sam Abbott 2026-12-07)
- [done] Leadership team one-liner on About, from bylaws section C —
  2026-12-07
- [done] Exact map pin; Directions links use it — Claude, 2026-10-19
- [done] Street number 18670 Old Highway 112 on the site — Kevin,
  2026-11-28
- [done] Visitor answers; children's church ages left off (Kevin,
  2026-12-01)
- [done] "What to expect" on Plan a Visit — 2026-10-19

## Phase 2 — Build V1
- [blocked] D3 online giving — leadership comparing (incl. Venmo),
  since 2026-11-08. One-page comparison sent to Kevin 2026-11-08
  (not committed); summary in decisions-needed.md
- [done] Site skeleton (ran ahead of phase, Kevin asked): 7 pages
  (D5), Jekyll (D2), data in `docs/_data/`, preview banner + noindex
  — Claude, 2026-10-19
- [done] Events page embeds the church Google Calendar (agenda view)
  with subscribe buttons; events.yml removed — Claude, 2026-11-08.
  Kevin to confirm the calendar is public and shows on a phone
- [done] Leader photos 72 → 96 px (Kevin agreed) — Claude, 2026-12-01
- [done] Home "What we believe" tile → About#beliefs (Kevin, 2026-12-01)
- [doing] Draft logo on site (header mark, Home, tab icon; SVG traced
  from Kevin's PNG) — leadership review (Dec 13 meeting cancelled; date
  unknown); then swap files if
  changed, re-theme to navy/gold and add "Our logo" note on About if
  approved — Kevin / Claude
- [todo] Fill page copy as church/ facts are confirmed — Claude
- [done] Tracker board for Kevin (private artifact) — Claude,
  2026-10-19; sync steps in project/CLAUDE.md
- [done] Preview link live: https://attitudeataltitude.github.io/DoubleBranch/
  — repo public + Pages from `main` `/docs` (Kevin), first deploy
  verified 2026-10-19

## Phase 3 — Review & launch
- [todo] Leadership full-site review → approvals-log.md — Kevin →
  leadership
- [todo] Launch: set `preview: false` in docs/_config.yml after
  leadership approval — Claude
- [done] DoubleBranchBaptist.org bought at Porkbun (leadership
  approved 2026-12-13) — Kevin, 2026-12-16. Not yet connected
- [doing] Church GitHub account created by Kevin (2026-12-16); next:
  org + transfer repo (steps: session-log 2026-12-16)
- [todo] **Google Business Profile** (Kevin agreed 2026-11-28; start
  now, verification takes days): free, shows in Search and Maps, lets
  us fix Google's misplaced pin. Create under the church Gmail at
  business.google.com, 18670 Old Highway 112, pin 35.073058,
  -94.588978, service times; verify by Google's chosen method
  (postcard/video). Add website URL at launch — Kevin
- [todo] Move repo to a church-owned GitHub org before connecting the
  domain (Pages URL changes; no redirect); second leader as owner;
  install Claude GitHub app on org — Kevin
- [todo] Connect domain at launch (steps: session-log 2026-11-17) —
  Kevin / Claude
- [todo] Link site from Facebook — whoever runs it

## Phase 4 — Post-launch
- [done] Weekly check-in: scheduled task "Weekly website check-in",
  Sundays 2:39 PM Central, fresh session, push note to Kevin (Kevin
  agreed 2026-11-08). Runs ahead of phase. First run Nov 15 — check it
  reached the repo (no repo or connectors stored on the task)
- [done] Editing guide for a non-Claude editor: Claude Doc "How to
  Edit the Double Branch Website" (Kevin's, private;
  https://claude.ai/artifact/WMHvV1eTwSC9MViTDbUe9p), 2026-11-08.
  docs/README.md is the in-repo version; keep both in step
- [done] **Sermon audio** — audio on a still image uploaded to YouTube
  two weeks running as of 2026-11-15 — Kevin / sound booth operator
- [done] YouTube channel @DoubleBranchBaptist live; linked from
  Sermons — Kevin / Claude, 2026-11-08
- [done] Sermons embeds the channel's uploads (newest first); "Watch
  live" links to /live — Claude, 2026-11-08. Kevin to check it plays
- [done] Temporary backup maintainer: Danny (Kevin, 2026-12-13);
  HANDOVER.md written same day. Long term: a church admin, if hired
- [todo] Add Danny on GitHub (owner once the church org exists);
  walk him through HANDOVER.md — Kevin

## Proposed (not yet agreed)
- **Search-engine "church card" data** — add a hidden block to the
  layout that tells Google, in its own format (schema.org `Church`),
  the name, address, and service times, all read from `_data/`. About
  15 minutes. Helps Google show the address and times directly in
  search results. Pairs with the Google Business Profile item.
  (Claude, 2026-10-19)
- **Simple shared "events inbox"** — one person/channel (e.g. a church
  email or text thread) where ministry leaders send event updates, so
  events.md doesn't depend on Kevin hearing about things. (Claude,
  2026-10-19)
- **Live stream to YouTube** — underway ahead of phase (Kevin's
  priority, 2026-11-15); sound and NDI picture working 2026-12-09.
  Detail in church/media.md.
