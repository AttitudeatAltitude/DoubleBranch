# Session Log

APPEND-ONLY LOG. Dated: work done, suggestions made, phase retros.

## 2026-10-19 — Project setup
- Asked Kevin setup questions (role, hosting, V1 scope, PM style,
  visibility, existing presence, photos, git flow).
- Existing presence: sermons broadcast live on Facebook from a
  member's phone; intent to move to YouTube eventually; need proper
  streaming equipment. No website, no giving provider.
- Built repo structure from LifeOS conventions: root + project/,
  church/, docs/ domains. Church name/city taken from LifeOS
  Faith/practices.md (only public facts copied).
- Suggestions made: Google Business Profile; events inbox;
  audio-first sermon archive (all in backlog.md *Proposed*).

## 2026-10-19 — Setup follow-up
- Kevin approved CLAUDE.md files → merged to main.
- Recorded address + service times (confirmed), bylaws to-do,
  audio-only first with $0 budget, leadership-team approvals.
- Leadership change applied to non-instruction files directly; CLAUDE.md
  wording held on branch per root exception 2.
- Suggestion: verify the map pin for the county-road address (backlog
  *Proposed*).

## 2026-10-19 — Soundboard + contact gap
- Merged leadership-team CLAUDE.md wording (approved).
- L-20 records to SD card → $0 audio path; drafted church/audio-guide.md
  (new REFERENCE file; church/CLAUDE.md file list held for review).
- Found: no phone/email means the Contact page has nothing to show.
- Suggestion: free church-owned email account (backlog *Proposed*);
  D7 opened for sermon audio home.

## 2026-10-19 — Site skeleton (design pass)
- Kevin asked to start the site skeleton ahead of Phase 2, focused on
  design. Built docs/: 8 pages per the roadmap draft list (D5 still
  open) + one stylesheet. Plain HTML/CSS, no JS, system fonts, so it
  follows the standing D2 default (option A). D2 itself is still open.
- Design: pine green / cream / clay palette, serif headings, 18px body,
  hills SVG in the hero instead of photos, text wordmark + placeholder
  mark (not a logo). Facts used: name, address, service times only
  (confirmed in facts.md); everything else is a visible `[TBD]`.
- Preview safeguards: "Draft preview" banner and `noindex` on every
  page; remove both at launch.
- Verified with Playwright at 390px and 1280px: no overflow, internal
  links resolve, color pairs ≥ 5.4:1 contrast. Fixed stacked cards
  overlapping on phone.
- Suggestion: building photos to replace the illustrated header
  (backlog *Proposed*).

## 2026-10-19 — Visitor answers + About merge
- Kevin answered 5 of 6 Plan a Visit questions (dress + James 2:1–4,
  ~1 hr, hymns/piano + newer songs to tracks, parking obvious, no
  stairs) → facts.md, then visit.html. Kids/nursery still TBD.
- D5 decided: Pastor & Staff merged into About, which now has pastor,
  deacon, and ministry-leader cards (all TBD). Site is 7 pages.
- Explained Jekyll for D2 in chat; D2 still open.
- Building photos agreed → backlog with timing guidance. James verse
  shown as reference only. Quoting it needs the church's translation.

## 2026-10-19 — Jekyll conversion
- D2 decided: Jekyll (Kevin). Converted docs/: `_layouts/default.html`
  (header/nav/footer/banner), `_includes/` (service times, address,
  hills), `_data/` (church, services, nav, events, ministries).
  `_config.yml` `preview: true` drives banner + noindex; excludes
  README.md and CLAUDE.md from the published site.
- Built locally with Jekyll 3.10.0 (GitHub Pages' version). Verified 7
  pages at 390/1280px, links, launch mode (preview false → no
  banner/noindex), and a sample event rendering.
- Facts: nursery + children's class; directions by the bend (no
  landmark) → facts.md, visit.html.
- docs/CLAUDE.md "stack pending" wording update held on its own branch
  for review (root exception 2).
- Suggestion: Events first page on a data file. Done as part of the
  conversion, since Kevin had agreed to Jekyll.

## 2026-10-19 — Going public (draft preview)
- Merged docs/CLAUDE.md Jekyll wording (Kevin approved).
- D1 decided: public (Kevin). Scanned full history first: clean apart
  from Kevin's personal email as the initial commit's author.
