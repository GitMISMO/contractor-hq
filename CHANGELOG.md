# Service Orders Change Log

One line per change people would notice, newest first. Add a line with every new version (the
version name in brackets once versions began). Before October 2026 many changes were uploaded
without descriptions; the portal has been in use since early October 2026.

## 2026-12-17

- Errors on people's screens are now also sent to the system's health report (the save relay's page-error route), so the Failure Watcher sees them; nothing is shown to the person and no name or address is sent. [20261217a]

## 2026-12-14

- Contractor HQ never stops an invoice (Jonna: "I AM THE ONE THAT DECIDES if an invoice moves forward"). Only the PDF itself is needed. No hours on record, no total, no number (the file name stands in), a total that differs with no note, an expense invoice that differs, and a number used before all go through; MISMO sees them flagged (Number Used Before, No Total Given, Over Maximum Fee, Does Not Match). With every month invoiced, Send Another Invoice opens the form for the latest month, flagged Additional Invoice [20261214a]
- Invoices (MISMO): who has not sent yet comes first as Outstanding, then Waiting for You; invoices already with accounts payable are folded away under one line. An invoice a company emails instead can be recorded under its Outstanding row (Record Their Invoice) and then approved like any other; recording it emails nobody [20261214a]

## 2026-12-12

- Errors on a screen here now go on System Health (Jonna's line in Setup) as a Problem, with the error's words, and never pop up for the person working (CN-473). [20261212a]

## 2026-12-11

- Orders ticked for somebody added in Contractor HQ now reach them, and a save of the company's details keeps them (TREX: Tessa was added in the portal and her orders ticked later; the ticks were applied before she was in the list, so they never reached her, and saving TREX's details on Dec 7 rebuilt her hours-only copy without them — her My Hours said no service order was set up). Her hours copy was restored by hand the same day [20261211a]

## 2026-12-07

- A company can have people copied on its invoice emails (CN-367: a company asked that a colleague be copied on the Invoice Approved email). Company Details has a new Who Is Copied on the Invoice Emails box for each company; everyone in it is copied on that company's invoice emails (received, approved, expense invoice approved or sent back, question, paid), and never on another company's. Accounts payable's Invoice to Process email and MISMO's own emails are unchanged [20261207c]
- A colleague's hours now ADD to your own (Jonna: it should work the way TREX expected). On an order, the box is Your Hours This Week; each colleague line is the hours they did, added on top, and the order counts the total. Logging none of your own and 2 for a colleague puts 2 on the order. A week saved the old way, where a colleague's hours counted nowhere (Tessa's 0.00 with 1.50 for Meghan), is caught before it is sent; opening that order and pressing Keep This Time repairs it [20261207b]
- A colleague logging some of your hours no longer takes your week away (TREX: Tessa logged API COP hours for Meghan and Meghan's whole week ending 12/04 disappeared from My Hours, so she could not log her own orders). The week stays open, marked Some Logged by (colleague), with Add Your Hours; it is still never chased as missing. Giving a colleague more hours than were logged on an order (0.00 logged, 1.50 given) is now caught before the week is sent and cannot be sent anyway: before, a row with no hours was never checked and the hours counted nowhere. The split now explains that Hours This Week is everyone's hours on the order, yours and theirs together [20261207a]

## 2026-12-06

- Jonna's System Health line now names any data file over 700 KB (70% of the relay's 1 MB limit for one file) with its size, and a weekly Storage Watch in each company's data repository fails on the same files so the Failure Watcher hears of it. Two lines that said Perry runs the relay now say Jonna (CN-291, CN-262) [20261206b]
- The checks never use the real date: the page starts on a set day in the made-up year, proved with the clock at a month end and on Dec 31 (CN-291) [20261206b]
- Easier to read and to use without a mouse (CN-226, the accessibility scan): small grey, amber and green text and the left menu's group names are a shade darker (lighter in dark mode) so they meet the contrast standard; every menu and box on Hours Remaining and New Service Order now says what it is to a screen reader; the Snap a Receipt and invoice drop zones no longer hold a button inside a button. The checks now scan every page for accessibility problems and fail on any [20261206a]
- DATA-INVENTORY.md lists the personal data Contractor HQ holds, where, what counts as activity, how long it is kept, and how many people the 5-year rule would clear now (none). No data changed (CN-226)

## 2026-12-03

- Nothing stops an hourly firm sending its invoice (Jonna: "NO issues"). The note box is always on the screen: typing a total that differed from the hours turned the answer to Needs a Note with no box to write it in, so Submit could never come on (the expense invoice had the same fault, also fixed). Going over a service order's maximum fee no longer stops the invoice (Phoenix could not send November: FY 2027 AI Governance Support at $16,087.50 of $15,000.00); the firm is told it can still send, and MISMO's Invoices screen flags the invoice Over Maximum Fee with the order and amounts. View As no longer carries one company's PDF, number and total onto the next company's screen [20261203b]
- A certification review already invoiced is never offered again on a firm's invoice list (Actualize saw FundingShield, invoiced in June, come back after 20261202c). Only reviews not yet invoiced are listed; MISMO still gets the Invoiced Before flag if one is billed twice [20261203a]

## 2026-12-02

- Invoicing reviews made simple (Jonna): a review not yet invoiced can be invoiced, finished or not; one already invoiced can still go on an invoice, and MISMO sees an Invoiced Before flag (it never stops the send or the approval). On MISMO's side, an invoice from a firm paid per review with no certifications recorded shows one thing, Certifications to Record, instead of Does Not Match and They Gave No Reason as well [20261202c]
- A firm paid per review can always send its invoice as soon as its PDF is attached, ticked reviews, total or note or not; with no number typed, the file name stands in (Jonna: "just let her submit"). Fixes 20261202a, where the screen said Falcon could send but the live answer and the Submit button still said nothing to invoice. A note box for MISMO is there for naming the reviews [20261202b]
- Invoicing reviews: a sign-in that cannot read the firm's reviews (no Assessor Portal key) can now send its invoice. The reviews go on the PDF and are named in the note, and MISMO records them when it approves. Before, the empty list meant nothing could be ticked and the invoice was stopped (Falcon) [20261202a]

## 2026-12-01

- Invoicing reviews: a tick now keeps your place on the page instead of jumping to the top, the ticks are kept if the page reloads (until the invoice goes), a tap anywhere on a review's row ticks it, and Nothing to Invoice Yet points at the Bill column [20261201b]
- Assessors can invoice a certification review before it is finished, once (Jonna, for Falcon and every assessor firm). My Invoices lists every review not yet invoiced, finished or still in progress, with where it is in the CMS: finished ones are ticked, and the firm ticks any in-progress review it is billing now. A review on an invoice leaves the list for good unless that invoice is taken back. Nothing ticked now reads Nothing to Invoice Yet instead of Cannot Be Submitted, and Help has an Invoicing Certification Reviews section [20261201a]

## 2026-11-30

- Background problems now show on System Health instead of pop-ups. Nobody's screen names GitHub's hourly limit or the relay's settings any more: a save that has to wait says calmly it will save shortly, a page that could not load says to try again in a few minutes, and a refused folder says nothing was lost. The cause, and anything only Contractor HQ can see (the email flow not sending emails due for over three hours, the Certification Management System's reviews file not reading), goes on a quiet System Health line in Setup that only Jonna sees, with what is wrong, since when and what fixes it. Same calm wording on the staff review page (CN-120) [20261130a]

## 2026-11-29

- The "will save shortly" line now stays (saying "Saving your change now") until a held save has really gone through, instead of going a moment before it is sent; the page still asks before closing until then. Same on the staff review page (CN-117) [20261129b]
- Saves wait out GitHub's hourly limit instead of failing: if every MISMO tool together uses up GitHub's calls for the hour, a change you save is kept on the page with a quiet line saying it will save shortly, and saves on its own once GitHub allows it (usually within five minutes); reads pause for that time instead of adding to it. The staff review page does the same. Contractor HQ re-reads nothing on a timer. Help has a new When It Says It Will Save Shortly section (CN-117) [20261129a]

## 2026-11-28

- View As is read-only at the source: while you preview someone's screen (Setup › View As), Contractor HQ sends nothing to be saved at all, not just refuses it on the page. A save refused because the sign-in is read-only (the View As from your initials) is said plainly and keeps you signed in, instead of showing You Do Not Have Access. Help has a new Seeing Someone Else's Screen section (CN-102) [20261128b]
- Full audit fixes. On a phone, nothing is cut off the right-hand edge of a table any more: a contractor's hours left (Allotted, Used, Remaining) stack under each order with their names, a signer's signed orders show the fee under the title so Download is whole, and any other wide table scrolls inside its box [20261128a]
- Phone: Back from the Expenses app returns to the page you were on (it used to leave Contractor HQ) [20261128a]
- Expenses app: someone without expenses switched on no longer sees Snap a Receipt, Add by Hand or the policy i, which had nothing to open [20261128a]
- Help: Signing In describes the shared MISMO sign-in (the emailed code, up to eight hours on that browser, Forgot your password?, signing out from your initials), plus a short On a Phone, and Bookmarks section. Needs You no longer points at a build file when no reminders are waiting [20261128a]
- New Service Order and the invoice total have names for screen readers [20261128a]

## 2026-11-27

- Contractor HQ on a phone: the strip of icons down the left is gone, so pages use the whole width; a tab bar at the foot has Hours, Expenses, Service Orders and Menu, which slides in the full menu (every page, the other MISMO tools, Help, Sign Out). Computers are unchanged [20261127b]
- Pages can be bookmarked: the address follows the page (contractor-hq/#hours, #expenses) and the tab is named after it, and the sign-in chip's #open=hours works too. #expenses on a phone opens the Expenses app [20261127b]
- Expenses app on a phone: the top bar is MyMISMO's size (58px bar, the same logo box, 40px buttons) [20261127b]
- My Hours on a phone, for logging time at a summit: the earlier weeks fold to two lines (Show All for the rest) so the week you are in is near the top; the hours box brings up the number pad and is full width; boxes use 16px type so the phone does not zoom in; health, editor and close buttons are thumb-sized with their words showing; Keep This Time stays at the foot of the screen however long the notes; Save and Submit are full-width [20261127a]

## 2026-11-26

- Masthead matches the other MISMO tools: the bar, the logo box, the divider and the name are Certification Management's to the pixel (68px bar; 62px on a phone), with the left menu and View As bar lined up under it, on Contractor HQ and the Service Order Review page. The old December hat is gone; the shared one replaces it (CN-053) [20261126d]
- Expenses app on a phone: the top bar has room again, matched to Team HQ's: a smaller logo and tighter spacing, so Expenses, the policy i, Contractor HQ and your initials don't touch [20261126c]
- Expenses app on a phone: laid out like Team HQ's. Snap a Receipt first, plain white figures two to a row, Expenses with the round i in the header, a Contractor HQ button there instead of the sentence at the foot, the name chip for signing out, and none of the explaining paragraphs [20261126b]
- Expenses: a receipt is needed for anything $15 or more (was over $15), worded as Team HQ's expense app has it, on the policy card, the checks, the Missing a Receipt tile, the printed report and Help. Mileage still needs none [20261126a]
- My Expenses: the policy statement at the foot of the page is gone; the round i beside the heading shows the policy (computer and phone app) [20261126a]

## 2026-11-25

- The browser's Back button now works: it goes to the last page you were on in the left menu and closes an open panel or the expense policy first. It never undoes a change, and the address bar doesn't change (CN-033) [20261125d]
- Expense policy: airfare over $800 needs approval from the Director of Programs & Operations (the i card, the fine print and Help) [20261125c]
- My Expenses: a small round i beside the heading (computer and phone app) opens the expense policy: meal caps, the $140 daily total, the $15 no-receipt limit, and airfare over $800 needing approval. The fine print and Help carry the airfare line too [20261125b]
- Browser tab icon now matches mismo.org: Contractor HQ and the Service Order Review page show the MISMO S mark on a navy square, from the one shared copy. The Expenses app's home-screen icon is unchanged [20261125a]

## 2026-11-23

- Opening: a read GitHub turns away (502 GITHUB from the relay) is asked again twice, a moment apart, instead of showing Something Went Wrong until a refresh. Saves are never repeated [20261123b]
- Agreements: filing an executed MSA letter asks for the date it was executed (the last signature in DocuSign), today until changed and never in the future, instead of recording the day it was filed. Replace the Filed Copy shows and can correct it [20261123a]

## 2026-11-22

- Sign-in: Contractor HQ now uses the shared MISMO sign-in, like every other MISMO tool. One sign-in covers them all (no second sign-in from the Other MISMO Tools links or from another tool), the name chip is at the top right with its menu, and the sign-in screen, Forgot your password? and the emailed sign-in code are the shared ones. The sign-in stays in the browser for up to eight hours or until they sign out, instead of ending when the tab closes. A reset started here still comes back here [20261122j]
- Left nav: the Status Board is at the top, above every group, instead of at the bottom under Everything Else [20261122i]
- Sign-in: Change Password taken out of the left nav; Forgot your password? on the sign-in card is how anyone sets a new one. The sign-in code and remembered browsers stay [20261122h]
- Sign-in: two-step sign-in and Change Password, as the other MISMO tools have them. When the sign-in service emails a six-digit code, Contractor HQ asks for it (Send a New Code, Back to Sign In), and the browser is then remembered for 30 days, shared with the other MISMO tools. Change Password is in the left nav above Help, with the same live checks (13 characters, not your name, email or MISMO, both match) [20261122g]
- Sign-in: Forgot your password? emails a link to set a new one (one use, one hour), the same reset the other MISMO tools use. A locked account and a wrong password both offer it, and after setting the new password the person comes straight back to Contractor HQ, signed in [20261122f]
- Health colours: a true yellow, clearly apart from the red, in the Health buttons and every health dot, and at full strength on a submitted week [20261122e]
- My Hours: This Week and Upcoming are word-processor boxes with bold, italic, underline, bullet points, numbering and links (toolbar, or Ctrl+B / I / U / K). They are kept as plain text with light marks, so earlier notes read exactly as before, and they show formatted wherever MISMO reads them. The order's figures sit in one strip with the bar under them [20261122d]
- More room between Take It Back to Correct and the Normally Mine buttons; Help sits at the foot of the left nav, just above Sign Out [20261122d]
- Other MISMO Tools in the left nav also takes people who log time to Huddle, MISMO's meeting polls [20261122d]
- People who log time (facilitators and architects) have Other MISMO Tools in the left nav: Initiative Hub, MMS and Meeting Trackers, each opening in a new tab. A company's signer and MISMO staff who log no time do not see them [20261122c]
- Contractor HQ moves to **resources.mismo.org/contractor-hq/** (the repository is renamed contractor-hq). Every email button, the review link, the Expenses phone app and Help use the new address; the old one forwards to the same page at the new one, so links already sent keep working. Sign-ins, keys and data are unchanged [20261122b]
- The portal is now called **Contractor HQ** (it was Service Orders and Agreements): the page title, the header, the sign-in card, the emails' buttons (Open Contractor HQ) and the printed expense report. Its address, sign-ins and everything in it are unchanged; Service Orders stays the name of the orders page inside it [20261122a]
- Recording the certifications on an invoice now also corrects its stored figures (What MISMO Had Approved and the Difference), so the firm's screen no longer says it does not match. Falcon's MISMO1026 was corrected to $4,000.00 approved, no difference [20261122a]

## 2026-11-18

- Assessor invoices record every certification they bill, for the Certification Management System's Assessor Invoice column on Certification Completions: MISMO can tick the certifications on any invoice from a firm paid per review (from the PDF, any state, with the fee), and an invoice that charges more than its hours with none recorded cannot be approved until they are. Falcon's MISMO1026 was back-filled: NotaryHub RON Renewal 3 and Rocket Close RON Renewal 6 [20261118a]

## 2026-11-17

- Expenses follow MBA's updated meal guidance: $25 breakfast, $40 lunch, $60 dinner, $15 snacks, no more than $140 of meals per person per day; anything over $15 now needs a receipt (meals and everything else, mileage aside), and without one no more than $15 can be claimed [20261117b]
- MISMO Only notes and Help give the full Q Drive location of the Service Orders Archive: MISMO › Active Documents › Contracts › Consulting Agreements › Service Orders Archive [20261117a]

## 2026-11-16

- Service Orders is one page: Revise an Order, End a Service Order and the order half of Executed Documents are gone. Every order, this year and past years, with search (title, company, facilitator, kind), filters (company, fiscal year opening on this year, status), grouped by company with a count and the total; open an order to revise it (not executed), end it (executed) or read it (past). Executed Documents is now Agreements, with earlier agreements underneath [20261116c]
- Past years from Smartsheet (everything before FY 2027): each company's own records and signed copies, read only, under My Service Orders › Past Years and My Agreements; email approvals and the former companies are MISMO only, with their place on the Q Drive [20261116c]
- New Service Order: no doubled words where a title's pieces meet ("Architecture Workgroup" + "Workgroup Facilitation" no longer gives "Workgroup Workgroup") [20261116c]
- New Service Order: Delivery and Payment Schedules can be marked Not applicable to this order; neither prints on the order or shows on the review page, and the order shows its rate, hours and maximum fee instead [20261116b]
- My Hours: an order's "Discard" button is now "Close Without Saving" (it only ever closed the row), and a new Clear This Row button empties a row logged by mistake; Help says how to clear a row logged in the wrong week [20261116a]

## 2026-11-09

- Split months the Smartsheet way: from November 2026 no week crosses a month end. A month ending Monday to Thursday gets its own short week ending on its last day (first one: w/e 11/30/26), and a month-end weekend stays with its Friday week (w/e 10/30/26 runs to Saturday 10/31). The week ending 11/6/26 starts November 1 and no longer asks how many hours were in October [20261109a]

## 2026-11-08

- Help for staff, the VP and the President now matches how orders move: review first, back to Jonna, the VP's release sends it to the company, reminders, Brian, and the automatic Accounts Payable email; it covers templates, drafts, Add Another and the Statement of Activities line [20261108a]
- Publishing: a change is saved as a version in `releases/<version>/`, tried first as the Test Copy (resources.mismo.org/service-orders/releases/&lt;version&gt;/), and made live by Jonna with Actions › Publish a Version, which runs every check first; running it with an earlier version rolls back. No more uploading index.html by hand [20261108a]
- Automatic checks on every upload: scripts parse, no keys or tokens, saving is set right, every page has its safety list, the version is stamped, and browser checks of the whole order, review, drafts, sign-in, invoice and phone-app paths on made-up companies [20261108a]
- Each page has a safety list (Content-Security-Policy) naming the only places it may load code from or send data to: the save relay, Google Fonts, and the receipt reader's files [20261108a]
- Help ends with the version you are on; the Test Copy shows a tag in the header saying it is the Test Copy and that its saves are real [20261108a]
- How-it-works guide for whoever works on Service Orders next (DEVELOPING.md), and this change log

## 2026-11-07

- Approving an invoice or expense invoice emails MBA Accounts Payable "Invoice to Process" with the invoice PDF attached and Jonna copied, in the same words as MISMO Money's Email to Accounting
- New service orders name the Statement of Activities line they are paid from (required), so MISMO Money can put their invoices on that line

## 2026-11-06

- New Service Order drafts: Save as Draft, Your Drafts, open one again, delete, and send the chosen drafts together
- A requester's review comes back to Jonna in Needs You before anything goes to the VP; she sends one or all approved orders on; Raise This Order is now Send for Review; several new orders can be sent together, with one email per reviewer
- The VP's approval sends the order to the contracting company with Jonna copied; three weekly reminders follow, then a "still not accepted" email to Jonna; acceptance tells the President with Jonna copied and stops the reminders
- Anything left in [brackets] must be filled in by the requester; such an order cannot be approved as it is or sent straight to the VP
- Saved templates: save any order as a template; a Summit Workshop Facilitation template
- New Service Order starts from a template (DWG, CoP and every other kind of order on file), filling in the services, deliverables, rate and usual hours; the requester can change the details on the review page and send them back
- The Expenses phone app stays signed in for eight hours after it is closed, like Team HQ; Sign Out works in the app
- Sign-in: one wrong password counts once, not once per company key (people were being locked out after one or two tries); a locked account is told how to unlock it

## 2026-11-05

- Opening My Expenses on a phone opens the Expenses app (the iPhone fix Team HQ has)
- Review picker: staff with no email saved in Team HQ get their first initial and surname @mismo.org
- Contractor expenses the Team HQ way: receipts emailed to expense@mismo.org land in the contractor's own My Expenses, they submit all at once as an expense report, print it for their company, and the company sends a matching expense invoice
- Staff review for new service orders: the person who asked for an order reviews it on its own page before it goes on
- Saves merge into the newest copy instead of overwriting a teammate's changes

## 2026-11-04

- A review Actualize had already invoiced (June 2026) stays off its invoices

## 2026-11-02

- Hours Remaining: allotted, used and remaining hours for every service order, by company, facilitator and month

## 2026-11-01

- The Expenses phone app (install to the home screen) and the receipt reader that fills in the date, amount and place

## 2026-10-28

- Certification reviews on invoices: per-review billing for the firms that are paid per review, read from the Certification Management System; reviews already invoiced in MACTS stay off
- The hours table total shows hours only; reviews have their own total
- Reviews-only companies: an old period is not shown as overdue

## 2026-10-24 to 2026-10-25

- A sixth company was added to the portal's sign-in settings; it was taken out again in the October 28 upload, and the portal has five companies

## 2026-10-08

- The MISMO logo leads home and grows on hover, as on every other tool

## Early October 2026

- The portal moves to resources.mismo.org/service-orders/ on the save relay: service orders, e-signing by the company and the President, the VP's decisions, hours, invoices, MSA extension letters and executed documents
