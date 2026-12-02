# Backlog

STATE — budget 900 words. Status: todo / doing / blocked / done.
Blocked items name who and since when. Done items are cleared when
their phase closes.

## Phase 1 — Content gathering
- [done] Fill facts.md — founded 1870 from the bylaws, 2026-12-01
- [done] Church email doublebranchbaptist@gmail.com on Contact page —
  Kevin set up, 2026-10-21
- [done] Bylaws + statement of faith on About (2026-12-01). No
  mission statement exists; dropped for now (Kevin, 2026-12-01)
- [todo] Church history for About, incl. where the name "Double
  Branch" comes from (two creeks?) — ask an older member — Kevin
- [todo] Pastor reviews About drafts (intro, beliefs summary, how
  we're led); remove draft tags once OK'd — Kevin → pastor
- [doing] List ministries + recurring events with times and contact role
  — Monday (usually 6:30 PM, calendar) and youth (6/7 PM) times done
  2026-11-28; events live in the calendar. Golden Days: events only,
  Kim Standridge leads (name OK 2026-12-01)
- [todo] Pastor bio + photo, with permission to publish — Kevin → pastor
- [todo] **Building photos**: road sign, front, entrance, empty
  sanctuary; no people. Exterior early/late sun or bright overcast;
  sanctuary mid-morning, lights on. One good photo is on the church
  computer: Kevin to send; Claude sizes it — Kevin / a member
- [done] Leader names on About, incl. deacons — leadership approved
  Nov 8 (per Kevin)
- [doing] Leader blurbs for About (leadership OK'd asking, Nov 8;
  ask sent; Lemings, Johnny Baker, Kevin on site 2026-12-01; Danny 12-02):
  pastor, each deacon, each ministry leader — 1–2 sentences, each
  person's OK; photos optional, under the photo policy — Kevin
- [done] Exact map pin; Directions links use it — Claude, 2026-10-19
- [done] Street number 18670 Old Highway 112 on the site — Kevin,
  2026-11-28
- [done] Visitor answers; children's church ages left off (Kevin,
  2026-12-01)
- [done] "What to expect" copy on Plan a Visit from Kevin's answers —
  Claude, 2026-10-19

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
  from Kevin's PNG) — leadership reviews Dec 13; then swap files if
  changed, re-theme to navy/gold and add "Our logo" note on About if
  approved — Kevin / Claude
- [todo] Fill page copy as church/ facts are confirmed — Claude
- [todo] **~80% of V1 ready for leadership's Nov 8 meeting** — Claude
  (copy) / Kevin (facts, photos)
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
- [todo] **Buy DoubleBranchBaptist.org**: church card, auto-renew,
  lock, 2FA, church Gmail — Kevin
- [todo] **Google Business Profile** (Kevin agreed 2026-11-28; start
  now, verification takes days): free, shows in Search and Maps, lets
  us fix Google's misplaced pin. Create under the church Gmail at
  business.google.com, 18670 Old Highway 112, pin 35.073058,
  -94.588978, service times; verify by Google's chosen method
  (postcard/video). Add website URL at launch — Kevin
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
- [todo] Name a second maintainer (editing guide already in
  `docs/README.md`)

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
- **Live stream to YouTube** — now underway (Kevin's priority,
  runs ahead of phase): OBS on the board PC, L-20 over USB, iuZee NDI
  camera bought; sound fixed, NDI not yet. Detail in church/media.md;
  D8 closed: camera bought, streaming to start mid-Dec. (Kevin,
  2026-11-15)