- Can't change repo visibility or enable Pages from the session (no
  tool for repo settings) → Kevin does both; steps in chat + backlog.
- Found: root publish gate triggers on "GitHub Pages is live", which
  would put every draft edit behind leadership approval. Proposed
  re-keying it to launch (`preview: false`); held on
  `claude/publish-gate-preview` for review.
- Backlog *Proposed* unchanged at Kevin's request (schema.org data,
  Google Business Profile stay proposed).

## 2026-10-19 — Pages verified
- Kevin made the repo public and enabled Pages. Verified: API shows
  `visibility: public`, `has_pages: true`; first "pages build and
  deployment" run (commit 8213b80) succeeded in build, report and
  deploy, with no Jekyll warnings.
- Session network can't reach github.io or the artifact store, so the
  live pages weren't fetched directly. Published bundle 7,335 B vs.
  local `/docs` build 7,171 B gzipped (zip wrapper accounts for the
  difference) → Pages built from `/docs`; notes and CLAUDE files not
  published.

## 2026-10-19 — Address correction
- Kevin: address didn't populate properly on the preview → street
  address now 18670 Old Highway 112 (city/ZIP unchanged). Updated
  facts.md first, then `_data/church.yml` (address + Maps link) and
  contact.html's description. Built and checked: new address on all 7
  pages, old one gone.
- Follow-up: the site was fine; Google drops the pin too far down the
  road. Added optional `map_pin` (lat,long) to `_data/church.yml`;
  `_includes/maps-url.html` uses it for every Directions link (Google
  directions to the exact point), else falls back to address search.
  Both modes tested. Waiting on Kevin's coordinates. Map-pin *Proposed*
  item replaced by a backlog task.
- Kevin may have given the wrong number: switched to 18650 Old Highway
  112 to test the pin; facts.md marks it unconfirmed until he checks.
- 18650 pinned the house next door. Kevin sent coordinates → `map_pin`
  set; Directions links now route to the exact point. Street number
  still unconfirmed (backlog).
- Closeout: all branches merged to main; backlog tidied (visitor copy
  done, editing guide done, missing facts listed). Street number left
  open at Kevin's request.

## 2026-10-19 — Tracker board
- Kevin asked for a dashboard to track status and give input outside
  Claude Code. Asked first: two-way, 50s atomic-age theme, Kevin only,
  all sections.
- Built https://claude.ai/artifact/Lp771qVc4DGzWEckWZH3gB: phase dial,
  next moves, quick links, key facts, then answer boxes (9 questions),
  to-dos (8), leadership decisions (6, with recommendations), notes to
  Claude, ideas (3, approve/not now), completed (9). Data in the
  artifact's db: `board/status`, `items/*`, `notes/*`; rules: owner-only
  read and write (checked: editor-level read sees nothing).
- Kevin's saves set `savedAt` + `synced:false`; Claude records them in
  the repo and sets `synced:true`. Repo stays the source of truth.
- Sync steps for project/CLAUDE.md held on `claude/tracker-sync` for
  review (root exception 2).

## 2026-10-21 — Tracker sync, deacon buy-in
- Kevin: talked to a deacon on 2026-10-20 — on board and gathering
  content. Informal; not a leadership approval (none recorded).
- Synced tracker saves: church email, D7 = YouTube, Facebook group is
  private, no translation needed, note: Nov 8 leadership meeting and
  New Year 2027 launch target. Recorded in church/ and project/.
- Site: Contact shows the church email (from `_data/church.yml`) and
  drops Facebook; Sermons and Home say services will stream on YouTube,
  with a [TBD] for the channel link/embed. Built with Jekyll 3.10.0:
  mailto renders; no "Facebook" left on any page.
- Suggestion: one-page handout for the Nov 8 meeting (backlog
  *Proposed*).

