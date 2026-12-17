# Working on Service Orders

Read this whole file before changing anything. It is written so a Claude that has never seen
Service Orders can work on it safely. The owner is **Jonna Critchley** (Director of Programs &
Operations, MISMO).

- **For people using the portal**, the guide is the **Help** page inside it (`helpFor()` in
  `index.html`, one version per kind of person). Help is not this guide, and this guide is not Help.
- **When a feature changes, update both in the same change**: Help for the people who use it, this
  file for whoever works on it next, and a line in `CHANGELOG.md`.
- Also follow the `mismo-connected-systems` rules: stay in your lane, every connection is in the
  MISMO Connections Map, never overwrite newer work, keep the safety net working.

## What It Does and Who Uses It

Contractor HQ (named Service Orders and Agreements until November 2026), live at **https://resources.mismo.org/contractor-hq/**.
It holds MISMO's service orders with its contracting companies (the firms whose people facilitate
workgroups, run certifications and do other work for MISMO), and everything that hangs off them:
signing, hours, invoices, expenses and the Master Services Agreement (MSA) extension letters.

| Who | What they see (their Help page) |
| --- | --- |
| **Jonna** (admin; Vanessa can be too) | Everything, across every company: Needs You, Send Orders, Time Submitted, Invoices, Contractor Expenses, Hours Remaining, New Service Order, Service Orders (every order and past year: revise, end or read), Agreements, Company Details, View As, the Status Board |
| **The VP** (Jonathan Kearns) | Awaiting Your Decision: approves (which sends the order to the company) or holds each order; Already Decided |
| **The President** (Brian Vieaux) | Awaiting Your Approval: approves accepted orders, singly or by company, or holds one with a reason; Already Approved |
| **A contracting company's signer or time manager** (one company key) | Its own company only: To Review (accept or ask a question), My Service Orders (This Year and Past Years), the company's month and weeks of hours, My Invoices, My Agreements |
| **A contractor** (hours-only key) | Only their own hours and expenses: My Hours, My Submitted Time, When I Am Away, My Expenses. **Never money** (Decision 26): no rate, no maximum fee, no totals, not even the order document, because the rate is written on it. Their rates never even reach their browser: an hours-only key can read only `orders-public/` |
| **A staff member who asked for a new order** | Only `review.html`, from the email: fill in [bracketed] gaps, change details, approve or send changes back |

Each company sees only its own work because each company's data is a **separate private
repository**, reached with that company's own relay key. A person with one company's key cannot
read another company's files at all; this is enforced by the relay, not by the page.

How a role is decided (`session()` in the relay module of `index.html`): only hours-only keys →
contractor; one company → that company's person; several companies → MISMO staff, and then the
signed-in email is matched against the `vpProduct` and `mismoSigner` in the orders file to tell the
VP and the President from the admin.

## Where Everything Lives

**This repository is public and holds no data.** Never commit a data file, a real company's
figures, a token or a password here. The checks look for keys and tokens on every upload.

