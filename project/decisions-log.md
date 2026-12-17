# Decisions Log

APPEND-ONLY LOG. Never rewrite past entries; corrections get an
explicit dated note.

## 2026-10-19
- **Project shape** — Kevin. Kevin (member, volunteer) drives; pastor
  approves content before it's public. Why: Kevin's role in the church.
  Reopen if: a staff member or team takes ownership.
- **Hosting: GitHub Pages, no custom domain for now** — Kevin. Why:
  free, served from this repo. Reopen: custom domain in Phase 4.
- **V1 scope: visitor essentials, sermons, events & calendar, online
  giving** — Kevin.
- **PM style: phased roadmap + backlog** — Kevin.
- **Repo visibility: decide later** — Kevin. Consequence: root Privacy
  rule treats repo as public from day one. Open as D1.
- **Photos: no identifiable children** — Kevin; pending pastor (D4).
- **Git: LifeOS rules + publish gate** — Kevin. After launch, public
  content changes need logged pastor approval before merging to main.

- **CLAUDE.md files approved** — Kevin. Merged to main.
- **Approvals come from the leadership team, not the pastor alone** —
  Kevin. Mechanics open as D6. CLAUDE.md wording change held for review.
- **Sermons: audio-only first; no media budget** — Kevin. Why: no
  budget; audio is cheaper and an improvement over phone video. Reopen
  when a budget exists.
- **Bylaws exist; copy to be obtained** — Kevin.
- **Leadership approval wording in CLAUDE.md files approved** — Kevin.
  Leadership team = pastor and deacons.
- **D5 page list: Pastor & Staff merged into About** — Kevin. Why: the
  church has no staff in the usual sense; About carries blurbs for the
  pastor, deacons, and ministry leaders instead. V1 is now 7 pages:
  Home, Plan a Visit, About, Sermons, Events & Ministries, Give,
  Contact. Reopen if: the leaders section outgrows the About page.