## 2026-10-22 — Nov 8 handout
- Kevin: church leaders hold the email login (Kevin doesn't yet); a
  deacon is gathering the bylaws, the mission statement and the street
  number; YouTube channel targeted before Nov 8. Recorded in facts.md,
  backlog.md, tracker.
- Built the handout draft: HTML → Chromium PDF, one letter page, QR
  (python `qrcode`, SVG) to the preview URL. Seven tick-box questions =
  the leadership list. No names besides "Questions: Kevin". Sent to
  Kevin; rebuild ~Nov 5.
- Suggestion: add the church email as a Google account's recovery
  contact for the YouTube channel, so the channel is owned by the
  church, not Kevin's personal account (see next-steps).

## 2026-11-06 — Status check, Kevin's facts
- Status for Kevin: no input since Oct 22; handout rebuild (due ~Nov 5)
  not done; site ~50% by TBD count (33). Tracker: no unsynced saves.
- Kevin, in chat: LeFlore Baptist Association; nursery rooms; Sunday
  school classes; bylaws still pending; names of pastor, deacons,
  youth leader, adult-class teachers. Recorded in church/ and on About,
  Visit, Events. Names withheld from repo and site — root Privacy rule
  needs public approval; asked Kevin. About now has 2 deacon cards and
  per-class teacher cards. Built with Jekyll 3.10.0.
- Suggestion: name-consent line on the Nov 8 handout (backlog).
- Later: Kevin answered nursery hours, Monday Bible studies, youth
  meetings; unsure about the children's class, so the site no longer
  claims one. Rebuilt the Nov 8 handout (one letter page, QR, done
  list, still-needed list, 7 decisions, name-consent table with blank
  names, no names printed). Kevin agreed to the consent table. PDF sent,
  not committed.

## 2026-11-08 — YouTube linked
- Kevin: channel live at @DoubleBranchBaptist, no videos. Sermons page
  links it (URL in _data/church.yml); embed waits for a video and the
  channel ID. Couldn't open youtube.com from the session (proxy).
- Suggestion: post a short welcome or test-recording video first so the
  channel isn't empty when leadership or visitors follow the link.
- Kevin: channel is under the church's Google account; uploading the
  Nov 8 sermon today. Embed waits on the channel ID.
- Kevin uploaded the Nov 8 sermon and sent the channel ID. Sermons now
  embeds the uploads playlist (UU + ID, youtube-nocookie) so new
  uploads show without edits; "Watch live" links to @…/live rather
  than a live embed, which shows an error when not streaming. Couldn't
  play it from the session (YouTube blocked) — Kevin to check.
- Kevin: sermon embed plays. Leaders' names allowed to be published;
  list given (no deacons). Names on About; children's church added to
  Visit and Events. Logged in approvals-log; asked about deacons and
  the rest of the meeting's answers.
- Deacons added to About; approval confirmed as from the Nov 8
  meeting (dated clarification in approvals-log); children's church
  "school age", during 11:00. Asking the handout decisions one by one.
- Recorded the Nov 8 meeting (asked Kevin one by one): go-ahead, D4,
  D6 = Kevin approves, D7, New Year 2027, blurbs all approved; D3 open
  (comparing, incl. Venmo). Phase 0 exit met except D3 — proposed
  closing it and carrying D3 to Phase 2. Root CLAUDE.md still calls D6
  open — needs an edit, held for review (standing-instruction file).
- Giving comparison: one-page PDF (Venmo charity, Tithe.ly, Givelify,
  Zeffy) from web search of vendor pages and 2026 reviews; not
  committed. Summary in decisions-needed D3.

## 2026-11-08 — Phase 0 retro (closed with Kevin's OK)
- Took 20 days (Oct 19 → Nov 8). Leadership said yes to everything
  asked except D3 giving, carried to Phase 2.
- What slowed us: a 15-day gap (Oct 22 → Nov 6) with no new facts and
  no session; the handout rebuild due ~Nov 5 slipped because work only
  happens when Kevin opens a session. The batched one-page handout
  worked: seven decisions answered in one meeting.
- Change proposed: a weekly scheduled check-in (backlog *Proposed*).
- Kevin approved the CLAUDE.md D6 wording; merged. Fixed docs/README
  (YouTube, no Facebook). Scheduled "Weekly website check-in" (Sun
  2:39 PM CT, fresh session; stores no repo/connectors — first run
  Nov 15 to confirm). Wrote the editing guide as a Claude Doc for a
  non-Claude editor.
- Tracker brought current (was Oct 22): phase 1, next moves, facts,
  links (Sermons, YouTube, editing guide); answered questions and
  decided items moved to Completed; new questions (Monday/youth times,
  children's ages) and to-dos (giving, check-in); D3 options updated.
  Kevin named as contact in the editing guide.

## 2026-11-08 (evening) — Google Calendar on Events
- Kevin asked how to show Google Calendar events; sent the church
  account's calendar. Events page embeds it (agenda, Central time)
  with subscribe buttons; events.yml removed; README, church/events.md,
  editing guide and tracker links updated. Couldn't verify it's public
  (Google blocked). Built with Jekyll 3.10.0; phone width checked.
- Suggestion: keep a separate "Double Branch Events" public calendar so
  personal or private items on the church account's main calendar never
  show on the site.
- Kevin made a separate public events calendar (suggestion taken);
  site switched to it (calendar_id in _data/church.yml). README,
  church/events.md, editing guide updated.
- Kevin asked for Google's color labels on the site; per-event colors
  don't carry to public embeds, so set up one calendar per ministry
  (5), color-coded with a key and subscribe links per calendar. New
  ministry named: Golden Days (details unknown, [TBD] on Events).
- Kevin set calendar colors (red, blue, pink, orange, gold); Golden
  Days = seniors ministry, leader TBD — added to Events and an About
  card with [TBD] name. Women's pink is from Google's extended palette;
  Kevin to confirm it shows in the embed.
- Kevin: church-wide darker (rust/brown), pinker pink, names capitalized; custom shades tried, Kevin to check.
- Kevin: calendar colors look good on the live site — custom hex colors work in the Google embed. Session closed for the night.

## 2026-11-15 — Live-stream plan recorded
- Kevin: Windows 11 PC at the board, church internet, goal to stream
  live to YouTube via OBS + L-20 USB; PTZ camera under consideration.
  Recorded in church/media.md and sources-log; backlog Proposed item
  "Live stream to YouTube" added.
- Kevin: audio uploads running two weeks; sound booth operator runs the
  stream; expected budget ≤$1,000 total / ≤$500 camera. media.md,
  backlog (audio done, old video item folded into live stream) and D8
  added to decisions-needed.
- Kevin asked for the full requirement list: Claude Doc "Live Stream
  Equipment List" (private to Kevin) — shopping list, camera options,
  what's owned, pre-purchase checks, leadership questions. Summary in
  media.md, D8, backlog. Suggestion: return window ≥30 days so a test
  Sunday happens before the return deadline.
- Kevin asked for a step-by-step setup list in aviation-mechanic
  language for a novice: added "Setup Procedure" tab to the equipment
  doc — 9 task cards (STE style, WARNING/CAUTION/NOTE, sign-off,
  discrepancy log), troubleshooting table. L-20 USB routing and camera
  remote steps point to the manuals (not verified).
- Kevin asked for the setup list as an app: published "Live Stream
  Setup" artifact (tabs per task, tickable steps, recorded values,
  sign-off + discrepancy log, per-date Sunday checklist, shopping
  tracker; shared db Claude can read). Store empty at publish.
- Closeout: tracker synced (audio items done, live-stream Task 1 todo,
  D8 decision, app + doc links); next-steps rewritten. Kevin starts
  Task 1 at church this evening. Unchecked: whether the 2:39 PM weekly
  check-in reached the repo (no commit from it on main).

## 2026-11-15 (evening) — Live stream Task 1 passed
- Read app: Task 1 Pass (~99 Mbps up, i5-8265U/8 GB/UHD 620, cable);
  Task 2 OBS + L-20 driver done, stopped at connecting L-20. Expanded
  app Task 2 into Part B2 (port shape, data cable, no hub, Device
  Manager and Windows input checks, 48 kHz, driver v2 supplementary
  manual). Doc Setup Procedure tab not updated — app is ahead.

## 2026-11-17 — Custom domain
- Kevin asked how to get a domain. Gave registrar/DNS steps for GitHub
  Pages; site links are relative, so no code change needed. rdap.org
  blocked from the session — availability not checked by Claude.
- Kevin: DoubleBranchBaptist.org available, ~$12/yr, church card.
  Logged decision; backlog buy + connect items; roadmap moves domain
  from Phase 4 to Phase 3; next-steps rewritten (also updated stale
  Task 1 item). Reminder scheduled Sun Nov 22 9 AM Central.
- Connect steps given: verify domain in GitHub profile Settings →
  Pages (TXT); A @ 185.199.108–111.153; AAAA 2606:50c0:8000–8003::153;
  CNAME www → attitudeataltitude.github.io; repo Settings → Pages →
  custom domain (adds docs/CNAME); Enforce HTTPS once cert issues.

## 2026-11-25 — Camera bought
- Kevin sent the box label: iuZee 4K AI NDI PTZ, IUZ-UHD20U-4KN.
  Recorded in media.md; app Buy tab marked Received, mount noted as
  included; new app Task 6 Part 0 bench test (contents, serial, return
  date, PoE check, NDI in OBS, remote) before mounting. Read app: Task 2
  L-20 connection checks not ticked; Task 3 live streaming enabled
  today. Asked Kevin: was D8 approved, price/return date, PoE.

## 2026-11-28 — Static on the test stream
- Read app: Tasks 1, 2, 4 signed off Pass; Task 3 B6–B7 not ticked;
  Task 5 stopped at s5; Task 4 "bitrate" field reads 160 (likely the
  audio value — label changed to "Video bitrate"). Kevin: sound comes
  through with static. Added app Fix tab procedure "Static in the
  sound" (locate, level, 48 kHz L-20/Windows/OBS, Listen-to-device,
  driver buffer, power/USB, ground loop, bitrates, monitoring).
