# Contractor HQ: Personal Data Inventory

Written Dec 6, 2026 for To Rock Solid item **orders-inventory** (Change Notice CN-226), following
GitMISMO/mismo-connections `DATA-RETENTION.md` (Jonna, Dec 5, 2026: 5 years without activity; 2 years
for email-only contacts). Writing this changed no data and cleared nothing. Counts only, no names.

## What Personal Data It Holds, and Where

This repository (`contractor-hq`) is public and holds **no** personal data: only the page and made-up
test data. The data is in each company's private repository `GitMISMO/so-<company>-data` (phoenix,
actualize, trex, falcon, trudigital, vianteye) and in four Team HQ records.

| Where | Whose details | What |
| --- | --- | --- |
| `orders/<slug>.json` | Company signers, contractors, MISMO's VP and President | Name, work email, job title; for contractors their rate type, active dates and time-manager flag. Letters carry the company's business mailing address |
| `orders-public/<slug>.json` | Contractors | Name, work email, active dates (the rate-free copy) |
| `revisions/<slug>.json` | Contractors added in the portal; staff who changed things; people the company asked to have copied on its invoice emails (`details.copyTo`, CN-367) | Name, work email, who added or changed what and when |
| `signatures/<slug>.json` | Company signers, the VP, the President, staff reviewers | Name, title, work email and the time of each acceptance, question, decision and approval |
| `hours/<person>-fy<year>.json`, `hours/receipts/` | Contractors | Name, work email, weekly hours, time away, expenses and receipt files; who entered each change |
| `invoices/<slug>.json`, `invoices/files/` | Company signers, staff | Who submitted, approved or sent back each invoice; the invoice PDFs |
| `notify/<slug>.json` | Everyone emailed | The email queue: recipient and copied work emails, names, what was sent and when |
| `agreements/<slug>.json`, `agreements/<slug>/*.pdf` | Company signers, staff | Executed MSA extension letters (DocuSign output) and who filed them |
| `agreements/past/<slug>.json`, `agreements/past/files/FY<year>/` | Company signers, facilitators, MISMO signers | Smartsheet service orders FY 2020 to FY 2026: signer, facilitator, who signed for each side and their titles; the signed PDFs |
| Team HQ data `sopast` | Signers at the 13 former companies | Smartsheet index of past orders (FY 2021 to FY 2026) and where each file is on the Q Drive |
| Team HQ data `soreviews`, `sotemplates`, `sodrafts` | MISMO staff | Who asked for, reviewed or saved a new order |
| The browser | The person signed in | `sessionStorage` (8 hours, ends with the tab) and, in the phone Expenses app, `localStorage` (8 hours): the sign-in, their name and email |

No home addresses, phone numbers, dates of birth, tax or bank details are held. Everyone here is known
through work: nobody is an email-only contact.

## What Counts as Activity Here

Any of these by or about the person: signing, accepting or questioning a service order; a VP decision
or President approval; logging or changing hours, time away or an expense; submitting or approving an
invoice; filing an agreement; being added to an order, or added or updated by staff (Company Details,
New Service Order, a review); and the start, end or effective date of an order they are on. The newest
date in any of their records is their last activity.

## How Long It Keeps It Today

**For good.** Nothing is deleted (DEVELOPING.md, "Nothing is deleted": ended orders, taken-back invoices
and withdrawn reviews are kept with a state). The email queue keeps every sent notice. GitHub keeps
every earlier version of every file. Only the browser copies expire (8 hours).

## How Many People the Rule Would Clear Now

Counted Dec 6, 2026, reading the files only (cut-off: no activity since Dec 6, 2021):

| | People |
| --- | --- |
| Distinct people in the company repositories | 59 (12 of them MISMO staff) |
| Distinct signers in Team HQ's `sopast` | 12 |
| Last activity more than 5 years ago | **1** (a former company's signer, last order ended in 2021) |
| Email-only contacts (2-year rule) | 0 |
| **Would be cleared now** | **0** |

The one person past 5 years appears only on a signed service order, and signed agreements and service
orders are outside the rule (DATA-RETENTION.md, What the Rule Doesn't Cover), as are the invoices
(money records). Everyone in the company repositories has activity in 2024 or later (the oldest
Smartsheet orders there, FY 2020 and FY 2021, belong to people who signed again later); the other
former-company signers in `sopast` last signed in 2022 or later.

## Before Any Clean-Up Job

When Jonna has seen the list and says go, a clean-up job would clear names and emails from
`orders-public/` people, `revisions/` details, `hours/` files and the `notify/` queue for people past
the rule, keeping counts, and leave signed orders, agreements and invoices as they are. None is built.