| File | What it is |
| --- | --- |
| `index.html` | The whole portal, one file (about 16,600 lines): styles, the relay module, every screen, Help. **Live copy only: never edit it by hand** (see Making a Change). |
| `review.html` | The staff review page for new orders. **Built, not hand-edited**: `python3 tools/make_review.py releases/<v>/index.html releases/<v>/review.html` copies the theme, logo and version from `index.html`. Uses the shared sign-in (`/assets/session.js`) and Team HQ access, because every staff member has Team HQ and not every one has a company key. |
| `expenses-app.js` | The Expenses phone app layer, loaded by `index.html`: the phone-only My Expenses screen (`?app=expenses`), the install tip, the camera/receipt reader (Tesseract, from cdn.jsdelivr.net, falling back to the relay's ask route), and the eight-hour stay-signed-in on a phone. |
| `expenses.webmanifest`, `xp-icon-*.png` | What a phone needs to install the Expenses app on its home screen. |
| `releases/<version>/` | Every saved version, whole. Each one is also its **Test Copy** at `resources.mismo.org/contractor-hq/releases/<version>/`. |
| `LIVE` | The version that is live now (written by Publish a Version). |
| `tools/new-version.sh` | Starts a new version folder from the live one. |
| `tools/make_review.py` | Builds `review.html` from `index.html`. |
| `tests/` | The automatic checks (see The Checks). |
| `.github/workflows/checks.yml` | Runs the checks on every upload. |
| `.github/workflows/publish.yml` | **Publish a Version**: checks a saved version, then makes it live (or rolls back). |
| `CHANGELOG.md` | One line per change people would notice, newest first. |
| `DATA-INVENTORY.md` | The personal data Contractor HQ holds, where, what counts as activity and how many people MISMO's retention rule would clear (CN-226). Update it when a new file or field holds a person's details. |

### The data

- **Each company has its own private repository** `GitMISMO/so-<company>-data`, reached only through
  the shared **save relay**, which Jonna runs since Dec 2, 2026 (Perry before) (`https://rgvdi67cg27o5kcmiytcqbqnrm0hmztx.lambda-url.us-east-1.on.aws`).
  The relay keys are in `window.RELAY` near the top of `index.html`: a full key `so-<company>` and an
  hours-only key `so-<company>-hours` for each company, and `slugs` mapping each key to the
  company's file name (`phoenixteam`, `actualize`, `trex`, `falcon`, `trudigital`). **A new company is
  a change there and in the relay's projects.json, and nowhere else.**
- Inside each company repository:

| Path | What | Written by |
| --- | --- | --- |
| `orders/<slug>.json` | The generated service orders, signers, VP, President, MSA letters, people | The order generator, outside this repo. **Read-only to the page**, so a company cannot rewrite its own rate. `fy26-orders.json` (the source of the 57 FY26 order PDFs) is never modified. |
| `orders-public/<slug>.json` | The rate-free copy hours-only people read | The portal, from `orders/` |
| `revisions/<slug>.json` | Revisions to orders, new orders raised in the portal (`additions`, with their `review`), send dates (`sent`), company details (`details`, including `copyTo`: the addresses copied on the company's invoice emails, CN-367) | The portal |
| `signatures/<slug>.json` | Every acceptance, question, VP decision and President approval, with a snapshot of the order as signed | The portal |
| `notify/<slug>.json` | The email queue (see Connections) | The portal; the email flow marks them sent |
| `hours/<person>-fy<year>.json` | A person's weeks of hours and their expenses; `hours/receipts/` holds receipt files | The person, their time manager, and Team HQ's expense router |
| `invoices/<slug>.json`, `invoices/files/<slug>-<id>.pdf` | Invoices and expense invoices with their PDFs | The company's signer; Jonna's decisions |
| `agreements/<slug>.json`, `agreements/<slug>/<msa>-fy2027.pdf` | Executed MSA extensions from DocuSign | Jonna |
| `agreements/past/<slug>.json`, `agreements/past/files/FY<year>/*` | Past years brought over from Smartsheet (before FY 2027): the company's own records and signed copies, read only. No email approvals here | Loaded once by Jonna (16 Nov 2026) |
| Team HQ data `sopast` (MISMO only) | Index of the Smartsheet email approvals and the 13 former companies' records, with where each file is on the Q Drive (MISMO › Active Documents › Contracts › Consulting Agreements › Service Orders Archive › Company › FY) | Loaded once by Jonna |

- **In Team HQ's data** (`team-hq-data`, relay key `team-hq`, records reached with `readData`/`updateData`):
  `soreviews` (staff reviews of new orders), `sotemplates` (saved New Service Order templates),
  `sodrafts` (Jonna's New Service Order drafts), and the portal reads `people` (staff names and emails
  for the reviewer list; no email saved → first initial + surname @mismo.org). Team HQ itself does not
  read the three `so…` records. Do not move or rename them without telling Team HQ's Claude.
- **The Certification Management System's assessor repositories** (key `as-<slug>`): the portal reads
  `engagements/<slug>.json` for per-review invoicing (see Connections). Optional: if it cannot be
  read, invoices stay hours-only and say why.

### How saving works (do not weaken this)

- Every write goes through the relay module (`window.MISMO_RELAY`, the `R` object). `R.update`
  reads the newest copy, applies **only this change**, and commits with the version it read
  (`parentSha`); if a teammate saved in between, the relay refuses (409) and the change is
  re-applied on top of theirs. Team HQ records use `updateData`, which does the same with the file
  version. **Never write a whole file you read earlier**: always pass a change function.
- Nothing is deleted: ended orders, taken-back invoices, withdrawn reviews and removed templates
  are kept with a state, not removed.
- **View As** never saves (CN-102, Nov 28, 2026). Two locks: the main script's `R` refuses
  `update`, `commit`, `updateData` and `writeData` while viewing as someone (`refuse()` near the top
  of the main script), and entering View As calls `MISMO_RELAY.readOnly(true)`, so the relay module's
  `send()` refuses every POST and PUT before `fetch`: **no save leaves the browser while previewing**,
  whichever function asks. Back to My View unlocks it. Never route a save around `send()`.
- **403 VIEW_ONLY** is the relay's own refusal for a read-only sign-in (the sign-in chip's View As,
  or a View-only account). `fail()` marks it `viewOnly`/`readOnly` and **not** `closed`, so `failed()`
  says it plainly in a toast and nobody is signed out or shown "You Do Not Have Access".

### GitHub's hourly limit (do not weaken this either)

Every MISMO tool reads and saves through the relay's one GitHub account and its 5,000 calls an hour
(CN-014; on Nov 23, 2026 it ran out and every app's saves failed until the hour reset). Since CN-117
(Nov 29, 2026, version 20261129a):

- **Nothing re-reads the relay on a timer, on focus or when the tab shows.** Every read is somebody
  opening or changing something. A timed re-read added later must follow CN-117: busy files every 2
  minutes or more (3 when the tab is idle), everything else every 15 minutes or more, nothing while
  `document.hidden`, one catch-up read when the tab shows again. The checks fail on a new
  `setInterval` or a window/document `focus`/`visibilitychange` listener until that is thought through.
- **A rate-limit answer** (HTTP 429, error `RATE_LIMITED`, or a message containing "rate limit
  exceeded"; `isRateLimited()` in the relay module) pauses every relay read for 5 minutes, or until
  the reset time it gives (`resetAt`/`reset`/`retryAfter` or `Retry-After`, at most 65 minutes). A
  read during the pause is refused **without being sent** (`e.rateLimited`; `failed()` says it
  quietly, and it is never "no access" or a sign-out).
- **A save that hits it is held, never lost**: `send()` holds a POST or PUT and sends it after the
  pause; `update()` and `updateData()` hold the change and then re-read and re-apply it, so a
  teammate's save in between still merges. A quiet line (`#relay-wait`, `.relaywait`) says it will
  save shortly (without naming GitHub, CN-120; the pause itself is a Warning on System Health), and the browser asks before the tab closes while one is held. The line and that
  guard stay (saying "Saving your change now") until the held save has **landed or failed**, not
  just until the pause ends (20261129b; before that the line went a moment before the save was
  sent, and the check was flaky).
  `MISMO_RELAY.limited()` reports the pause. `review.html` does the same for its decisions
  (`tools/make_review.py`).
- Contractor HQ has no GitHub jobs that use a personal key (CN-291, Dec 6, 2026: checked). Its
  workflows run the checks (`contents: read`) and publish (`contents: write`, `pages: write`) with
  GitHub's own token, and the weekly Storage Watch in each `so-*-data` repository reads only its own
  repository with that repository's own token (see Storage Watch).
- The checks force a 429 (`store.limited` in `tests/harness.js`) and test that the change is kept,
  reads pause unsent, and the save lands once after.

## System Health, Not Pop-Ups (CN-120)

Since Nov 30, 2026 (version 20261130a), **nothing on a working screen reports a problem in the
background**: no toast, banner or note names a flow, a GitHub job, a feed, the relay or GitHub's
hourly limit. Jonna hears about failed GitHub jobs and Power Automate runs from the Failure Watcher;
everything else goes on **System Health**.

- Contractor HQ has no System Health page yet, so it is **one quiet line in Setup** (`sect('System
  Health')` in `adminView()`, under Setup in `RAIL_GROUPS`, no count), shown only when the signed-in
  email is Jonna's (`healthIsMine()`: not another admin, not during either View As).
- Record a problem with `MISMO_RELAY.health(level, id, what, fix)` (`'Problem'` or `'Warning'`; the
  same `id` updates one line and keeps its first `since`). `healthList()` reads them, `onHealth()`
  repaints `#sys-health`. It covers what this browser has seen since the page opened.
- What goes there now: GitHub's hourly limit (Warning, from `pause()`); the relay refusing a path
  (`PATH_NOT_WRITABLE`/`PATH_NOT_READABLE`, Problem, from `failed()`); the CMS's
  `engagements/<slug>.json` not reading (Problem, other than 404, no access or the pause); and
  **the email flow**: an unsent notice due more than three hours ago means the hourly flow has stopped
  without failing (`flowHealth()` on the admin view's outbox), a Problem only this page can see.
  And any file read or saved over 716,800 bytes (see Storage Watch).
- **Page errors (CN-473, Dec 12, 2026, version 20261212a)**: `pageError()` in the relay module listens for `window` `error` and `unhandledrejection` and records a Problem `page-error:<message>` (one line per distinct message, at most 20 per page load; "Script error." and ResizeObserver noise are ignored). Never a pop-up. The check *Page errors go on System Health* covers it.
  **CN-571 (Dec 17, 2026, version 20261217a)**: `pageError()` also calls `sendErr()`, which POSTs `{page, msg, src, line, ver}` once per message per load to the relay's `/so-phoenix/errors` (relay request 35, live in MBA Relay Request 17), no sign-in, failures ignored. The relay saves it to `health/errors.json` in that project's repository only while the project has `"pageErrors": true` in projects.json (until then it answers 404 and nothing happens): Jonna's relay chat switches it on.
- **Messages about a person's own action stay**, calmly, without naming systems: "Your change is kept
  here and will save shortly", "This could not load just now. Try again in a few minutes", "This could
  not be saved just now. Nothing was lost". `review.html` (from `tools/make_review.py`) words its
  held decision the same way.
- The check *Background problems go on System Health, not in pop-ups* fails on a toast or banner that
  names GitHub, the relay, a flow, a feed or a job.

## Storage Watch (CN-291)

The relay refuses any file over 1 MB. Since Dec 6, 2026 (version 20261206b) every file is measured
against 70% of that, **716,800 bytes**, in two places:

- **The page**: `watchSize()` in the relay module checks every `read()`, `readRaw()` and every file
  in a `commit()`. One over the line is a Problem on System Health (`storage:<key>|<path>`), naming
  the file and its size in KB, never a pop-up. The check *A file near the relay's 1 MB limit shows on
  System Health* tests it.
- **Storage Watch** (`.github/workflows/storage-watch.yml` in each `so-*-data` repository: phoenix,
  actualize, trex, falcon, trudigital, vianteye): Mondays about 6:41 AM Denver and by its Run button,
  it lists every file's size with that repository's own `GITHUB_TOKEN` (`contents: read`; no personal
  key, it changes nothing) and **fails** with an error naming each file over the line and its size,
  so the Failure Watcher picks it up. It is weekly, not daily, because private repositories use
  GitHub Actions minutes (they ran out on Dec 2, 2026); the page checks on every use in between. A new
  company's data repository gets a copy of the same file.

Sizes on Dec 6, 2026: the largest files are past-year PDFs (up to about 660 KB, loaded once, never
written again) and `agreements/past/phoenixteam.json` (about 300 KB, also loaded once). The files that
grow are `signatures/<slug>.json` (largest about 240 KB) and `notify/<slug>.json`. Hours files are
already one per person per fiscal year. Rolling `signatures/` or `notify/` into one file per month
is not done yet: `notify/` is read and written by the Send Notifications flow, so rolling it changes
the flow (Jonna's decision), and `signatures/` is the record of every order's signing, read whole
to show where each order stands. Storage Watch will flag either one long before it reaches 1 MB.

## Sign-In, Lockouts and View As

- `index.html` has **its own sign-in** (not the shared `session.js`): `loginAny()` tries each key in
  `window.RELAY.projects` with `POST /<key>/auth/login` until one works; the token covers every key
  the person holds. The session is kept in `sessionStorage` (`resources:service-orders:session`)
  and ends when the tab closes or after eight hours.
- **A wrong password counts once.** A 401 stops at once instead of trying the next key (the relay
  locks an account after five wrong passwords, and trying every key used to lock people out after
  one or two tries). A 423 (locked) shows "Your account is locked…" with a link to
  `/reset-password.html`. Jonna can also unlock someone in the Admin Console. The checks test both.
- **The Expenses phone app** (`?app=expenses`, or the installed home-screen app) keeps the session in
  `localStorage` (`app-session`) for eight hours so closing the app does not sign the person out;
  Sign Out clears both.
- **View As** (Setup › View As): Jonna sees exactly what a company person, a contractor, the VP or the
  President sees, read-only. Use it to check a change from someone else's side. It has to show one
  person at one company (many contractors have no account of their own), so it stays Contractor HQ's
  own preview, but it sends reads only (see How saving works). For someone who has an account, the
  sign-in chip's **View As** (`/assets/session.js`, 30 minutes) shows the site exactly as they see it,
  and the relay refuses its saves with 403 VIEW_ONLY. Setup › View As is hidden while that is on.
  The checks test both (View As check; `caseyViewed` in `tests/harness.js` is a View As token).
- `review.html` uses the shared resources.mismo.org sign-in and needs Team HQ access.

## How a Change Goes Live, and How to Roll Back

**Never upload `index.html`, `review.html` or `expenses-app.js` at the top of the repo by hand.**
Every change is a saved version:

1. **Start from the live copy.** `git fetch` and work on `origin/main`. Never upload an older copy
   over a newer one (other Claudes change this repo too; check `git log` first).
2. **Make a new version**: `bash tools/new-version.sh 20261110a` (the date and a letter; it copies the
   version in `LIVE` into `releases/20261109a/`, stamps the version and rebuilds `review.html`).
3. **Edit the files in `releases/<version>/`.** If you changed `index.html`, run
   `python3 tools/make_review.py releases/<v>/index.html releases/<v>/review.html` again.
4. **Update Help** (in `index.html`) and **this guide** if the feature changed, and add a line to
   `CHANGELOG.md` ending with `[<version>]`.
5. **Run the checks**: `npm install` once, then `npm test` (checks the newest version) or
   `node tests/run.js --version <v>`. All must pass. Add a check for a new feature.
6. **Upload** the new `releases/<version>/` folder (and any changed `tests/`, `CHANGELOG.md`,
   `DEVELOPING.md`) to `main`. The checks run on GitHub; a failure emails the uploader.
7. **Try the Test Copy**: `https://resources.mismo.org/contractor-hq/releases/<version>/`. It is the
   real portal on the real data (a tag in the header says so), so try it carefully; anything saved there is saved
   for real. Emails it queues are real emails.
8. **Jonna publishes it**: GitHub › GitMISMO/contractor-hq › Actions › **Publish a Version** › Run
   workflow › the version. It runs every check against that version and only then copies it to the
   top of the repo and writes `LIVE`. GitHub Pages republishes within a minute or two.

**To roll back**, run Publish a Version again with the earlier version (see `LIVE`'s history or
`releases/`). In an emergency, tick *publish without running the checks*.

## The Checks

`npm test` (`tests/run.js`) checks the newest saved version; `--version <v>` checks another.

- **Without a browser**: every script parses; no keys, tokens or passwords anywhere in the repo;
  saving is set right (`window.RELAY` points at the relay with only `so-` keys, hours-only keys
  listed as such, `update`/`updateData`/`review.html` retry on a version clash, every save goes
  through the relay module); every page has its safety list; the version is stamped and the live
  page is a saved version, not a hand upload; the sample data is made up.
- **In a browser** (`tests/harness.js`: a pretend sign-in and a pretend relay with real version
  clashes; `tests/fixtures.js`: two made-up companies, Northwind Facilitation and Bluebird Review
  Partners, with .test email addresses): every screen for staff, VP, President, a company and a
  contractor opens without errors; Help shows the version and the Test Copy tag shows in the header; a wrong
  password counts once and a locked account is told how to unlock; a save on an out-of-date copy
  merges; a new order goes requester › Jonna › VP › company › President with reminders scheduled
  and stopped; drafts save, reopen and send; an approved expense invoice queues the accounts
  payable email with its PDF and Jonna copied; a company's copy list is saved from Company Details and
  copied on its own invoice emails only (CN-367); the Expenses phone app opens.
- **Accessibility** (CN-226, Dec 6, 2026, version 20261206a): every page each kind of person sees, in
  light and dark, the phone Expenses app and the review page are scanned with **axe-core** (a pinned
  dev dependency, run inside the page by `axeScan()` in `tests/run.js`; WCAG 2.1 A and AA rules:
  labels and names, colour contrast, keyboard use). Any problem fails the run with the page, rule,
  element and the fix. So: every `<select>`/`<input>` needs a `<label for>` or an `aria-label` (a
  `<label>` that is only a sibling does not count); never put a button inside something with
  `role="button"` (a drop zone with buttons in it is `role="group"`); small text must reach 4.5:1.
- **Never the real date** (CN-291, Dec 6, 2026): the page in every check starts on `TEST_NOW` in
  `tests/harness.js` (Dec 8, 2026, inside the made-up FY 2027) and its clock runs on from there; a
  check that needs another day passes `now`. Dates a check builds itself are worked out from
  `TEST_NOW`, never from `Date.now()`. Proved by running the whole suite with the computer's clock
  set to the last day of a month and to Dec 31 (`faketime '2027-02-28 12:00:00' npm test`,
  `faketime '2027-12-31 12:00:00' npm test`); do that again after changing how dates are handled.
  A clock past the site's certificate date makes the live `/assets/back.js` download fail, so for
  those runs save it first and pass `MISMO_BACK=<that file>` (Dec 6, 2026: both runs passed).
- **This repository is public: no real company names, people, amounts, rates or contacts in tests.**

## The Browser Tab Icon

Every page (`index.html`, `review.html`, and so every Test Copy) shows the same tab icon as
www.mismo.org, from the one shared copy (Change Notice CN-030, Nov 25, 2026). Each `<head>` has this
one icon line and no other:
`<link rel="icon" type="image/png" sizes="48x48" href="https://resources.mismo.org/assets/favicon-48x48.png">`.
Never copy the image into this repository or add another tab icon; `review.html` gets the line from
`tools/make_review.py`. The page's own `img-src 'self'` already allows it. The Expenses app's
home-screen icons (`expenses.webmanifest`, `apple-touch-icon`, `xp-icon-*.png`) are separate and stay.
The checks test this.

## The Masthead

The masthead is Certification Management's, to the pixel (Change Notice CN-053, Nov 26, 2026), so the
MISMO logo sits in the same spot in every tool. In `index.html` (`.hqtop`, `.logoplate`, `.mastrule`,
`.hqname`) and `review.html` (`.top`, from `tools/make_review.py`):

- The navy bar is `--hq-h:68px`, the white logo box 42px tall (padding 9px 13px, 5px corners, a 1px sky
  line under it), 13px from the top and 22px in from the left; 14px gaps; a 1px divider 42px tall in
  `rgba(80,164,219,.4)`; the name at 16px, weight 500, `#94c8e9`.
- At 560px and below, as the CMS does: the bar is 62px, the box 33px (padding 7px 10px, logo 19px),
  16px in, the divider 40px, the name 13px.
- Everything that sits under the bar uses `--hq-h` (the left menu, the View As bar, the sign-in screen);
  `scroll-margin-top` is 88px and `review.html`'s decision box sticks at 86px. Change the bar's height
  only through `--hq-h`.
- The Expenses phone app (`expenses-app.js`, 480px and below) keeps its own tighter top bar, matched to
  Team HQ's (no 14px gaps).
- The December hat is the shared `/assets/holiday.js`, loaded by `/assets/session.js`. The old one
  (`.santa`, `#mismo-hat`, `data-season`, `season()`) is gone; never add it back.

The checks measure the bar, the logo box, the divider, the name and the left menu at 1440px and 390px.

## The Back Button

The browser's Back and Forward buttons (Change Notice CN-033, Nov 25, 2026) come from the one shared
helper `/assets/back.js` (owned by Forms and shared pages), loaded in `index.html`'s `<head>` right
after `/assets/session.js`. **Never copy it here, and never add a `history.pushState` or change the
address for this.** The small script after it tells the helper two things:

- **Pages, by name.** The left menu buttons carry `data-hq="<section id>"`, but the ids are numbered
  afresh every time a view redraws, so the script uses `MismoBack.pages()` with the page's
  `data-name` (as `showPage()` remembers it) and shows a page by pressing its own menu button.
  The page showing is the menu button with `aria-current` (set by `showPage()`).
- **Layers, bottom first**: the right-hand panel (`#panel.on`, closed by pressing `#panel-x`, so
  unsaved hours still ask first) and the expense policy card (`#xp-policy`). A new pop-up or
  drawer that Back should close is added there, in the order it stacks.

`review.html` and the Expenses phone app have no left menu, so they have no Back steps of their
own. The checks serve `/assets/back.js` from the live copy (`MISMO_BACK=<file>` tries a local one)
and test it (Back button check).

## The Page Safety List

Each page has a `Content-Security-Policy` naming the only places it may load code from or send data
to. `index.html`: the save relay, Google Fonts, and the receipt reader's files (`cdn.jsdelivr.net`
and `tessdata.projectnaptha.com`, with `'wasm-unsafe-eval'` for its WebAssembly). `review.html`: the
relay and Google Fonts. A new outside service must be added to the page's list **and** to
`SAFETY_LIST` in `tests/run.js`, or the checks fail; a blocked request shows in the browser console
as "Blocked by the page safety list".

## Connections

Every connection is in the **MISMO Connections Map** (Claude Doc `UcBYh3aakukXcjYvjnWBY7`). Read
it before changing one and update your rows in the same session. Service Orders' rows:

**Email (out).** The portal cannot send email. It queues a notice in `notify/<slug>.json`, and the
Power Automate flow **MISMO Service Orders - Send Notifications** (Jonna's account, hourly) sends
each one from Jonna's mailbox as the branded email (`/assets/email-shell.html`) with a button, then
marks it sent. A notice's fields: `kind`, `company`, `orderId`/`orderIds`, `title`, `said`, `to`,
`cc`, `forAttentionOf`, `cta {text, url}`, `file` (a PDF to attach), `sent` (`false`, or
`"scheduled"` with `notBefore` for reminders), `sentOn`. **Add fields; never rename or remove one**:
the flow reads them. The flow reads and writes the notify files and fetches invoice PDFs with the
GitHub key "MISMO Service Orders - notify" (code read and write on the so-*-data repos only). The key
is **not in the flow and never in this repo**: it lives in Jonna's OneDrive (My files › MISMO Flow
Keys › service-orders-notify-key.txt), the flow's first step (Get GitHub key, outputs hidden) reads
it each run, and the five GitHub steps have their inputs hidden so it never shows in run history.
To replace it, regenerate the key on GitHub and paste the new value into that file; the flow needs no
change. (Moved out of the flow on Nov 10, 2026.)

| Email | To | Copied |
| --- | --- | --- |
| Review request (one email for several orders) | The staff member who asked | |
| Requester approved / sent changes | Jonna | |
| Orders for a decision | The VP | |
| Held, question raised, revised | Jonna / the VP | |
| Order sent to the company (on the VP's approval) | The company's signer | Jonna |
| Reminders 1, 2 and 3 weeks later; "still not accepted" at 4 weeks | The signer; then Jonna | |
| Accepted, ready for approval | The President | Jonna |
| Invoice and expense steps (received, approved, sent back, paid; hours sent back) | The company / contractor | The company's **Who Is Copied on the Invoice Emails** list, on the invoice ones |
| **Invoice to Process**, with the invoice PDF attached | MBA Accounts Payable (Accounts.Payable@mortgagebankers.org) | Jonna |

When a company accepts or asks a question, the portal strikes that order off its waiting reminders.

**People copied on a company's invoice emails (CN-367, Dec 7, 2026, version 20261207c).** Each company
can have a list of addresses, kept with its details (`revisions/<slug>.json` › `details.copyTo`) and edited
by MISMO in **Company Details › Who Is Copied on the Invoice Emails** (commas between addresses; a bad
address is refused; it is carried forward on every later details save and never goes into the hours-only
copy). `withCompanyCopies(C, notice)` adds them to the notice's existing `cc` (several addresses joined
with `;`, as `to` already is; nobody twice, nobody already in `to`) on the company's own invoice notices
only: `invoice-received`, `invoice-approved` (hours and expense), `expense-invoice-returned`,
`invoice-question` and `invoice-paid`. Never on `invoice-submitted`/`claim-submitted` (to Jonna) or
`invoice-to-payable` (to AP, Jonna copied), and never on another company's notice: the list lives in the
one company's file and is read from the same company the notice is about. The Send Notifications flow
needs no change, since it already sends `cc`.
The lists themselves are data and live only in each company's data repository, never here.

The flow sends exactly one AP email per invoice-to-payable notice (Invoice to Process, Jonna cc'd); it has no second send step of its own wording ("MISMO vendor bill - ..." / "Invoice for Payment" was removed under CN-131, Dec 1, 2026).

**Other connections.**

| From | To | What | Where |
| --- | --- | --- | --- |
| Service Orders | MMS Daily Digest (GitHub) | Facilitators' hours by week | `so-<company>-data` `hours/` (read by the digest with `MMS_DATA_TOKEN`) |
| Service Orders | MISMO Money | Approved invoices with PDFs and paid dates; approved hours on the eEligibility orders for the Snapdocs invoice; each new order's Statement of Activities line (`soaLine`) | MISMO Money reads `invoices/<slug>.json` and `hours/` with the person's own sign-in when someone with Edit opens it; it never writes here. Its company list is `PORTAL_COMPANIES` in MISMO Money's engine |
| Service Orders | Service Order Review page | New orders for their requester | `team-hq/data/soreviews` |
| expense@mismo.org (through Team HQ Expenses) | Service Orders | Contractors' emailed receipts, matched by email, mismo.org first-initial-and-surname address, or name | Team HQ's router writes the receipt and the contractor's hours file into `so-<company>-data`, while Jonna's or Vanessa's Team HQ is open |
| Certification Management System | Service Orders | Finished certification reviews and the fee for each, for per-review invoices (the firms paid per review, and the mixed hours-and-reviews invoices) | `engagements/<slug>.json` in the firm's assessor repository (built by cms-data's `build-engagements.js`), read with the `as-<slug>` key. A review is billed once; reviews invoiced before the portal (in MACTS) are listed in `REVIEWS_BILLED_BEFORE` by CMS row, never by company name |
| DocuSign | Service Orders (by hand) | Executed MSA extensions | Jonna downloads the blank letter (Executed Documents), sends it through DocuSign herself, and uploads the whole signed output (with the Certificate of Completion) and the envelope ID; it lands in the company's My Agreements |
| Service Orders | Certification Management System | Each assessor invoice and the certifications it bills, for the Assessor Invoice column on Certification Completions (Accounting's report) | The CMS reads `invoices/<slug>.json` read only (so-falcon, so-actualize, so-vianteye) and matches by `reviews[].row/kind/renewalNumber`; it also reads number, date, period, state and total, and ignores taken-back invoices. **Never rename or remove those fields.** The firm's screen records `reviews` when it can read its engagements; otherwise MISMO ticks them on the invoice (Record the Certifications This Invoice Bills), and approval waits for them. The CMS never writes here |
| Aptify | none | Service Orders has no Aptify connection; certification fees are invoiced in Aptify by the Certification Management System, and MISMO Money reconciles Aptify | |

## Rules and Decisions Jonna Has Made

**The order's path** (Nov 6, 2026):

1. A new order goes first to the staff member who asked for it.
2. Anything in [brackets] must be filled in by them; it cannot be approved as it is.
3. Approved or changed, it comes back to Jonna in Needs You.
4. Jonna sends it (one or all) to the VP.
5. The VP's approval sends it to the company, with Jonna copied, and three weekly reminders follow, then a "still not accepted" email to Jonna.
6. Once the company accepts, it goes to the President with Jonna copied.

Every email is the branded email with a button. The button is **Send for Review**, never "Raise".

**Orders.**
- **Decision 33**: only the binding terms bring an order back for signing again (rate, hours, maximum fee, fee type, dates, Services, Deliverables, the MSA, the parties, what MISMO provides, agreed modifications, the standing text). A binding revision un-sends a sent order.
- **Decision 36**: Section V says "MISMO Tools and Resources"; invoices are priced per service order, never per person.
- **Decision 31**: the fiscal-year picker appears once a second year exists.
- New orders name the Statement of Activities line they are paid from.

**Templates and drafts.**
- New Service Order starts from a template: every kind of order on file, worked out from the orders when the page opens (never typed into this public page), plus templates Jonna saves.
- The Summit Workshop Facilitation template is for orders that come up at about every summit.
- Drafts stay until sent or deleted.

**Money.**
- **Decision 26**: a contractor sees hours, never money.
- **Decision 40**: a missed week can be filled in until its month is invoiced.
- Falcon invoices per review, not hours, and MISMO pays those monthly.
- Actualize invoices hours plus any certification assessments on the same invoice.
- A review is billed once.
- Approving an invoice emails accounts payable with the PDF, Jonna copied. Jonna is not copied on the approval emails to the companies.
- Submitters get "received" and "sent to accounts payable" emails.

**Expenses.**
- Contractors' expenses work like Team HQ Expenses: they email receipts to expense@mismo.org, and the receipts land in that contractor's own My Expenses.
- They submit all their expenses at once as an expense report, and print it for their company.
- The company sends a separate expense invoice that matches the report.
- Meghan Tidgewell manages her company's people's time (time manager, full access).

**Weeks and months** (Nov 9, 2026: "10/31 belongs to October, no matter when the week ends"):
- Weeks end on a Friday. From November 2026, **no week crosses a month end** (the split-month lines from Smartsheet): a month ending Monday to Thursday gets its own week ending on its last day (w/e 11/30/26, 12/31/26), and the next week starts on the 1st. A month ending on a weekend keeps that weekend in its last Friday week (w/e 10/30/26 runs to Saturday 10/31). `SPLIT_FROM`, `weekEndings()`, `weekStart()` and `weekLast()` in `index.html`.
- So every week goes on one month's invoice whole (invoices group weeks by the month of their week ending). The old "Of Those, in October" question only applies to weeks before November 2026; October 2026 got no extra line.
- Month-end lines are owed like any week. The MMS Daily Digest's hours reminder counts Fridays only, so it does not chase them; the portal does.

**Hours.** Hours Remaining shows allotted, used and remaining hours per order, filterable by company, facilitator and date range, so Jonna can say how many hours an order has left.

**Page style.**
- MISMO navy and sky, IBM Plex Sans throughout.
- Three brand colours are a shade darker here for small text to pass the accessibility scan (CN-226,
  20261206a): `--ink-3` `#56708a` (brand `#7794aa`; dark mode `#88aac0`, brand `#7a9db4`), `--good`
  `#0e7356` (`#0f7b5c`), `--warn` `#875c14` (`#a2701a`); the left menu's group names are white at 55%.
- Title Case headings and buttons, in plain words.
- Squared-off buttons and tags, never pill shapes (circles are fine). Buttons never wrap (`white-space:nowrap; min-width:max-content`).
- No big empty spaces.
- A record opens in the right-hand panel.

**Never email anyone, or change a Power Automate flow, without Jonna's OK.** Test emails go to Jonna only.

**Stay in your lane.**
- Edit only Service Orders. If another system needs something, put it where that system already reads, or tell Jonna which system's Claude must change.
- Never put a token, key or password in the page, the repo or a doc. Jonna signs in herself.