- Kevin: the fault is broken-up (choppy) sound, not hiss; room sound
  clean (app step 1). Added choppy-sound path to the app procedure:
  OBS recording test, then driver buffer, power, USB selective
  suspend, close programs, listen on a phone not the PC.
- Kevin: buzz/choppy only while talking, also in the local recording
  (room clean). Likely overload into the USB feed or sample-rate
  mismatch. Added app procedure Part 0: master meter/gain, OBS filters
  off, Windows level 100 + 48 kHz format, OBS 48 kHz + re-record.
- Camera: USB picture fine; NDI source listed in OBS but black; camera
  IP times out in browser. Likely camera on a different subnet (factory
  static IP) — discovery crosses, video doesn't. Told Kevin: ipconfig vs
  camera OSD network menu, set camera DHCP or same-subnet static, ping,
  then web page/NDI. App not changed (Kevin asked).

## 2026-11-28 — Address and mailing address
- Kevin: street number 18670 (not 18650); no phone; PO Box 585,
  Poteau, OK 74953. Site: church.yml street + maps_url, new `mailing`
  field shown on Contact (plus "no church phone, email is best") and
  Give ("By mail"; payee still [TBD]). Directions still use the pin.
- Synced 3 tracker answers from Nov 25 (Monday 6:30 PM usually, youth
  same times, events in calendar) into ministries.md and the
  Events & Ministries page. Jekyll 3.10.0 build checked.