- **D2 site stack: Jekyll (GitHub Pages' built-in)** — Kevin. Why:
  service times appeared in 10 places in plain HTML; Jekyll keeps
  shared pieces (header, footer, times) and changing lists (events,
  ministries) in one file each, with no tooling on our side. Cost: a
  data-file typo fails the Pages build (last good site stays up; GitHub
  emails the error). Reopen if: a successor finds it harder than plain
  HTML in practice.
- **D1 repo visibility: public** — Kevin. Why: free GitHub Pages, and
  a shareable draft preview now. History scanned first: no private
  content; the initial commit's author email is Kevin's personal Gmail
  and becomes public (Kevin told). Leadership hasn't been told yet;
  the preview carries a draft banner and noindex. Reopen if:
  leadership objects, or private content ever needs to live here.
- **docs/CLAUDE.md Jekyll stack wording approved** — Kevin. Merged.
- **Publish gate starts at launch (`preview: false`), not when Pages
  turns on** — Kevin approved; root CLAUDE.md merged. Why: lets the
  draft preview stay online while content is still changing. Reopen
  if: the draft is mistaken for the real site.
- **Tracker sync steps in project/CLAUDE.md** — Kevin approved; merged.
  Sessions read the tracker at start and refresh it at journal time;
  repo wins on conflict.

## 2026-10-21 — Tracker sync
- **Church email: doublebranchbaptist@gmail.com** — Kevin set it up
  (backlog *Proposed* item, chosen on the tracker). On the Contact
  page. Who holds the login is open; recommendation stays 2 leaders.
  Leadership not yet asked.
- **D7: YouTube** (option A) — Kevin's choice; leadership to confirm
  Nov 8. Why: the Facebook group is private, so it can't serve
  visitors; Kevin wants the Sermons page to embed the latest/live
  service. Reopen if: leadership prefers another home.
- **No Facebook link on the site** — Kevin: the group is private.
- **Targets: ~80% V1 at leadership's Nov 8 meeting; launch around New
  Year 2027** — Kevin. Leadership hasn't agreed the date.

## 2026-10-22
- **Nov 8 handout: build it** — Kevin approved the *Proposed* item.
  Format: one-page letter PDF in the site's colors, QR to the preview;
  not committed (printed material, not site content). Leadership
  questions on it match decisions-needed.md.
- **YouTube channel target: before Nov 8** — Kevin. Why: a working
  Sermons page makes the ~80% draft more convincing at the meeting.

## 2026-11-08 — Leadership meeting (handout answers, per Kevin)
- **OK to proceed with the website** — per Kevin, leadership approved.
- **D6 approvals: one designated approver — Kevin** — per Kevin,
  leadership approved. Kevin signs off on site content for the team
  after the team has had the preview link a week (the handout wording).
  Why: keeps approvals from waiting on a full meeting. Note: Kevin both
  builds and approves; approvals-log entries should still say what was
  shown to the team. Reopen if: leadership wants to see changes first.
- **D4 photo policy adopted as written** — per Kevin, leadership
  approved: no identifiable children, ever; adults only with their OK;
  building, grounds and groups from behind are fine. Who can say yes
  to a photo: the person in it.
- **D7 sermons on the church's YouTube channel** — per Kevin, leadership
  confirmed. Channel already live and embedded.
- **Launch target: New Year 2027** — per Kevin, leadership agreed.
- **OK to ask leaders for About-page blurbs** — per Kevin, leadership
  approved.
- **Leaders' names may be published** — per Kevin, leadership approved
  (approvals-log.md).
- **D3 online giving: still open** — leadership is comparing options,
  including Venmo.

## 2026-11-08 (evening)
- **Upcoming events come from the church Google Calendar** — Kevin
  (sent the calendar link, doublebranchbaptist@gmail.com, main
  calendar). Embedded on Events in agenda view, plus Google/iCal
  subscribe links; `_data/events.yml` removed. Why: one place to add
  events, no site edit, past events drop off automatically. Cost:
  Google's look, and everything on that calendar is public. Reopen if:
  the look matters more than simplicity (API-key version), or private
  events need to live on the same calendar (use a separate public one).
- **Correction/update (2026-11-08):** the Events page uses a separate
  public events calendar on the church account, not the main calendar
  — Kevin created it. Removes the "private items leak" risk above.
- **Color-coded ministry calendars** — Kevin. One public calendar per
  ministry (Church-wide, Men's, Women's, Youth, Golden Days), shown in
  one embed with Google palette colors (Men's = Basil green, Kevin's
  choice; others Claude's: Blueberry, Grape, Tangerine, Peacock), a
  text key, and per-calendar subscribe links. Why: Google doesn't show
  per-event colors publicly. Reopen if: colors should change (edit
  `calendars` in _data/church.yml).
- **Calendar colors changed (2026-11-08)** — Kevin: Church-wide deep
  red (Tomato #D50000), Men's strong blue (Blueberry #3F51B5), Women's
  strong pink (Cherry Blossom #D81B60, extended palette — check it
  renders in the embed), Youth orange (Tangerine #F4511E), Golden Days
  gold (Banana #F6BF26). Nearest Google colors to Kevin's words.
- **Calendar colors/names revised (2026-11-08)** — Kevin: Church-wide
  darker, rust or brown → trying custom rust #9C3D16 (fallback Cocoa
  #795548); Women's pinker → trying custom #EC407A (fallback Cherry
  Blossom #D81B60). Names: Men's Ministry, Women's Ministry, Youth
  Ministry. Custom hex in the embed is unverified; Kevin checks.
- **Custom calendar colors confirmed (2026-11-08)** — Kevin: rust and pink render correctly in the embed; custom hex colors work.

## 2026-11-17
- **Custom domain: buy DoubleBranchBaptist.org now, connect at launch**
  — Kevin. Reopens "no custom domain for now" (2026-10-19). Why: ~$12/yr
  (Kevin checked: available); buying now keeps the name from being
  taken; connecting at launch (Phase 3) means the congregation's first
  address is the permanent one. Pay with the church card so renewal
  doesn't lapse on a personal card. Church card use is on the
  leadership list. Reopen if: leadership won't fund it.

## 2026-11-28 — Google Business Profile: go
- Decided by Kevin. Moved from Proposed to Phase 3 backlog, started
  ahead of launch because verification takes days. Why: free; the main
  way people find a church on Search/Maps; fixes Google's misplaced
  address pin. Needs the church Gmail login (held by leaders). Reopen
  if leadership objects to a public listing.

## 2026-12-01 — What goes on the site from the bylaws and statement of faith
- Decided by Kevin (32 questions). Bylaws treated as adopted.
- On site: founded 1870 (About + Home intro); "Southern Baptist" on
  Home, About and search text; full affiliation (SBC, BGCO, LeFlore);
  beliefs = Claude summary (pastor to review, draft-tagged) + PDF
  link + every article verbatim with references, one fold-out each,
  no preamble; short "How our church is led" paragraph; one-line
  deacon description; leadership team mentioned, not listed; "east of
  Poteau" on Plan a Visit; one line pointing faith/baptism/joining
  questions to the pastor; welcome team (Visit) and media ministry
  (Sermons) mentioned; About intro adapted from the bylaws preamble.
- Off site: covenant, membership process, baptism and Lord's Supper
  details, business meetings, missions giving, all internal/financial
  procedures. Wednesday stays "Bible study". Why: keep bylaw material
  out unless a visitor needs it (Kevin). Reopen if leadership asks
  for any of it.

## 2026-12-01 — Draft logo on the preview site
- Decided by Kevin. Logo is a first draft for leadership's Dec 13
  meeting. Placed: header (white mark + text name), Home hero (white
  full logo as the h1), browser tab/phone icon (cross). No "draft"
  label (preview banner covers it). Traced to SVG by Claude. Site
  colors stay pine/clay until approval; re-theme to navy/gold after.
  Reopen if leadership rejects or changes the design.
- Mission statement: none exists; dropped for now (Kevin). Home gets a
  "What we believe" tile now, before the pastor's review (Kevin).

## 2026-12-01 — D8 live-stream budget: closed, not needed
- Per Kevin: budget approval not needed; camera already bought;
  streaming to begin within about two weeks. Camera-framing rule
  (pulpit/platform only) was never decided; raised with Kevin in chat.
  Reopen if more equipment spending is proposed.
- Kim Standridge's name approved for the site (Kevin, as designated
  approver). Children's church exact ages: left off the site (Kevin).

## 2026-12-01 — Live-stream camera framing
- Pulpit and platform only; the congregation is not shown. Per Kevin,
  already decided before today (decider and date not recorded). Why:
  privacy rule — no identifiable children, adults only with consent.
  Reopen only with leadership approval and a consent plan.

## 2026-12-01 — Logo handout for Dec 13
- Kevin's choices: designer gave no meanings; name origin unknown;
  hills = Poteau area / Cavanal Hill; lead meaning = Christ the Branch
  and His branches; verses quoted KJV; only design request to
  leadership = a one-color version (Claude's other design notes
  dropped); after approval, a short "Our logo" note on About. Creek
  reading held back until the name's origin is confirmed.

## 2026-12-05 — About lists pastor, deacons and leadership team only
- Kevin: remove Sunday school and ministry leaders from About; keep
  the pastor and both deacons; add a "Leadership team" group: John
  Marshall, Curt Leming, Sam Abbott. Why: not recorded (Kevin's call).
  Ministries stay on Events & Ministries without names. Reopen if
  leadership wants ministry leaders named again.

## 2026-12-05 — Note to the entry above (why ministry leaders came off)
- Why (Kevin, same day): simpler to maintain over time — ministry
  roles change as people come and go; pastor, deacons and leadership
  team change less often. Curt's card keeps the Leming couple blurb
  and photo as approved (Kevin). Reopen as above.

## 2026-12-07 — About drafts untagged; leadership reviews at full-site review
- Decision (Kevin): remove the "Draft: awaiting the pastor's review"
  tags from About (intro, beliefs summary, "How our church is led").
  Leadership will review and finalize them when Kevin shows them the
  whole site, not as a separate pastor review.
- Why: one review sitting instead of two; launch is ~3.5 weeks out.
- Reopen if: leadership asks for changes at that review.
- Also per Kevin: BF&M Articles XVI–XVII left alone for now; online
  giving and church history stay [TBD]; building photo coming soon.

## 2026-12-07 — Men's ministry description: no retreat mention
- Decision (Kevin): the Men's description doesn't mention the spring
  men's retreat.
- Why: Kevin's call; the retreat is still being planned.
- Reopen if: Kevin wants a public mention once the retreat is set.

## 2026-12-13
- **Site moves off Kevin's personal GitHub to a church-owned account**
  — Kevin ("I need to at least move it to a church page"). Why: site
  shouldn't depend on one volunteer's personal account. Form assumed:
  free GitHub organization, before the domain is connected. Platform
  (stay on GitHub vs a site builder) not decided. Reopen if the church
  switches to a hosted builder instead.
- **Danny is the temporary backup site maintainer** — Kevin. Why: Kevin
  is the only one able to update the site. "Temporary": the church
  needs a church admin, who would own it long term (Kevin: "a whole
  nother story", not pursued here). Reopen when an admin exists or
  leadership decides D9.
- **Domain purchase approved** — leadership approved, per Kevin. Dec 13
  leadership meeting cancelled; approval given outside it. Closes the
  "leadership won't fund it" reopen condition of 2026-11-17. Church
  card not separately stated; assumed per 2026-11-17 plan.

## 2026-12-17
- **Logo approved; site stays in its current colors** — leadership
  approved, per Kevin. Kevin: "website is approved as is" — supersedes
  the plan to re-theme to navy/gold and add an "Our logo" note if the
  logo was approved (decisions-needed, 2026-12-01). Reopen if
  leadership asks for brand colors or the logo meanings on the site.
- **Launch now; announce to the congregation Sunday Jan 3, 2027** —
  Kevin. Domain connect started 2026-12-17 so DNS/HTTPS settle before
  the announcement. Reopen: none expected.