- Suggestion: Google Business Profile — address now settled, so it's
  unblocked; verification postcard goes to the PO Box or street
  address (Google decides), ~20 min + waiting for the card.
- Later: Kevin gave payee (the church), in-person giving (plates during
  worship singing), Golden Days (events only; leader named — kept out
  of repo pending publish OK), stream sound fixed / NDI not, OBS linked
  to YouTube account. Give page now has no [TBD] except online.
  Drafted a leader-blurb request text for Kevin (chat only). Building
  photo exists on church computer — Kevin to send.
- Kevin agreed to the Google Business Profile: backlog Phase 3, start
  now; decisions-log entry; tracker item moved from idea to todo.
- 2026-11-29: Kevin: PC audio not through L-20 speakers. Claude guessed ch 19/20
  (wrong); Kevin found it: ch 17/18 on USB 1-2. Recorded in media.md
  with the loop warning.

## 2026-12-01 — First leader blurb
- Gave Kevin the leader bio + photo request text (Melody: no kids in
  the photo; Kim: OK to publish name).
- Curt and Noveta Leming: blurb on About; photo cropped 400 px (33 KB)
  to exclude a family canvas with children; .avatar CSS; README lists
  assets/img/. Built with Jekyll 3.10.0, checked at 390 and 1200 px.
- Suggestion: 72 px is small for a couple's photo; consider 96 px
  avatars once a few photos are in (5 min, CSS only).

- Kevin: standing consent for leader bios/photos he sends (logged).
  Johnny Baker blurb + photo on About; wife's and children's names
  held back pending their OK.
- Kevin: Johnny's family OK being named; added to his blurb.
- Kevin's own blurb + photo on About.
- Kevin agreed: leader photos 72 → 96 px (CSS + img attrs).
- Bylaws (adopted 2025) and BF&M 1963 PDF received. Recommendation +
  32 questions to Kevin; decisions in decisions-log.md. Built: About
  intro/beliefs summary/how-we're-led (draft-tagged), 15 BF&M articles
  as fold-outs from _data/faith.yml, PDF in assets; founded 1870 and
  full affiliation; Home intro; Visit (east of Poteau, welcome team,
  pastor line); Sermons (media ministry). PDF has only Articles I–XV.
  Checked at 390 px, no overflow.
- Suggestion: once the pastor OKs the beliefs summary, add the same
  7 points as a 'What we believe' link card on the Home page
  (10 min) — a common first question for visitors. Proposed.
- Kevin: no mission statement (dropped); Home "What we believe" tile
  added. Draft logo: 8 questions; traced PNG to SVG (potracer), white
  versions for header and Home hero, cross tab icon; colors unchanged
  until Dec 13. Logo design notes on the leadership list. Home hero
  logo capped at 320 px on phones so service times stay near the top.
- Kevin: Kim's name OK (on About); children's ages left off; D8
  closed (camera bought, streaming ~mid-Dec).
- Kevin: camera framing = pulpit/platform only (documented).
- Live Stream Setup app v7: Sunday tab adds step p7b (check framing:
  pulpit/platform only) and a CAUTION with the rule; Task 8 s1 now
  says steps 1-15. Equipment-list Doc's Setup tab not yet updated.
- Equipment-list Doc, Setup Procedure tab: Sunday step 'Recall preset 1'
  now adds the framing check; CAUTION with the rule after the service-
  start steps. Doc keeps 14 pre-service steps (app has 15: separate step).
- Logo workshop with Kevin (8 questions); built the Claude Doc
  handout "Double Branch Logo: What It Means" (parts table with KJV
  verses, decision, one-color request, name-origin question).

## 2026-12-02
- Danny Bosco blurb + photo on About (spelling fixed). Checked at
  390 px, no overflow. Leader blurbs now 4 of 9.
- Suggestion: Ruth Bosco's blurb could be asked for alongside Danny's
  if they're family — one conversation instead of two. Proposed.

## 2026-12-05
- About: Ministry leaders group replaced by Leadership team (John
  Marshall, Curt Leming, Sam Abbott); pastor and deacons unchanged.
  Events page's "meet the people who lead each ministry" link
  removed. Checked at 390 and 1200 px, no overflow. Blurbs now
  3 of 6 (Danny, Johnny, Curt).
- Suggestion: one short line under "Leadership team" saying what the
  team does (as the Deacons group has), in words the pastor or team
  supplies — 5 min, tells visitors why these names are listed.
  Proposed.
- Kevin agreed to the leadership-team line, sourced from the bylaws.
  Bylaws original was never committed (sources-log 2026-12-01) and
  the team section wasn't distilled; asked Kevin to re-send it.
  Curt's blurb stays; removal reason recorded in decisions-log.

## 2026-12-07
- Pastor's bio + photo on About (pastor card: 220 px 4:5 portrait, new
  .portrait CSS). Built with Jekyll 3.10.0; checked at 390 and 1200 px,
  no overflow. Blurbs now 4 of 6; waiting John Marshall, Sam Abbott.
- Found: two Python wheels (numpy ~16 MB, potracer) committed at repo
  root, left from the logo trace (2026-12-01). Binaries in history are
  permanent; raised with Kevin rather than removed unasked.
- Suggestion: with the pastor's photo in, add a small "Meet Pastor
  Travis" card on Plan a Visit (photo + one line + link to About) —
  10 min; a known face lowers the barrier for first-time visitors.
  Proposed.
- Kevin agreed: "Meet Pastor Travis" card on Plan a Visit (96 px photo,
  one line, link to About#leaders), above Common questions.
- Bylaws draft 5.15.25 (.docx) received again; section C (Leadership
  team: pastor, deacons, chosen men; 10 duties) distilled to
  beliefs.md. About "Leadership team" now has a one-line note
  summarizing it (Claude's wording, like the Deacons line).
- Removed the two .whl files at repo root (Kevin asked). They stay in
  git history (~16 MB); removing them from history would need a
  force-push, which the repo forbids.
- All checked at 390 and 1200 px, no overflow.
- John Marshall blurb + photo on About; role shows both leadership
  team and youth leader. Blurbs now 5 of 6; Sam Abbott remaining.
  Checked at 390 and 1200 px, no overflow.
- Suggestion: the leader blurbs now mix first person (Travis, John) and
  third person (Danny, Johnny, Curt). Proposed: leave as sent — each is
  the person's own words — unless Kevin prefers one voice (5 min to
  convert, but each person would need to OK the reworded version).
- Kevin asked: all leader blurbs in third person. Travis and John
  reworded (others already third person); held on the session branch
  for Kevin's approval, not merged.
- Sam Abbott blurb (rewritten to third person) + photo cropped to Sam
  only from a family portrait (excludes a young woman who may be a
  minor, and DeLaun). Held on the session branch for Kevin's approval.
- Kevin: the daughter in Sam's photo is an adult and OK to show. Photo
  re-cropped to all three; still held for Kevin's approval.
- Kevin: About draft tags removed (leadership reviews at the site
  walk-through). Drafted Home welcome and Men's/Women's ministry
  descriptions for Kevin's approval (held on branch).
- Kevin: Women's description fine (published); aerial building photo
  added to Plan a Visit; Home welcome rejected ("try again"); Men's
  "needs more". Redrafted both, held for approval.
- Suggestion: use the aerial photo as an Open Graph image so links
  shared on Facebook or by text show the church instead of a blank
  card — 10 min, one line in the layout. Proposed.
- Kevin approved: Home welcome (the "church family" alternative), Men's
  fuller description, and the aerial photo as share preview (og:image;
  URL from site.github.url, so it follows the domain at launch).
  Retreat mention and photo credit still open.

## 2026-12-09
- On site with Kevin: fixed the black NDI camera feed. Camera showed
  192.168.0.206 (fixed; menu can't edit it), PC 192.168.1.125; ping
  failed. PC set temporarily to 192.168.0.100 to reach the camera's web
  page, camera set to static 192.168.1.250 /24 gw 192.168.1.1, PC back
  to DHCP. Ping OK; OBS restarted; "UHD CAMERA (NDI HX2)" listed and
  the picture works. Detail in church/media.md.
- Suggestion: reserve 192.168.1.250 for the camera in the router (or
  confirm it's outside the DHCP range) so no other device is ever
  handed that address. Proposed.
- Started camera presets (pulpit / platform plan given); Kevin out of
  time before saving any. Resume next session (next-steps item 5).

## 2026-12-13 — Domain purchase briefing
- Kevin about to buy DoubleBranchBaptist.org. Briefed: register under
  a church-held account (church Gmail), registrant = the church, 2FA,
  second leader with access; auto-renew on church card; free WHOIS
  privacy; decline hosting/SSL/email/builder upsells (GitHub Pages
  covers hosting + HTTPS). Registrar options: Porkbun (simplest),
  Cloudflare (at-cost, but records must be "DNS only"/grey cloud or
  GitHub's cert fails); avoid registrars whose renewal far exceeds
  first-year price. Prices not checked live by Claude.
- Order at connect time: verify domain in GitHub first (TXT), then
  DNS records + repo custom-domain setting together, never DNS
  pointing at GitHub with no repo claiming it (takeover risk).
- Church card approval still outstanding per 2026-11-17 decision; not
  on the Dec 13 leadership list in next-steps.
- Suggestion: do the GitHub domain verification the day of purchase,
  not at launch; 5 min, blocks anyone else claiming the name on
  GitHub Pages. Proposed.
- Suggestion: free email forwarding (e.g. info@ → church Gmail) via
  the registrar once bought. Proposed.

## 2026-12-13 — Hosting ownership
- Kevin: site is hosted from his personal GitHub (attitudeataltitude);
  doesn't want to keep that forever. Explained: transfer the repo to a
  free GitHub organization owned for the church; history, Pages and
  settings move with it; Kevin and a second leader as owners, Kevin
  can leave later (an org needs at least one owner). Pages default URL
  becomes <org>.github.io/DoubleBranch (no redirect for Pages), so
  transfer before the domain is connected and the github.io link is
  shared. Claude GitHub app must be installed on the org afterwards.
- Suggestion: added to backlog Proposed (move repo to church org).
  Compressed Live stream Proposed item wording to stay under budget;
  detail is in church/media.md and earlier session-log entries.
- Kevin decided the repo moves to a church-owned account (decisions-
  log); backlog item promoted from Proposed to Phase 3. Asked how other
  churches launch sites: explained most small churches use hosted
  builders (Squarespace/Wix/WordPress.com or church platforms), not
  GitHub; trade-off is monthly cost vs. non-technical editing. Prices
  given as rough ranges from memory, not checked live.
- Kevin: he is the only one able to update the site; others haven't
  built one; unsure it'd be maintained if he left. Raised D9 for
  leadership (continuity: GitHub + backup person vs paid builder; rec.
  GitHub + backup). Suggestion: handover guide, backlog Proposed.
- Kevin named Danny temporary backup (decisions-log). Wrote
  HANDOVER.md (root, REFERENCE): what keeps the site alive (domain
  renewal, GitHub login), where accounts live (no passwords), common
  updates, privacy list, troubleshooting, hand-on steps. Linked from
  README. Synced tracker board (was stale since Nov 15).
- Kevin: Dec 13 leadership meeting cancelled; domain purchase approved
  anyway (decisions-log). Leadership list carries to next meeting
  (date unknown). Flagged: full-site review now at risk for New Year
  launch; D6 fallback is sending the preview link a week ahead.

## 2026-12-16 — Domain bought; church GitHub account
- Kevin bought DoubleBranchBaptist.org at Porkbun (registration only,
  no hosting). Kevin created a GitHub account for the church.
- Transfer steps given: if the church account is a user account (it
  has its own login), create a free organization from it; add
  Kevin's account as owner; from Kevin's account, repo Settings →
  General → Danger Zone → Transfer ownership → the org. Then: check
  Settings → Pages (main, /docs) and the new <org>.github.io URL;
  install Claude GitHub app on the org; Danny as owner. Claude's
  session access is to attitudeataltitude/doublebranch only, so a
  new session (or add_repo) is needed after transfer.
- Kevin created org DoubleBranchBaptistChurch and transferred the repo,
  renamed DoubleBranchWebsite; Claude GitHub app installed (session
  can push). New preview URL
  https://doublebranchbaptistchurch.github.io/DoubleBranchWebsite/ —
  Claude can't reach github.io or the Pages API from the session, so
  Kevin checks it loads. Site links are relative (no code change).
  Updated backlog, next-steps, HANDOVER.md, tracker links.
- Kevin: new preview URL loads. Gave org domain-verification steps
  (org Settings → Pages → Add a domain → TXT
  _github-pages-challenge-doublebranchbaptistchurch at Porkbun; keep
  the record permanently; don't use Porkbun's GitHub quick-connect or
  touch the parking records until launch).
- Kevin: doublebranchbaptist.org shows Verified under the org. Domain
  now waits only on launch connect steps.
- Drafted leadership text for Kevin (in chat): preview link + About
  review, logo decision, feedback by Dec 22 so Kevin signs off Dec 23
  under D6; optional second text with giving/EIN, statements, BF&M,
  CCLI, D9. Not yet sent as of drafting.

## 2026-12-17 — Leadership approval
- Exported logo handout as PDF for Kevin (Claude Doc dates changed from
  "Dec 13 meeting" to "leadership's review"). Kevin: leadership approved
  logo and website this morning. Claude started the planned navy/gold
  re-theme; Kevin stopped it ("approved as is"); reverted, nothing
  committed. Logged approval + decision; logo removed from
  decisions-needed. Launch (preview:false + domain connect) now gated
  only on Kevin choosing the date.
- Kevin: start launch now; share with congregation first Sunday of
  2027 (Jan 3). Gave connect steps: Porkbun delete parking ALIAS @ and
  CNAME * (pixie.porkbun.com), keep TXT; add A @ ×4, AAAA @ ×4, CNAME
  www → doublebranchbaptistchurch.github.io; repo Settings → Pages →
  custom domain doublebranchbaptist.org (GitHub commits docs/CNAME to
  main); Enforce HTTPS when cert issues. Layout uses relative paths, so
  the move from /DoubleBranchWebsite/ to the domain root needs no code
  change. preview:false flip: asked Kevin (rec: once HTTPS works).
