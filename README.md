# OKB Portal

One app for every Oplan Kontra Baha report. Regional Offices and District Engineering Offices sign in with **their office and its password** (version 1.4; the e-mailed code is switched off for now) and can:

- **Output & Sketch**: report the volume dredged and paint the cleaned stretches on the map.
- **Photo Desk**: upload field photos. The date and location come from the camera, or the office enters the date and pins the spot. **Let the System Identify** finds the waterway from the location inside the photos.
- **Register Waterway**: trace a new waterway or an extension, in one line or in several separate segments (click the last point again to end a segment, then click where the next one starts). It goes to an administrator for approval.
- **OKB Fund**: see what was released to the office and update how it is used: the stage of what is left, the amounts obligated and paid.
- Open the **24/7 Flood Report**, which is linked for now and not yet merged into the app.

**Administrators** (the OKB Secretariat, the **OKB Task Force** and the **Bureau of Equipment**) see every region and can enter targets, correct or delete entries, see the photos uploaded each day, and approve registrations. They also see, and can decide on, the requests that still wait in the **Registration Portal**. Those requests have their own tab, **Registration**, which opens first after an administrator signs in while requests are waiting. Every waterway's page says when it was registered, who applied and who approved.

The app uses **the same data** as your current tools: the OKB SSOT, the OKB Photo Uploading List and the Philippine Geographic Database.

---

## What is new on 31 December 2026 (5 PM): Registration on one screen, files from the right

Only `index.html` changed. The server stays at 1.10.0.

**Registration, laid out like the approvals page.** Asked for on 31 Dec, 4:37 PM, with a picture of both pages: "i prefer the view in https://oplankontrabaha.online/registrationapprovals/ in the unified app, adjust settings. the one in [...] is more fit and clean".

- On a computer the page is exactly as high as the screen. The list, the decision with its details, and the map each scroll by themselves (`.wr-fit.fit`, from 1001 px wide and 600 px high; smaller windows and phones scroll as before).
- One row holds the title, the tabs, "As of", Download PDF, Full screen and Refresh; one row holds the filters, Select all / Clear all and Approve selected.
- The bar between the list and the panels can be dragged (double-click: back). So can the right edge of a column heading. Both are remembered on the device.
- Simple view has the approvals page's grid: grid lines, 42 px rows, buttons as high as the row, yellow for an extension, the figures in the bar at the bottom. Modern view has the same layout in its own colours.
- Where the list is narrow, Approval email, Ref, Type, Length and Submission step aside in that order; the Decision buttons stay in view.
- "Clear all" now takes the ticks off, as on the approvals page. The filters have their own "Clear filters", shown only while one is on.
- Fixed on the way: what is typed in Remarks was lost when the list refreshed itself every 2 minutes; the list went back to its top at the same moment; "DRAINAGE" and "Drainage" were two types in the filter.

**A file opens from the right.** Asked for on 31 Dec, 4:38 PM: "When opening the links of the reference files, I want the file to more pop up from the right side so they don't open in a new tab."

- The files in OKB Fund (history of the figures, the latest report, receipts, attached files) glide in from the right (`FileDrawer`, `fileLink()`). Another file clicked beside it takes its place. X, Esc or a click on an empty part of the page puts it away; its left edge can be dragged.
- Google's own preview shows the file, so it must be shared by link (the fund folders are). "New tab" and Ctrl/Command-click still open it in Google Drive.
- To use it elsewhere: `fileLink(url, words, name, line under the name)`.

**Checked**: `rq_test.py` (137: 7 screen sizes, both looks, phone), `fd_test.py` (35), and the older checks.

## What is new on 31 December 2026: the OKB Fund tab

`index.html` and the server changed (server 1.10.0, Apps Script version 22, deployed 31 Dec 2026, 4:21 PM). New server file: `Fund.gs`.

Asked for on 31 Dec: "one thing i want to add to this app is a tab where they can see the obligations released to them and where they can update stages of use of the fund. and update the used funds etc" (3:38 PM) and "for the ncr view this means i should. see the contents of https://okbdisbursements.boerecords.online/?uploader=1" (3:53 PM).

**Who sees what** (`#/funds`, in the menu after Register Waterway; on Home a button for offices)

| Account | Sees | Updates |
|---|---|---|
| DEO | Its own fund | Its own |
| Regional Office | Its region: offices, SARO releases, submissions, changes over time, notes, as on the fund site | Its own and those of its DEOs |
| Central office | All regions, then one region | Any office |
| View-only | As the central office | Nothing |

**One list of figures.** Nothing is kept twice. The figures are read from the OKB Fund Utilization Database, the Google Sheet behind okbdisbursements.boerecords.online; the releases (date, SAA number, amount) from the Finance Service log that site shows.

**An update never writes in the database by itself.** The portal hands a change request to the database's inbox folder in Drive, the way its own rules ask. The database's script picks it up within 5 minutes and adds a new entry beside the old one, with its document, reason and audit trail. Until then the tab shows the new figures as being recorded. Each update makes a PDF receipt in the region's folder; one PDF, JPG or PNG of up to 10 MB may be attached.

**What it refuses**: a paid amount above the obligated one, an obligated amount above the release, no change at all, and an office outside the account's reach. The released amount cannot be changed there. Lowering an amount needs a reason.

**The stage asked for is that of the money that is left.** The database marks a fund as "Obligated or paid" as soon as anything is obligated, so that stage says nothing about the rest.

**For whoever changes it**

- Server: `apiFund_`, `apiFundRegion_`, `apiFundHistory_`, `apiFundUpdate_`. The registry sheet gets a tab "Fund Updates" with the first update. An update is not counted as the region's Tuesday or Friday report.
- Run `checkFund` in the editor to see that everything can be read (it changes nothing), and `checkFundInbox` to see that the database still picks up requests (it sends an empty one).
- The page shows the tab only when the server is 1.10.0 or later.

**Checked**: `fund.js` (21, the portal's server beside the database's own script), `fund_test.py` (72: DEO, region, all regions, view-only, the form, refusals, phone, unfolded Duo, laptop, Simple view), and the older checks.

## What is new on 28 December 2026 (night): Reject asks for the reason

`index.html` changed here. The e-mail itself is made by the **Registration Portal's** own Apps Script project, where two files changed: `WaterwayApprovalBackend.gs` and `ApprovalQueue.gs`. This portal's server stays at 1.9.2.

Asked for on 28 Dec, 10:14 PM: "Change the configuration such that I can set the reason or the note of the rejection. [...] the warning for possible duplicate or overlap can just be used as the reason so that I don't need to type. I will just click reject. Then there will be options reject without any note or reject using the overlap reason." And at 10:17 PM: "change the color of the reject button to apply the same shade of red [...] red with transition Just like the green approve button".

- **Reject** (in the Decision card and in the list) opens its choices; nothing is decided by the first click. **Reject with my remarks** (only when something is typed in Remarks), **Reject with the overlap reason** (only when the duplicate check warns), **Reject without a note**. Each shows the words that will be used. Then the usual 5 seconds with Undo.
- The overlap reason is made from the duplicate check (`aqWhy`), without the lines that speak for the request, and at most 500 letters, which is what the server keeps.
- The card says how it was rejected and, once saved, whether the reason was e-mailed. It goes by the server's answer ("The reason was sent to the applicant."), so with an older Registration Portal it says that the reason is only in the sheet.
- A request sent through this portal (not through the Registration Portal) works as before: a reason in Remarks is needed, and the office gets it.
- The button: `.btn.no`, red built like the green `.btn.ok`. Also on Account verification. Delete and Revoke keep `.btn.danger`.
- In the Registration Portal's project: `handleWaterwayApprovalRequest_(e, reason)`. Only `okbQueueDecide()` passes a reason, after the passcode; an approve/reject link in an e-mail cannot carry one. **These two files need a new version deployed from okbshadows.**

**Checked**: `rw_test.py` (new, 30), `wr_done_test.py` (86) and the older queue checks.

## What is new on 28 December 2026: the unfolded iPhone Duo, held sideways

Only `index.html` changed. The server stays at 1.9.2.

Asked for on 28 Dec, 7:32 PM, with three pictures of the portal opened from the Home Screen: "the left blue bar it was cut when I scrolled down. must not be like that. always blue shade. scrollable contents. 2. the top bar. can you move the el3ments a little left so that iPhone duo time and signal will not cover the buttons. 3. after scrolling down and returning up. the top bar can no longer moved to top most like when I started. it's keeping the margin when it shouldn't. fix"

**What the pictures show** (2576 x 1812 px = 951 x 669 points; the page is drawn at 85%, so it is 1119 x 787 px)

- 7:30 PM: the page has the whole screen, the clock floats over its top right corner, and the phone scrolled the page without telling the page: the header and the side menu, which stick by the scrolling, left with it, and pictures that come in when scrolled to stayed empty.
- 7:32 PM: the phone has put its strip for the clock (82 points, 96 px of the page) across the top. That strip belongs to the phone; the page can put nothing in it. Others report the same: an app on the Home Screen of an iPhone Duo loses 82 points of height after it is turned.

**What changed, on an iPhone Duo only**

- Opened from the Home Screen the page itself no longer scrolls (`html.shell`). The header and the side menu stand still, the side menu is as high as the screen and scrolls by itself, and only `.main` scrolls, inside its own place. The phone has no page scrolling left to get wrong. (That its strip came back with that scrolling is read from the pictures, not proven.)
- **The corner with the clock** (`html.clock`, `--clock-w`, `--clock-h`, worked out by `Edges`): 84 points wide and 106 high, from the pictures. The header's buttons end before it. What rests at the right edge (the maps that stay in view, the row of region buttons, the headings that stick) stays below or beside it. The rest of the page keeps its full width. When the phone keeps its strip across the top, the corner reaches only into the header. In the Simple view, whose header is low, the page ends before the clock all the way down.
- An opened photo's close button, dialogs, notices and the sign-in page's button keep clear of the corner too.
- After typing, a push that the keyboard left behind is undone (`shellStill`).
- In Safari (not from the Home Screen) the unfolded phone reports a strip at the top once its bar gets small, although the page starts below that bar. That strip is now ignored (`html.duo:not(.home-app)`).
- **Account**, "How the portal looks", has one line on this phone: how big the page is and whether the phone keeps a strip above it.

**For whoever changes the page**

- Never use `window.scrollY`, `window.scrollTo` or a scroll listener on `window` for the portal's pages. Use `Scroll.y`, `Scroll.to()`, `Scroll.listen()`, `Scroll.left`, and `Scroll.root(el)` for an IntersectionObserver.
- A part that sticks to the top uses `var(--stick)`, not `var(--hdr-h)`; one at the right edge adds `var(--drop,0px)`. A height taken from the screen uses `var(--page-h)`, not `100vh`.
- An iPhone Duo is known by the shape of its screens (`html.duo`).

**Checked**: `duoland_test.py` (every page of an administrator, both states of the phone, the header folded small), `duoland_more.py` (what goes by the scrolling, folding and turning the phone, six other devices box for box as before), `duoland_gate.py` (sign-in), `wk_duoland.py` (Safari's engine family, both looks), and the older checks. **Not checked on a real iPhone Duo.** If the phone puts its strip across the top by itself, the header starts right below it; others report that closing the app and opening it again takes the strip away.

## What is new on 25 December 2026 (4 PM): the sign-in page, redesigned

`index.html` and the server changed (server 1.9.2, Apps Script version 21, deployed 25 Dec 2026, 4:09 PM).

Asked for on 25 Dec, 3:45 PM: "redesign the sign in. i dont want registration there. make it a special notification in the log in screen. it will be "account verification" meaning they will need to submit. so only sign in tab in log in screen now. Select your Area in the Map or Click Below. add also a search bar ... after loading in the screen the cursor should already be in this textbox so user immediately types. then if there are multiple results, multiple highlights in map too. For example. when someone types oriental. all those with oriental should be suggested below text box and those with oriental gets colored in map too."

**The card** has one title, **Sign in**. Under it: the search box, his sentence over the region buttons, and at the foot the notice. The tabs are gone. Without a map beside the card (a phone, a narrow window) the sentence is "Or Select your Area Below".

**Typing an office**

- The cursor is in the box when the page opens and when the opening animation ends. Typing during the animation ends it and nothing typed is lost. Typing with the cursor nowhere goes into the box as well. On a phone or tablet the box waits for a tap: its keyboard would cover the regions.
- What matches is listed under the box, over the card, so the box and the card never move while typing. Rows that stay glide to their new places, new ones fade in, the others fade away. Up to 40 are listed; the rest are counted.
- **On the map** every DEO that matches shows in its own bright colour and the rest of the country steps back. When all of them are close together ("manila") the map goes nearer. A match only a few pixels wide gets a dot. A click on a match picks it; the dot on each row's icon has the colour of its area.
- Arrow keys walk the list and the row stands out on the map, Enter picks (the first when none was walked to), Esc empties the box.
- **What is found** (`findOffices`): an office by the words of its own name, in any order, from the first letter (a part inside a word from 3 letters); accents do not matter. A region by its number or short name ("x", "10", "region 10", "4a", "ncr") or by a word of its name that is in no office's name ("bicol"): its Regional Office first, then its DEOs. A central office also by its initials ("boe").
- **Change** goes back to where the office was chosen: the empty search box and the regions when it was typed or remembered by the device, the list of its region when it was clicked there.
- A mouse that only rests where the list opens points at nothing; it counts once it moves.

**Account verification** took the place of the Register office tab (`verifyState`, `paintVerify`).

| Shown | When |
|---|---|
| "Account verification. Every office submits its signed letter once." with Submit | No office is chosen |
| "Account verification needed", with the name of the office, and Submit | The chosen office has not submitted its letter. It can still sign in with its PIN |
| "Account verification submitted" | Its letter is being checked |
| Nothing | The office is verified, or it is a central office |

Submit opens the form in the same card, with a way back beside its title. An office chosen already is not asked again, and what was filled in stays when one goes back and forth. **The form no longer asks for a password:** every office has a PIN and keeps it. The server says it takes the letter that way (`caps: verify`); with an older server the page still asks. In the lists "Registered" is now **Verified**, and in the Admin console "Registrations" is **Account verification** (same place, same buttons). The e-mails say the same. The wording of the sample letter is unchanged.

---

## What is new on 25 December 2026 (3 PM): a Regional Office shows its provinces

`index.html` and `ph-deo-map.json` changed. The server is not changed.

Asked for on 25 Dec, 3:00 PM, with a picture of Regional Office XII chosen: "when regional office is selected. show the provinces. instead of towns".

- **A Regional Office that is chosen shows its provinces:** each one whole piece in one colour, with white lines between them and its name on it. The lines between towns and between DEOs are not drawn there. Pointing at the Regional Office in the list shows the same, so nothing changes colour at the click.
- **Colours:** the same six bright colours. Every province of a region has a colour of its own, the one of its biggest DEO where that is possible. Region III has seven provinces: Aurora and Bataan, which do not touch, share one.
- **Metro Manila has no provinces.** NCR keeps its cities in the colours of its DEOs, now with their names (a city under two DEOs is named once). In Region IX, Isabela City stands beside the three provinces: it is in the region, its province (Basilan) is not.
- **A DEO can still be picked on the map** while its Regional Office is chosen: pointed at, its part gets lighter with its outline and its name; a click chooses it, with its towns.
- Nothing else on the map changed: a region opened, a DEO pointed at or chosen, and a central office look as before.
- **The map file** has two additions: `provs` (name, place and room of the name, colour number) and, for each DEO, `v` (the place of its province in that list). Every DEO lies in one province, so no line was added (587,556 bytes; it was 583,279). It is asked for as `ph-deo-map.json?v=20261225p`. With an older file the map works as before.

---

## What is new on 25 December 2026 (afternoon): whole e-mails, a denser LOADING, the chosen DEO in its own colour

`index.html` and the server changed (server 1.9.1, deployed 25 Dec 2026, 1:41 PM).

Asked for on 25 Dec, 1:36 to 1:42 PM:

- "show the whole email. push it" (a waterway's Registration history)
- "when the dots are forming the loading... there should be no dots in the back ground. also make the LOADING... more dense."
- "i noticed that selected DEOs are always orange. use their mouseover color. make them appear a little "lifted" with shadow. when selected"

**Whole e-mails.** The applicant's e-mail in the Registration history, and the sender's in the Volume entries of the same page (entries with no office on record), are shown whole to every signed-in account that may open the waterway. Before, only administrators saw them whole. Phone numbers stay with administrators, and the lists that can be read without a sign-in still carry shortened addresses only.

**The word LOADING.** Every dot of the page now goes into the word, so nothing is left behind it. The word is as large as before, with its dots 1.6 to 2.4 px apart (they were 3.4 to 4.4), just touching. On a screen with fewer dots than that takes (a phone, a laptop), a dot parts into two or more on its way to the word and they become one again on the way back.

**The chosen DEO on the sign-in map** keeps the colour it has when it is pointed at. It stands 6 px above the map on an edge of its own darker colour and casts a soft shadow; the names of its cities and municipalities stand on it. A Regional Office is shown the same way: its whole region, lifted as one piece (in its DEO colours at first; since 3 PM in the colours of its provinces). A central office still colours the whole country in the portal's orange.

---

## What is new on 25 December 2026 (afternoon): the top is filled and nothing is stretched on an unfolded iPhone Duo

Only `index.html` changed. The server is not changed.

Asked for on 25 Dec, with a picture of the sign-in page on an unfolded iPhone Duo (the portal opened from the Home Screen): "It seems like the top bar is not occupied because of the time. I think it's better if the top will be filled. Also, the screen looks stretched width-wise. Fix that. It's noticeable in the beginning animation."

**The stretched opening**

- **The cause:** on the unfolded phone the page starts below the strip with the clock, but the phone's own figure for the height of the window (`innerHeight`) still counts that strip: 787 px, while the page is 691 px high. The opening was drawn 787 px high and squeezed into 691, so everything in it looked 14% too wide. The sign-in page itself was not stretched (its dots measured the same both ways in the picture).
- **Now** a drawing that covers the page is as big as its own place on the page (`pageBox`), and that place is watched: when it changes, the picture is made to the new size at once, also when the window sends no message about it. The same holds for the dots that circle the card while a sign-in is checked.

**The top of the screen**

- The strip behind the clock belongs to the phone: a page opened from the Home Screen can put nothing in it. iOS paints it in the colour of the bar it finds at the top edge of the page, and the sign-in page's header is not a bar to it, so the strip kept the grey of the ground and looked like an empty bar.
- `TopStrip` gives iOS that bar. The strip is now **white, one piece with the header**. During the opening it goes along with the picture: dark in the night part, then the page's ground, then white as the header comes in (at once with Skip).
- On an iPad it is never dark (iOS keeps there the colour of the first touch). On computers and Android nothing is added.
- **Not used:** the older setting that lets a page run under the clock (`apple-mobile-web-app-status-bar-style: black-translucent`). Apple calls it deprecated, the phone reads it only when the icon is added to the Home Screen anew, and developers report a white clock with it, which cannot be read on a white header.

**For the same reason, on the same phone**

- Unfolding the phone while the sign-in page shows: the page could keep the rules for a narrow phone and leave out the map, because the phone can announce the change before the page has its new size. The width that is clear is now watched itself.
- Signed in on a wide screen, the side menu and the page are as high as what shows (`100dvh`), not as high as the screen with the strip.

**Checked** on a practice copy given the phone's numbers, in Chrome's engine and in Safari's (WebKitGTK): the squeeze seen before and gone after; the size changing during loading with no message; the strip's colours through the whole opening, with Skip, in the Simple view, on an iPad; the phone unfolded with the page open. The settled sign-in page is the same picture point for point on computers, ordinary phones and the closed Duo, and so is the opening on computers. **Not checked on a real iPhone Duo.** How iOS colours the strip is taken from the source of WebKit and from tests others made on iPhones.

## What is new on 25 December 2026 (noon): every DEO a waterway touches, and other regions are refused

`index.html` and the server changed (server 1.9.0, deployed 25 Dec 2026, 11:43 AM).

Decided on 25 Dec, 11:17 AM, in answer to three questions:

- (should the server refuse a DEO's submission for a waterway under another office?) "refuse if another region. allow if same region"
- (which of the SSOT's two lists of offices is right?) "both are right. but as I've said. use the location and of the points. and check if inside jurisdiction. but catch is that sometimes waterways are the boundaries of to DEOs or regions. sometimes not just 2.. so can be both"
- (LOADING in capitals?) "OK"

**Which DEOs a waterway is under**

- The traced points decide. Every point is looked up in the areas of the sign-in map (`ph-deo-map.json`, 197 DEOs). A waterway is under **every** DEO
  1. whose area holds at least 3% of its points (two or more), or
  2. along whose border it runs: a fifth of its points lie in that area or within 50 m of it.
- So a river that is the border shows two, three, up to five DEOs, of one region or of two, the one with most of the line first. Pointing at a label tells how many of the points lie in that area.
- A waterway with no line in any area is under the offices the SSOT names for it, in **both** of its lists: the OFFICE column of `SitevsWaterway`, and `WaterwayVsOffice`. With no line and no office named, nothing is shown.
- Measured on the SSOT of 25 Dec: of the 362 waterways with a line, 299 are under one DEO, 51 under two to five (Pasig River and San Juan River: five), 12 under none (11 of them in Maguindanao, where the map has no DEO). 11 NCR drainages without a line show the two or three offices the two lists name.
- **To correct one**: correct its line. The words in the SSOT count only for a waterway without a line.

**Who may send for a waterway**

- **Same region: allowed.** A Regional Office or a DEO may send output, upload photos and extend for every waterway of its region, whichever DEO it is under. When it is under another DEO, a line above the form says whose it is and that the sender is recorded. This replaces the "View only" of that morning.
- **Another region: refused by the server**, for output, photos, extensions and for opening the waterway: "This waterway belongs to another region."
- **A river on the border of two regions is open to both.** 11 waterways are registered under one region while their line also lies in the next: Caingin Creek, Marilao River and Meycuayan River (NCR, also III); Manggahan Floodway, Marikina River, Nangka River, Pasig River, Sapang Buli and Zapote River (NCR, also IV-A); Obando Flood Dike (III, also NCR); Abulug Calog Norte - Simayung (CAR, also II).
  - The offices of the second region find them in Waterways, Home's search, Output & Sketch, Photo Uploading, Let the System Identify and Extend, marked with the region they are registered under. Their photos are in the Daily photos of both.
  - The totals, sites, CSV and PDF of a region stay its own, so nothing is counted twice.
- The server uses the page's rule on the same file, once a day and whenever a line is added, and keeps the short list of border waterways in the script's properties. If the file cannot be read, the list it has stays in use.

**Where it shows**

- The page of a waterway: one label for each DEO, the office signed in marked in orange.
- The Waterways list: the DEOs in each row, in the Simple view as a column **DEO** that sorts. The filter finds a waterway under each of its DEOs.
- Output & Sketch and Photo Uploading: a DEO finds the waterways under it first, then **Other waterways of the region**.

**Checked:** the page's rule, the server's and a separate calculation give the same DEOs for all 362 lines; 75 checks of the pages, 26 of the rule on the real lists, 113 of the server on the practice copy; on the live server: another region refused, Daily photos of a DEO with its own region only, and the same 11 border waterways.

---

## What is new on 25 December 2026 (morning): Let the System Identify, and the word LOADING after a sign-in

`index.html` changed. The server is not changed for these two.

Asked for on 25 Dec:

- "when uploading photo thru the portal. add also a button above. "Let the System Identify" "if your photos have location details embeded, system can upload it on the right waterway" this is a feature of my photo uploading thing."
- "change the repetitive pulsation when loading after log in. instead make the particles form Loading . . ."

**Let the System Identify (Photo Uploading)**

- On the first page of Photo Uploading, above the list: **Let the System Identify**, with the line "If your photos have location details embedded, the system can upload them to the right waterway."
- Press it and choose the photos (60 at most). The page reads the location the camera saved inside each photo, measures it against the traced lines of the region's waterways, and names the waterway, with a small map of its line and the photos. **Upload to this waterway** opens that waterway's form with the photos already on it, their dates and pins read as always. Nothing is sent until **Upload** is pressed there.
- The limits are the Photo Desk's own:
  - one photo: within 120 m of the line, and clearly nearer than the next waterway (75 m nearer, or 1.8 times as near);
  - several photos: all nearest to the same waterway, the middle one within 150 m and none beyond 300 m;
  - near but not clear (within 600 m): up to three waterways are offered to choose from;
  - photos of two or more waterways: each group is offered on its own, since photos are sent one waterway at a time;
  - no location in the photos, or no line within 600 m: it says so and the list is used. Nothing is guessed, and the phone's own position is never used.
- Photos with no location go along to the form, where they are pinned by hand as before.
- The lines are the region's map lines (up to 140 points a waterway); the few waterways nearest the photos are then measured again on their full lines.
- A DEO is told when the waterway found is under another office; it may still upload to it (see the section above).
- A waterway with no traced line cannot be found this way: choose it from the list.
- The location is read on the device, from the first half megabyte of each photo (JPEG photos; a HEIC, PNG or WebP photo is taken along and pinned by hand). Nothing is sent to the server for this step.

**The word LOADING after a sign-in**

- After a sign-in the dots gather and burst as before. If the portal's first page is not there 0.85 beat (about 1.6 s) after the sign-in was answered, the dots come back and form the word **LOADING** in the middle of the page, in the titles' lettering and navy, with three orange dots after it that come one after another and leave together, round after round. Before, the pulse was played again and again.
- When the first page is there, the word lets go: its dots burst outward to their own places all over the page and the portal comes in, about 0.9 s after the page arrived (it was up to a whole pulse, 2.7 s).
- A first page that is there in time shows no word: one pulse and the portal, exactly as before.
- Once started the word is always finished and stays a moment, so half a word is never flashed.
- The word's size follows the size of the window: up to about 620 px wide on a computer, about 290 px on a phone. (Since the afternoon of 25 Dec every dot of the page is in it: see the section above.)
- The longest wait is still 20 seconds, and the safety net for a tab that was put away is unchanged. The Simple view and "reduce motion" show no dots, as before.

**Checked on the practice copy:** Let the System Identify 65 checks in Chrome and 6 in WebKit (the engine of Safari); the word 66 checks, 6 more in WebKit, and a frame-by-frame measurement that no dot jumps or jolts (60 steps a second, at 1440 x 900 and 390 x 844); the older checks all pass.

---

## What is new on 25 December 2026 (early morning): the DEO a waterway is under, a search bar on Home, Daily photos for offices

`index.html` changed. The last part needs server 1.8.0 or later (live since 25 Dec, 11:43 AM, as 1.9.0).

Asked for on 25 Dec:

- "i logged in region 10 account. but i should be able to see which DEO under it has accomplished this , adjust settings so all can see."
- "in the home of regional and deo log ins. there must also be a search bar. ez life"
- "there is a download pdf function when im logging in the secretariat. this function should also be available for DEOs and ROs under them. Also, daily photos should also be available for ROs and DEOs. not only central office accounts."
- "the only way i can think of to associate the DOE with the waterways is by checking if the waterways fall within their area of jurisdiction. then they can view and modify for those. but thehy should still be able to see other waterways in their region. implement it unless there are issues"

**Which DEO a waterway is under (every account sees it)**

- The page of a waterway shows a label beside its type: the outline of the DEO's area and its name. The Waterways list shows it in each row, has a filter **All offices / Under my office / each office / No office on record**, and its search finds office names too.
- *How the offices are found, and who may send, was changed at noon the same day: see the section above.*
- The areas are the ones of the sign-in map (`ph-deo-map.json`, 197 DEOs). Nothing new is read for a waterway that is already on screen; the file is read once, a moment after the portal opens, for DEO and Regional Office accounts. Since 25 Dec, 5:40 AM, the sign-in map and this rule share one request for the file (`mapFileOnce`): right after a sign-in on a computer it had been asked for a second time.
- Seen while building: where the SSOT names a DEO, the map often disagrees. Camarines Sur: 30 waterways checked, the map agrees on 2 (the SSOT's district labels and the map's areas are drawn differently). NCR: 67 checked, 36 agree. Elsewhere: 30 checked, 28 agree.

**A search bar on Home**

- Between the title and the figures: **Search N waterways and drainages: name, site or office**. Every word typed must be found in the name, the site or the office. Up to 8 results, each with its site, office, status and progress.
- Arrow keys and Enter work; **/** puts the cursor in it; the last line opens all the matches in Waterways. Central offices have it too.

**Daily photos for Regional Offices and DEOs**

- With server version 1.8.0, an office's menu has **Daily photos** after Home. It shows the photos of **its own region** only, day by day, with the same PDF report and ZIP as the Secretariat has, for that region.
- The server decides the region from the account, not from what the page asks, and gives an office no uploader contacts.
- The page looks at the server's version each time it opens; with an older server the menu of an office is as before.

**Checked on the practice copy:** which DEO and the DEO rule 44 checks in the page and 24 on the real lists outside it (all 518 waterways: 466 fall under a DEO, 52 under none); Home search 29; Daily photos for offices 39 in the page and 9 on the server code; the older checks all pass.

---

## What is new on 25 December 2026 (later): colour for what is pointed at, the shape of each office, dots that form the map

`index.html` and `ph-deo-map.json` changed.

Asked for on 24 Dec:

- "the highlight of a region in the map, when the region is mouseovered, is not very contrast with the map. since map is greyscale, the highlighted area should be colored and bright. see colors used in the second photo. use that for highlighted area."
- "these are the icons of DEOs in the log in. change that. use a thumbnail icon equivalent to the shape of their DEO's area of jurisdiction"
- "in the intro animation . when the particles spread to the background there should also be some particles that will move together to form the map."

**What is pointed at shows in colour**

- A region pointed at (its button, the map itself, or its Regional Office in the list) lights up with **each of its DEOs in its own bright colour**. The colours are the six of the "DPWH DEO jurisdiction map" (its Shaded Relief design): `#2f9bff`, `#ff7a2a`, `#ffd21f`, `#19c79a`, `#ff5a9e`, `#9d6bff`. Each DEO has the colour it has on that map, so two DEOs that touch never share one (360 pairs of neighbours, none alike).
- A DEO pointed at in an open region shows in its own colour, with its cities and municipalities in white on it.
- Everything else stays grey. With nothing pointed at, the map is drawn exactly as before (compared pixel for pixel). (The chosen office kept the portal's orange until the afternoon of 25 Dec: see the section above.)
- The number of each DEO's colour is in `ph-deo-map.json` (property `c`, 0 to 5), taken from the artifact's own data. Nothing else in the file changed. It is asked for as `ph-deo-map.json?v=20261225`.

**The icon of an office is the shape of its area**

- In the list of offices, a DEO's tile shows the outline of its district and a Regional Office's tile the outline of its region: white on the same navy (DEO) or orange (Regional Office) tile. The office that was chosen, above the PIN boxes, has the same tile. So has the list in the template wizard.
- The tile is 40 px (it was 34), the shape about 30 px. A row is as tall as before.
- The outlines are kept **in the page itself** (`OKB_SHAPES`: 197 DEOs and 17 regions, each fitted into a square of 64 by 64, two letters per point, about 31,000 characters), so they are there at once, on a phone too, where the map's own file is not read.
- Cavite 5th DEO keeps the line icon: its area is not on the map yet. The central offices keep the shield.
- The Simple view shows no icon tiles, as before.

**Some of the opening animation's dots form the map**

- Where the map has its place, in the last part of the opening animation the dots floating on the map's side of the card leave together and land on the map's land, each in the grey the map has there. The map itself then fades in over them (1.5 beats into the last part; it was 0.95) and they fade away.
- **No dot is added.** They are the spare dots that used to draw the card a second time; the card still has a dot for every one of its places on a window of 1440 by 900 or larger (on a small window it gives up to an eighth of them).
- If a region is picked while the dots are still on their way, they let go at once and the map comes in as it did before. With no room for the map (a phone), no map file, or less motion asked for, nothing changes.

**A sign-in is taken only for the office that was chosen.** A Regional Office or a DEO is let in only when the server answers for that same office; anything else is refused on the page with a message, and nobody is signed in. (The server refuses first since its version 1.7.1; see below.)

---

## What is new on 25 December 2026 (server 1.7.1): a lost heading no longer changes who signs in

The server reads its sheet by the headings of each tab. A heading erased by hand made it blind to that column, and an office's sign-in then failed in a confusing way. Now:

- A heading that is simply blank, where the server itself wrote it, is typed back by the server and noted in its activity list.
- A heading typed over with other words is refused with a message that names the tab, the heading and its cell. Nothing is read, made or saved on a guess.
- A session opens only for the account that was asked for. There is no "otherwise" case.

---

## What is new on 25 December 2026: the cities and municipalities on the sign-in map

`index.html` and `ph-deo-map.json` changed. Nothing on the server changes for this.

Asked for: "in the log in screen map on the right can you also show the municipalities there? the dpwh deo jurisdiction artifact i made shows these. please show them here too. maintain gray scale".

- **The lines between the cities and municipalities are drawn inside every DEO**, in the same white on grey as the other lines, and the finest on the map (0.6 px; a DEO line is 0.8, a region line 1.2). The map stays greyscale.
  - The whole country showing: they are only a hint (strength 0.16).
  - A region button pointed at: that region's lines come up a little (0.44).
  - A region picked: its lines are clear (0.62) and its DEO lines a little wider, so the two are told apart. The regions that have stepped back show none.
  - An office chosen: its lines are white on its colour.
- **An office is chosen and the map is at rest: the names of its cities and municipalities are written on its area**, in the portal's own lettering (Barlow Condensed, navy with a soft light edge), on a layer of their own that fades in and goes when the map moves. "City of Tuguegarao" is written TUGUEGARAO CITY. A long name stands on two lines.
  - The size is the largest of 13, 12, 11 and 10 px at which every name finds a place.
  - A name stands at its own place, or just above, below or beside it. Where the places are too crowded (Abra has 27), a name is set aside with a fine line and a dot back to its place. No name runs into another, into the words at the top of the map, or off the map; no line crosses a name.
  - On a 1440 × 900 window all 197 offices show every name that is in their view: 1,515 names, 39 of them set aside with a line. Five island towns lie beyond the edge of their office's view and are not named: Jomalig (Quezon 1st), and Magsaysay, Agutaya, Cuyo and Cagayancillo (Palawan 1st).
  - A Regional Office (its whole region in colour) and a central office (the whole country) show the lines and no names.
- **The file `ph-deo-map.json` was built again** from the data of the "DPWH DEO jurisdiction map" artifact (1,648 cities and municipalities). The 197 DEO areas are the same ones, with the same ids, order, names and views (each made by merging its cities and municipalities; the middle difference in area from the file of 22 December is 0.45 %). New in it: `objects.muni` (the lines inside each DEO, 2,315 of them; `OTHER` holds those of BARMM and Sulu) and `towns` (1,520 names with their place, kind, DEO and the room for the name). It is 582 KB (203 KB as sent, gzipped); it was 272 KB (90 KB).
  - An older page reads the new file as before. This page with the older file shows the map as it was, with no lines or names.
  - As before, the file is asked for only on a screen with room for the map (900 × 470 or more, not the Simple view), after the sign-in card is up.
- **How it is built:** `/home/claude/phmap/muni_decode.py`, then mapshaper (`-simplify variable … keep-shapes -filter-islands min-area=0.6km2`), then `build_muni.js`. The views (`f`) are copied from the file of 22 December.
- In the page (`GateMap`): `MUN`, `MUN_FAR`, `MUN_POINT`, `MUN_W`; `decode()` (`muni`, `towns`); the names layer `.gm-nm` and `names()` (`NAME_SIZES`, `NAME_NEAR`, `NAME_FAR`, `lay(size, guard)`); `GateMap.state` gained `mun`, `om`, `muni`, `towns`, `names`, `namesOn`, `nameSize`, `nameMissed`. Checks: `muni_test.py` (61 checks), `muni_survey.py` (all 197 offices at three window sizes), `wk_muni.py` (WebKit).

---

## What is new on 24 December 2026, at night: the page keeps clear of the iPhone Duo's side strip

Only `index.html` changed. The server stays at version 1.7.0.

Asked for, with a screenshot of the portal on an iPhone Duo that is closed: "The time and camera is obstructing some of the buttons in my unified application in the upper right. Is there something that you can do about it, or is this a matter of iPhone Duo issue?"

- **The cause was the page, not the phone.** On an iPhone Duo that is closed, the clock, the battery and the camera are not in a bar across the top: they sit in a strip down the right side of the screen, about 84 px wide. The portal asks the phone for the whole screen (`viewport-fit=cover`), which makes it the page's own job to keep clear of the strips the phone keeps for itself. It did that only for the strip at the bottom (the home indicator). So the header's buttons, the close button of an opened photo and, in the Simple view, the notices lay under the clock and the camera.
- **Now the page keeps clear of all four edges**, by what the device itself reports for each (`env(safe-area-inset-top / right / bottom / left)`). Backgrounds still run under a strip; whatever is read or pressed stays inside. On the closed Duo the page is laid out 383 px wide, exactly like an ordinary phone of that width.
- **What stays inside:** the header's logos, name and buttons (both looks, the portal and the sign-in page), the page under the header, the sign-in card, the bottom menu, dialogs and the sheets that come up from the bottom, the opened photo with its close button, arrows and bar, notices, the loading screen, the two buttons of the opening animation, and the Simple view's status bar. On a screen wide enough for the side menu a strip on the left is the side menu's to keep clear of: its links start after the strip and the page begins right after the menu (an opened Duo held sideways is likely such a screen; which side its strip is on there is not documented, and the page handles either).
- **A strip at the top** (a bar across the top that the page runs under) makes the header taller by the strip, and everything that sticks under the header hangs from its new lower edge.
- **The rules for narrow phones** (430, 420, 400 and 370 px and less: smaller PIN boxes, tighter buttons on Daily photos) now also go by the width that is clear when the device keeps a strip at a side. The closed Duo is 467 px wide but 383 px of it is clear, so it gets them.
- **Account**, under "How the portal looks", says what the device keeps when it keeps a strip at a side or at the top, for example "This device keeps 84 px on the right of the screen for itself (its clock, battery or camera)." On other devices the line is not there. If the line is missing on a closed Duo, the phone is not reporting its strip to the page, and this fix cannot work there as it is.
- **Simple view, the sign-in card on a phone:** the one long name on a region button (MIMAROPA) stood 8 px out of its button on each side on every phone up to 430 px wide (the Simple view's own rule for the letters won over the small size the modern look gives that name). It now fits its button. The other 17 names keep their size.
- **At the bottom**, what is pinned now stands above the home indicator wherever it did not yet: the bar of an opened photo, the last line of a sheet that has no row of buttons ("More"), the box of the "please wait" cover, the stack of held approvals, and on a wide screen the save bar, the upload bar and the side menu's last link. An iPhone that reports its home indicator to the page (opened from the Home Screen, or in Safari with its bars folded away) shows the first two.
- **Not changed.** A device that reports no strips (computers, iPads, Android phones, an iPhone in Safari held upright): every box of the page is where it was, and so are the things that come and go on it (a day being fetched, a button at work, a notice, a dialog, the "please wait" cover, the "More" sheet, an opened photo). One exception, a repair: in the Simple view on a phone a site's page was 4 px wider than the screen (its row of waterway chips reached past the page) and could be nudged sideways; it no longer is. An ordinary iPhone held sideways reports a strip at each side for its camera; the page now keeps clear of those too, as apps do.
- **Checked** in the practice Chrome told to report the Duo's strips (`edges_test.py`: the closed Duo upright and sideways, the opened Duo upright and sideways with the strip on either side, an ordinary phone sideways; both looks; every page of an administrator and of an office at the top and scrolled to the end; the sign-in page; dialogs, notices, the opened photo), and in WebKit, the engine of Safari, with the strips given through the page's own variables (`wk_edges.py`). In both, with no strips, the page before and after are the same box for box. **Not checked on a real iPhone Duo.**
- In the page: `--safe-t`, `--safe-r`, `--safe-b`, `--safe-l`; the block "THE EDGES OF THE SCREEN" in the styles and in the script (`Edges.read`, `Edges.apply`, `Edges.clear`, `html.uw-430` and the like, `edgesNote`). The header's height: the registered `<length>` variable is now `--hdr-h0` (plain px, as before) and `--hdr-h` is worked out from it plus the top strip, so every rule that used `--hdr-h` takes the strip in without being touched.

---

## What is new on 24 December 2026: after a sign-in the dots keep pulsing until the first page has loaded

Only `index.html` changed. The server stays at version 1.7.0.

Asked for: "in the beginning if things are still loading. repeat the pulsation of the background particles until data loads".

- **Before.** After a sign-in the page's dots gather in the middle and burst outward once (the pulse), and the portal came in 2.7 seconds after the sign-in was answered, whether or not its first page had arrived. A slow first page came in showing grey placeholders.
- **Now.** The portal stays behind the dots until its first page is there. While it waits, the pulse is played again and again: every dot flies from its place straight through the middle of the page to the place opposite, and back in the next pulse, so the whole field gathers and bursts like the first pulse. A new pulse starts every beat of the opening animation (1.85 seconds), and a dot that has landed leaves again after a short rest, so the page is never still.
- **When the first page arrives**, the pulse then under way is the last one, and the portal comes in on that pulse's usual schedule (the page's own dots return 1.15 beats after it started, the portal comes in 0.3 beats later). A pulse that has only just started (under 0.2 beats, when hardly a dot has moved) is called off, so the wait is at most about two and a half seconds after the page is there.
- **A first page that is there at once** (the usual case when the device still holds the lists from an earlier visit) plays exactly as before: one pulse, the portal in after 2.7 seconds.
- **"There" means**: the page asked for last has run to its end, the Registration page is no longer looking for requests that wait, and no part of the page still shows a grey placeholder. For an administrator that is Daily photos, or Registration when requests wait; for an office it is Home with its figures, its list of unmapped waterways and its activity.
- **The longest wait is 20 seconds.** After that the portal comes in with whatever its first page shows.
- **Signed out while it waits**: the sign-in page comes back clear and within reach, and the dots are cleared.
- **A tab put in the background** (the dots are not drawn there): a safety net brings the portal in 3.6 seconds after its first page is there, and never earlier than 6 seconds after the sign-in.
- **Not changed.** The opening animation of a page opened with nobody signed in. Opening the portal while already signed in (there are no dots there; the page comes with its placeholders). Simple view, and a device that asks for less motion: straight in, as before.
- In the page: `firstPageIn`, `ROUTE_ENDED`, `leaveGate`, and in `SignFx`: `end(ok, landed, ready, most)`, `plan`, `firstIn`, and the schedule counted from `go` in `frame`. Checks: `pulse_test.py` (53 checks), `pulse_smooth.py` (no dot ever jumps: every step of the clock, 60 a second).

---

## What is new on 23 December 2026, in the afternoon: the name of a region opens its waterways

Only `index.html` changed. The server stays at version 1.7.0.

- **On a site's page** (Sites, then a site), the line above the name of the site reads "OKB site · Region X - Northern Mindanao". The region is now a link: it opens the **Waterways** tab on that region.
- **On a waterway's page** the line above its name reads "Iligan City · Region X - Northern Mindanao". The site was a link to the site already; the region is now the same link to the Waterways of that region.
- **What opens.** The Waterways tab with that region chosen in the region pills, its whole list and its map. A search, a site or a chip left on from an earlier look at the tab is cleared, so the link always shows every waterway of the region.
- **The address.** The link is `#/waterways/<region>`, for example `#/waterways/X`, so it also works in a new tab or as a bookmark. `#/waterways/ALL` is All regions. Once the tab is open the address is set back to plain `#/waterways`, so the region pills, Back and a reload work as they always did (a reload opens on All regions, as before).
- **Who sees which region.** An administrator or a view-only account can open every region. An office has one region, its own: its link opens its own Waterways tab, and another region typed in the address opens nothing more (the server is not asked for it).
- **No waiting.** The regions are on hand after the line of requests, so the tab opens at once.
- On a phone the two links above a name take a tap a little above and below their small letters too.
- In the page: `regionOpens`, `regionLink`, and the first lines of `ROUTES.waterways`. Check: `reglink_test.py` (54 checks).

---

## What is new on 23 December 2026, later in the morning: Daily photos opens on yesterday; the phone sign-in stays still

Only `index.html` changed. The server stays at version 1.7.0.

### Daily photos: yesterday while today has no photos yet

- **Daily photos** (the menu line, the page after sign-in, the address `#/daily` with no day in it) opens on **today**. While no photo taken today has been uploaded yet, it opens on the **latest day that has photos** instead. That is yesterday as a rule; when yesterday has none either, the day before it, and so on.
- A line between the dates row and the pictures says so: "No photos yet today. Showing yesterday, Tuesday, Dec 22, 2026." When it is an older day: "No photos today or yesterday. Showing the latest day with photos, …".
- **A day chosen by hand is shown as chosen.** The **Today** button, a day in the dates row, the date box and the arrows open that day at its own address (for example `#/daily/2026-12-23`), without the line. Today chosen by hand shows "No photos yet today", as before.
- **The address stays `#/daily`** while the page shows the day it chose itself, so a reload on another day chooses again.
- **PDF and ZIP work on the day on the screen.** On a day with no photos yet, the PDF menu's "This day" is therefore the earlier day; the menu shows its date. Look at that date before sending a report.
- **When today's first photos arrive** while the page shows the earlier day: the next time Daily photos is opened it moves to today by itself, unless the reader is already at work on the page (a click or a scroll). Then the page stays, the dates row shows today's count, and the line goes away.
- **No extra waiting.** What is on hand is used first: the page's own copy of today, the copy that came with the line of requests while another page was open, or the copy on the device. (The copy from the line of requests was not used before, so Daily photos opened from another page asked the server again.) With nothing on hand, one request brings today and the day before together.
- A page of "today" left open past midnight moves to the day to open on, once the server says the new day has no photos.
- After a change of day on a page that was put back from another tab, the day now on the screen is checked for newer photos. Before, that check was skipped there.
- In the page: `dpOpensOn`, `dpTodayOnHand`, `dpDayOnHand`, `dpLoadCold`, `dpTodayCheck`, `ROUTES.daily`, and `swapTo` and `paintAuto` inside `dpDraw`. Check: `dpauto_test.py` (48 checks).

### Phone sign-in: the screen stays still while the PIN is typed

Asked for an iPhone: "when typing pin. don't zoom (safari issue). fix in screen". A practice browser cannot show Safari's own zoom, so the change follows how Safari decides it (WebKit, `_zoomToFocusRect`): when a typing box takes the keyboard, Safari sets the zoom of the whole page to 16 px divided by the letter size of that box, kept between the page's smallest and biggest scale. Letters under 16 px zoom the page in. Letters over 16 px, such as the 24 to 28 px of the PIN boxes, zoom it **out** whenever Safari finds the page wider than the screen.

| What changed | Why |
|---|---|
| PIN boxes, where a finger is the pointer: letters of exactly 16 px. The dot of a typed digit is drawn by the page, as big as before | 16 ÷ 16 = 1: Safari leaves the zoom alone, whatever else it finds |
| iPhone and iPad only: the viewport gets `minimum-scale=1, maximum-scale=1` | Safari's own zoom keeps to these limits. Two-finger zoom still works in Safari. Android is left alone, because there the same setting would switch off two-finger zoom |
| The sign-in page and every row of PIN boxes: `touch-action: manipulation` | Two quick taps do not zoom the page |
| The cursor moves from one PIN box to the next with `preventScroll` (`focusStill`) | The browser does not move the page for each digit |
| Phones (up to 720 px wide, touch): while the card holds a box to type in, it stands in the upper part of the screen, and glides there. Choosing the region and the office stays in the middle. The whole Register office tab counts as typing | The PIN boxes are above the on-screen keyboard, so the browser has nothing to push up when it opens |
| `gateStill()`: when the visible part of the screen changes, a push the keyboard left behind is undone. A push that is needed to see the box in use stays | Safari can leave a page pushed up after the keyboard closes |

- A computer and a tablet are unchanged.
- In a browser inside another app on an iPhone (Messenger, Facebook), two-finger zoom may be switched off by these limits. In Safari itself it is not.
- **Not tried on a real iPhone.** Check: `nozoom_test.py` (36 checks) shows what the page sets for each kind of device, where the card and the PIN boxes stand on five phone sizes, how the cursor moves, and the safety net.

---

## What is new on 23 December 2026: the Registration tab, and the registration history of a waterway

`index.html` changed. The server is **version 1.7.0** (Apps Script version 17): one new file, `History.gs`, and small changes in `Code.gs`, `Data.gs`, `RegPortal.gs`, `Admin.gs`, `Submit.gs` and one line of `Config.gs`. The page works with the older server too: the history then simply does not show.

### Registration: the waterway requests have their own tab

| New | What it does |
|---|---|
| **Its own line in the menu** | **Registration** is the first line under Administrator in the left menu, with the number of requests that wait beside it. It is the approval list that was a tab of the Admin console (Waiting, Approved, Rejected, All; the table, the map, Approve, Reject, Approve selected, Download PDF). The page's heading reads "Waterway Registration". Its address is `#/waterway-requests`. Old links to `#/admin/requests` lead there. |
| **Admin console** | It keeps Overview and Registrations (office accounts), and Accounts for the Secretariat. Its number in the menu now counts office registrations only. |
| **After sign-in** | An administrator who signs in while requests are waiting lands on Registration instead of Daily photos. With nothing waiting, Daily photos opens as before. |
| **A decision is held for 5 seconds** | As on the approval page. Approve or Reject takes the request out of the list and puts a card at the bottom left that counts down from 5 with an **Undo** button (**Undo all** after Approve selected). Nothing is sent to the server before the 5 seconds are over. Then the decisions are saved, one at a time. |
| **All attended** | Only when nothing waits any more **and every decision has been saved** does a notice say **All requests have been attended. Taking you to the Daily Photos.** It counts 3 seconds and then opens Daily photos. **Cancel** (or Esc) keeps the page; **Go now** skips the wait. |

**Good to know**

- **Names.** The tab was first called "Waterway Registration Requests" (5:13 AM) and renamed **Registration** the same morning. The Admin console still has its own tab called **Registrations**: that one is for office accounts.
- **How the landing is decided.** The server now says in an administrator's sign-in reply how many requests wait (this portal's own list, and the rows of the Registration Portal's sheet that are neither approved nor given a status). With none, the portal opens Daily photos at once. With some, it opens Registration, and the menu shows the count before any list has been read. With the older server, or when the Registration Portal is not linked, the portal opens Registration and looks first ("Looking for requests that are waiting…"), then goes on to Daily photos if there are none.
- **It never moves you while you are working.** A click, a key or a scroll on the page, or an open window, stops the automatic move to Daily photos. Reloading the portal on a page's own address keeps that page.
- **Who gets it.** Administrators only (the Secretariat, the OKB Task Force, the Bureau of Equipment, the Bureau of Maintenance and administrator accounts). Offices and view-only accounts sign in as before and do not see the line.
- **The order after the last decision:** 5 seconds in which it can be undone, then the saving (a few seconds to half a minute for each decision on the live server), then the 3-second notice, then Daily photos. While a decision is held or being saved the empty list says so: "Nothing else is waiting. Your decision is held for 5 seconds, then saved. To take it back, click Undo on its card at the bottom left. When it is saved, you go on to Daily photos."
- **In the first version of this page the notice came at the click**, before the 5 seconds were over, and Daily photos opened 3 seconds later while the decisions were still waiting to be saved. The 5 seconds and Undo were there, but the notice said "attended" too early and took attention away from Undo. Corrected at 5:38 AM.
- **The 3-second notice** comes only after decisions made on this page in this visit. It does not come when the page is opened with nothing waiting, when a search or a filter merely hides the requests that still wait, after **Undo**, when a decision could not be saved (the request is back in the list), when another page was opened by hand meanwhile, or after Cancel (until something waits again). A new request arriving while it counts takes the notice away and keeps the page.
- **The cards follow you.** If another page is opened by hand inside the 5 seconds, the card with Undo comes along and the decision is saved from there. If it cannot be saved, its card says so and has an **Open** button back to the request.
- **The number in the menu** leaves out what was just decided and is being saved.
- **Simple view.** A line of the menu that carries a number was 2 px taller than the other lines (24 against 22). The number's box is now 14 px high, so every line is 22 px.

### The registration history of a waterway

| New | What it does |
|---|---|
| **A strip on the waterway's page** | Under the waterway's name and buttons: when it was registered, who applied, and who approved. For example: "Registered Dec 23, 2026 · applied by name@dpwh.gov.ph · approved by Bureau of Equipment · 1 extension". The whole strip is a button, ending in **Registration history**. |
| **The Registration history window** | One card for each request, oldest first: the registration of the waterway, each extension, and also a request that was rejected or that still waits. Each card says **Applied** (date and time, the applicant's e-mail and phone, through which portal, how many points were traced) and **Approved** or **Rejected** (date and time, and how). |
| **Who approved** | For a decision made in this portal: the office of the account, for example "in the OKB Portal by Bureau of Equipment" (and the account's e-mail or username, when it has one). For a decision made on the Registration Portal's approval page or through the link in its approval e-mail, the record keeps only that: "on the approval page" or "through the link in the approval e-mail", with "The record does not name the person". |
| **Nothing on record** | The strip says "No registration request on record" and the window gives the three possible reasons: the waterway was in the list before requests were kept (the record starts on Aug 6, 2026), it was added to the SSOT by hand, or it was renamed in the SSOT afterwards. When the SSOT list itself has a "First Registered" date, that date is shown. |
| **Partly on record** | "Registered" is the day the request was approved. When the approval has no date on record, the strip starts with the day it was applied for and says so: "Applied Aug 6, 2026 · approved, date not on record". When requests are on record but not the registration itself (only extensions, a request that waits, or one that was rejected), the strip says "The registration itself is not on record", and the window says the same under its cards. |

**Good to know**

- **Where it comes from.** (1) The Registration Portal's own sheet, "Waterway Registration" ▸ `RegisteredWaterways`: one row per request, and the note on its Approval cell, which says how and when it was decided. (2) This portal's "Waterway Requests" tab, for requests sent from Register Waterway. (3) This portal's "Activity" tab, which names the account behind a decision made here. (4) "First Registered", "Last Extended" and "Extensions" of the SSOT's `SitevsWaterway` tab. `History.gs` only reads them; it writes to no sheet.
- **As of 23 December 2026** the Registration Portal's sheet holds 275 requests: 256 approved, 14 rejected, 5 approved but not added because the name was already registered. 270 of them carry the date of the decision. The first three requests (August 6 and 7) have no note at all, and two of August 24 have a note without the approval, so for those five the window says the date and the way are not on record.
- **How many waterways have a history.** Of the 518 waterways in the SSOT list on 23 December 2026 (read at 7:00 AM), 206 have at least one request on record (202 of them the registration itself, 4 only extensions). 13 more have no request but a "First Registered" date in the SSOT list, which is then shown. The other 299 have nothing on record (the three possible reasons are in the table above; the record does not say which one applies). 44 requests on record (33 approved, 11 rejected) carry a name that is not in the SSOT list now, so they show under no waterway.
- **Who sees what.** Administrators see the applicant's e-mail and phone and the approving account. Offices (their own region only) and view-only accounts see the whole e-mail too (since 25 Dec 2026), no phone, and the approving office without its account.
- **Matching.** A request belongs to a waterway when the name and the site are the same. A waterway of the same name at another site is another waterway. When the record has the name under one other site only and the SSOT has the name once, the site was renamed since, and the record is taken as this waterway's.
- **How fresh.** The record is read at most once every 10 minutes, and again right after a decision or a new request made in this portal. So a decision made on the approval page itself, or by e-mail link, shows here within 10 minutes.
- **No loading.** The history comes inside the waterway's own reply, so it is read ahead with everything else. The reply has no clock in it: a waterway asked for again is still answered "same" while its history has not changed.
- **The Activity tab is read whole** to find the decisions (as the Activity page already does). If old rows are ever removed from it, the decisions in them fall back to "on the approval page".
- `checkRegistrationRecord` in `History.gs` can be run in the editor: it says how many requests are on record and how many wait.

**Server files of version 1.7.0** (sha256, first 16 characters)

| File | Version 16 | Version 17 |
|---|---|---|
| `Config.gs` | `5f41407ed44d59cf` | `c98eb63c07ae863c` (the version line only) |
| `Code.gs` | `0474a735bbc09698` | `c0ba86ad1296ea20` |
| `Data.gs` | `5a36159fb4356ef3` | `f4bc0b348ccc59bb` |
| `RegPortal.gs` | `6083cd94da684d74` | `dc202b6e0c8d51f7` |
| `Admin.gs` | `0b040031de1a43e3` | `5d1061bebda2c608` |
| `Submit.gs` | `9dede1d6b8580d76` | `1f5458b2d13c1934` |
| `History.gs` | new | `6c4f6f8e6ea7d95e` |

Unchanged: `Auth.gs`, `Manage.gs`, `Users.gs`, `OfficePw.gs`, `Passwords.gs`. Deployed by okbshadows on 23 December 2026 at 6:06 AM, same web app link. Reading the Registration Portal's record with its notes takes the server about 2 seconds (`checkRegistrationRecord`, timed in the editor at 6:57 AM); that happens at most once every 10 minutes, and the other waterway reads take the record from the server's short-term store.

## What is new on 22 December 2026: the map on the sign-in page

`index.html` changed and one file is new beside it: **`ph-deo-map.json`** (the map's shapes). Nothing changes in Apps Script.

| New | What it does |
|---|---|
| **A map beside the card** | On a computer the sign-in card sits on the left and a greyscale map of the Philippines on its right. The two are centred together under the header. |
| **A region is picked** | The other regions fade to a fifth of their strength, the map glides to the picked region, and its name shows at the top left of the map. |
| **An office is chosen** | Its own area takes its own bright colour, lifts off the map with a shadow, and the map glides in until that area is large. The other DEOs of its region step back a little. A Regional Office lifts its whole region and shows its provinces; a central office colours the whole country and marks the Central Office in Manila. |
| **Pointing** | Pointing at a region button or at an office in the card shows it on the map before it is picked. |
| **Picking on the map** | A click on a region of the map opens that region in the card; a click on a DEO of the open region chooses that office. The name of what is pointed at shows beside the pointer. |
| **A chosen office is carried, not swapped** | Choosing an office: the list fades away where it stood while the chosen row glides up and becomes the chosen-office card; the PIN boxes and the Sign in button come in softly. **Change** glides that card back down into its row while the list comes back in piece by piece. A long list stays where it was scrolled to. |
| **Flicker fixed** | The region buttons and the navy region header no longer fade in a second time (after a pick, after "All regions", and when coming back to the browser tab). |
| **Region buttons** | They show the region only. The counter under it (for example 4/4) is gone. |
| **With the opening animation** | The map comes in once, together with the title and the footer, and stays. If **Skip intro** is pressed before the map has come in, it rises in softly; pressed while it is coming in, it goes on from where it stands. |

**Where the shapes come from.** Every DEO is drawn with its own border, taken from the **"DPWH DEOs Borders"** tab of the Philippine Geographic Database sheet (197 DEOs, about 179,000 points, made lighter for the web: about 24,000 points, 270 KB). BARMM and Sulu have no office in the portal's list, so they are the lightest grey and cannot be picked; their outline comes from PSA/NAMRIA boundaries (PSGC 3Q 2026) as published in `philippines-json-maps` (c) James Faeldon, MIT License.

*Since 25 December 2026 the file is made from the data of the "DPWH DEO jurisdiction map" artifact instead: each DEO's area is its cities and municipalities merged, and BARMM and Sulu are theirs merged. The 197 areas are the same ones (see the section of 25 December at the top).*

**Good to know**

- **Cavite 5th DEO** has no area yet: no border in that tab, and no city or municipality under it in the jurisdiction map's data. When it is chosen the map goes to Region IV-A and names the office, but no area is coloured. Once it has one, `ph-deo-map.json` has to be made again.
- `ph-deo-map.json` is made ahead (from the sheet until 22 December 2026, from the jurisdiction map's data since 25 December 2026); it is not read live. If borders, jurisdictions or office names change, the file must be made again and uploaded beside `index.html`.
- The map is left out on phones and narrow windows (the card stays in the middle and the file is not even downloaded), and in the Simple view. If the file cannot be read the sign-in page works as before, without a map.
- The blurred shadows are drawn only when the map is at rest, and a slow computer draws the moving map with fewer pixels, so the glide stays smooth everywhere.
- While the map is zoomed in, only the regions in view are drawn. On a very fast screen (144 Hz, 165 Hz) the map is drawn on every other refresh, so the card's glide and the map's glide do not hold each other up.
- An office in the middle of the land (Baguio City, Cebu City, the Metro Manila offices) is shown in a soft oval of land that melts away around it, like a spotlight, so it is not framed by a grey block.
- Nothing on the sign-in page moves while nothing is happening. The ring around the Central Office pin moves only while a central office is chosen (in the first version it kept running unseen). The note in commit `1791eb8` that this ring slowed the opening animation was not confirmed: measured again several times, the opening animation runs at the same pace with the map, without it, and with or without the ring.
- Two faults of the first version with the opening animation were corrected the same day: the map blinked out and came in a second time at the moment the animation ended, and when the map's shapes arrived a moment later than the page, the animation's dots drew the card in the middle of the screen while the real card stood at the left. The animation now measures the card again once the map has taken its place.

## What is new on 22 December 2026: photos beside their map

Only `index.html` changed. Nothing changes in Apps Script.

| New | What it does |
|---|---|
| **A waterway's page** | The Field photos take the left 70% and the map the right 30%. The map stays in view while the photos scroll by. Volume entries sit under the map and scroll inside their card. On a narrow window or a phone the map comes first and the photos under it, as before. |
| **Where a photo was taken** | Pointing at a photo drops a red pin on the map and the line under the map's title gives its date and time. A photo's dot on the map names its date; a click on the dot brings that photo into view. |
| **Show earlier days** | One click opens every day that is left (it used to open ten days at a time). The same on a site's page. |
| **By date / One gallery** | Beside "Field photos". By date keeps the photos under their day. One gallery shows them all, latest first, with no date headings. The choice is remembered on the device. |
| **Waterways** | The list takes the left half and the map of the region the right half. Each waterway is a line in the colour of its status with a dot on it. Pointing at a row rings its line; pointing at a line marks its row; a click opens the waterway. Searching or filtering fades the others and the map closes in on what is left. The line between list and map can be dragged. |
| **Photo Uploading** | The same two columns: photos on the left 70%, the map and "Already uploaded" on the right 30%. The key to the pins is under the map. |
| **Daily photos** | The map takes 30% of the width by itself (it was capped at 500 px). A width set by dragging is kept. |
| **Keyboard on a phone** | Once the 4th digit of a right PIN is in (or a right password), the keyboard closes by itself, so the portal is seen whole as it comes in. A wrong PIN keeps the keyboard and the first box is ready again. The "Set your own password?" question that follows does not bring the keyboard back; tapping a box does. |

---

## What is new on 3 December 2026: Daily photos and the header

Only `index.html` changed. The version number stays 1.2.0 and nothing changes in Apps Script.

| New | What it does |
|---|---|
| **White header** | A white, shadowed header runs across the top of every page: the DPWH, Bagong Pilipinas and Oplan Kontra Baha logos, "OPLAN KONTRA BAHA" and "Department of Public Works and Highways". The logos are inside the page, so they need no other file. |
| **Daily photos comes first** | For administrators, Daily photos is the first item in the menu, above Home, and the page the portal opens on. Offices have no Daily photos page and still open on Home. |
| **More room for photos** | Title, the four counts, Pictures / List and the PDF button share one slim bar. The dates are one row under it. The pictures follow, laid out as a collage. |
| **Date on each picture** | The photo's own date as `mm/dd/yyyy`, without the word "Taken". It is 1/8 of the picture's width and under 1/16 of its height. |
| **PDF report** | The **PDF** button downloads a report for **this day, this week or this month**. |
| **No reloading** | Leaving Daily photos and coming back puts the same page back, pictures included. |

Details are in **Daily photos** below.

---

## What is new in version 1.2

| New | What it does |
|---|---|
| **Requests from the Registration Portal** | Regions still send new waterways through the Registration Portal (`oplankontrabaha.github.io/registration`). Those requests wait in that portal's own list. **Admin console ▸ Waterway requests** (since 23 December 2026 its own tab, **Registration**) now shows that list under "From the Registration Portal", with the map, the duplicate check, and **Approve** and **Reject**. |
| **One decision, one place** | The decision is made by the Registration Portal's own server, the one behind its approval page. So the receipts, the rules and the copy into the SSOT are the same, and a request decided in one place is gone from the other. |
| **Linked once** | An administrator types the Secretariat passcode of the approval page one time. After that every administrator of this portal sees the list. |

Details are in **Requests from the Registration Portal** below.

---

## What is new in version 1.1

| New | What it does |
|---|---|
| **Simple view** | A plain grey screen with tables and small buttons, like a desktop program. Anyone can switch it on with the **Simple view** button (top bar, sign-in page, Account, or More on a phone). The device remembers the choice. Nothing else changes. |
| **Administrator offices** | **Bureau of Equipment** and **OKB Task Force** are now offices in the sign-in list. Their accounts are administrators. |
| **Nationwide accomplishments** | Administrators get a table of every region: target, accomplished, share of target, average progress, completed, photos. Click a region to open it. |
| **Targets** | A page to type the target volume of each waterway. It writes to `planned_volume_office` on the plan tab. |
| **Corrections and deletes** | On a waterway page, an administrator can correct or delete a wrong volume entry, and delete a wrong photo. A reason is required and a copy of what was deleted is kept. |
| **Daily photos** | Every photo uploaded on a chosen day, for all regions or one region. |
| **Works with weak signal** | A submission is saved on the device first and sent by itself. If the signal drops it waits and tries again. A report or photo sent twice is saved once. |
| **Plan tab check** | The Targets page lists plan-tab rows whose name matches no waterway, and names listed twice. |

---

## The files (all flat, no folders)

| File | What it is |
|---|---|
| `Config.gs` | Settings. **The only file you normally edit.** |
| `Code.gs` | The doors in and out (page, API, `setup()`) and shared helpers |
| `Auth.gs` | Office accounts, e-mailed sign-in codes, registration with memorandum |
| `OfficePw.gs` | **New in 1.4.** Office + password sign-in while the e-mailed code is off, and the switch between the two |
| `Data.gs` | Reads offices and places (PGD), waterways, volumes and photos (SSOT) |
| `Submit.gs` | Output & Sketch, photos, waterway requests |
| `Admin.gs` | Approvals, and copying approved waterways into the SSOT |
| `Manage.gs` | Targets, corrections and deletes, daily photos |
| `RegPortal.gs` | **New in 1.2.** The link to the Registration Portal's waiting list. Its three settings are at the top of the file |
| `History.gs` | **New in 1.7.** The registration history of a waterway (when, who applied, who approved) and the count of waiting requests. It only reads. Its settings are at the top of the file |
| `index.html` | The whole app page. It works on Apps Script and on GitHub Pages |
| `appsscript.json` | Project settings: Manila time, web app access |
| `sw.js` | **Optional, GitHub Pages only.** Lets the page open with no signal. Not used inside Apps Script |
| `ph-deo-map.json` | **New on 22 December 2026, GitHub Pages only; built again on 25 December 2026.** The shapes of the sign-in page's map: every DEO's area, the lines between its cities and municipalities and their names, made from the data of the "DPWH DEO jurisdiction map" artifact (until 22 December: from the "DPWH DEOs Borders" tab of the Philippine Geographic Database, without the municipalities). It sits beside `index.html`. Without it the sign-in page simply has no map |
| `START-HERE.html` | **In the setup kit.** The setup steps with a Copy button for each file. A helper only: it is not pasted into Apps Script and not uploaded to GitHub |

---

## Set it up in a blank Apps Script project

The same steps are in **`START-HERE.html`**, with a Copy button for each file and a small form that writes your details into `Config.gs`. Open it in a browser and follow it, or use the list below.

1. Go to **script.google.com**, choose **New project**, and name it **OKB Portal**.
2. Replace the content of the default `Code.gs` with this `Code.gs`.
3. Click **＋ ▸ Script** seven times. Name the new files `Config`, `Auth`, `Data`, `Submit`, `Admin`, `Manage` and `RegPortal`, then paste each file's content.
4. Click **＋ ▸ HTML**, name it **`index`**, and paste `index.html`.
5. Go to **Project Settings ⚙** and set the time zone to **(GMT+08:00) Manila**. You can also tick **Show "appsscript.json"** and paste the file.
6. In **`Config.gs`**:
   - Add your own official e-mail to `ADMIN_EMAILS` and `NOTIFY_EMAILS`.
   - Paste your Photo Desk's Drive folder ID into `PHOTO_FOLDER_ID`. You'll find it in the Photo Desk's Code.gs. If you leave it blank, a new "OKB Portal — Photos" folder is made.
   - Check `MEMO_ADDRESSEE` and `MEMO_ADDRESSEE_TITLE`.
   - Optional: in `CENTRAL_OFFICES`, put e-mails inside `emails: []` for people who should sign in as administrators right away (see below).
7. Choose **`setup`** in the function list, click **Run**, and allow the permissions. Then open **Execution log**. It creates:
   - the **"OKB Portal — Accounts & Requests"** sheet, with the tabs Accounts, Waterway Requests, Request Coordinates, Activity and Deleted Items
   - the private **"OKB Portal — Memoranda"** folder

   It also checks that the SSOT, the photo list and the PGD can be opened, and counts the offices in the PGD.
8. Go to **Deploy ▸ New deployment ▸ Web app**, set **Execute as: Me** and **Who has access: Anyone**, and click **Deploy**. Copy the `/exec` link.
9. Open the link, choose **Secretariat · sign in by e-mail**, and enter your admin e-mail. The 6-digit code arrives by e-mail.

### Already pasted version 1.1?

1. Replace the content of `Code`, `Admin` and `index` with the new files.
2. Add one new script file named **`RegPortal`** and paste `RegPortal.gs`.
3. `Config.gs`: keep yours. Only one line is new, and it is optional: change `APP_VERSION` from `1.1.0` to `1.2.0`.
4. Save. Choose **`checkRegistrationPortal`** in the function list, click **Run**, and allow the new permission. It lets the portal reach the Registration Portal. The Execution log should say **OK**. Do this **before** step 5: a new version that was never allowed can make the whole portal ask for authorization.
5. **Redeploy New Version.**
6. If the page is on GitHub Pages, upload the new `index.html` there too, with your `API_URL` line kept.
7. In the portal: **Registration** (in the left menu; it was Admin console ▸ Waterway requests until 23 December 2026), type the Secretariat passcode of the approval page, click **Link**.

### Already pasted version 1.0?

1. Replace the content of `Code`, `Auth`, `Data`, `Submit`, `Admin` and `index` with the new files.
2. Add two new script files named **`Manage`** and **`RegPortal`**, and paste `Manage.gs` and `RegPortal.gs`.
3. `Config.gs`: either paste the new file and redo your own edits, or keep yours and add the `CENTRAL_OFFICES` block from the new file. Without that block, Bureau of Equipment and OKB Task Force do not appear.
4. Run **`checkRegistrationPortal`** once and allow the new permission, before the next step.
5. **Deploy ▸ Manage deployments ▸ ✏️ Edit ▸ Version: New version ▸ Deploy.**

You do not need to run `setup` again. The new "Deleted Items" tab is made the first time something is deleted.

### Which Google account should run it
- It needs to **edit** the OKB SSOT, the Photo Uploading List and the photo folder, and to **view** the Philippine Geographic Database.
- **E-mail limit:** every sign-in code and receipt is one e-mail. A Gmail account can send about **100 a day**; a Google Workspace account about **1,500**. With many offices, deploy from a Workspace account, or set `EMAIL_RECEIPTS: false` so only sign-in codes are sent. Receipts stop when 20 e-mails are left for the day (`MAIL_RESERVE_FOR_CODES`), so sign-in codes can still go out.

### After changing any file
**Deploy ▸ Manage deployments ▸ ✏️ Edit ▸ Version: New version ▸ Deploy.** This keeps the same `/exec` link. Saving alone does not update the live app.

---

## Who can do what

| | RO / DEO | Administrator |
|---|---|---|
| See waterways | Its own region, and those on its border | Every region, plus the table by region |
| Output & Sketch, Photo Desk, Register Waterway | Yes | Yes |
| Enter or change targets | No | Yes |
| Correct or delete a volume entry | No | Yes, with a reason |
| Delete a photo | No | Yes, with a reason |
| Daily photos and its PDF report | Its own region (server 1.8.0 and later) | Yes, every region |
| Send for a waterway under another DEO | Of its region: yes. Of another region: refused by the server, unless the line also lies in its own region | Yes |
| Approve offices and waterway requests | No | Yes |
| See and decide on requests waiting in the Registration Portal | No | Yes |

Administrators are: e-mails in `ADMIN_EMAILS` (the Secretariat), and accounts of the offices in `CENTRAL_OFFICES`.

---

## How offices get in

**Since version 1.4 the e-mailed code is switched off.** Offices sign in with their office and a password. The e-mail is still registered (notices go there); checking it with a code comes back later.

1. **Register office**: choose the region and then the Regional Office or DEO, from the PGD's "DPWH DEOs" tab.
2. Type the **official @dpwh.gov.ph e-mail** and **create a password** (at least 4 characters; letters are not required, so a 4-digit PIN is enough).
3. Enter the focal person, designation and mobile number.
4. Attach the **scanned memorandum** to the Task Force Commander that names that e-mail (PDF, JPG or PNG, up to 10 MB). A sample text is in the app.
5. An administrator opens the memo in **Admin console ▸ Registrations** and approves or rejects it. The office gets an e-mail either way.
6. **Sign in**: choose the region, then the office, then type the password. The device stays signed in for 7 days and opens at that office next time.

- **Changing the password:** Account ▸ Sign-in password (the current password is asked first). The other devices of that office are signed out.
- **Forgotten password:** an administrator sets a new one in **Admin console ▸ Registrations ▸ New password** and passes it on. The portal never e-mails a password. The password of an administrator account can be set by the Secretariat only.
- **An account approved before version 1.4** has no password: it shows "No password yet" in Registrations until one is set there.
- Five wrong passwords in a row lock that office for 15 minutes.
- Only a scrambled check of each password is kept (in the script's own settings). The Accounts tab shows **when** a password was set ("Password Set"), never the password.
- **To switch the e-mailed code back on:** in the Apps Script project, Project Settings ▸ Script Properties, add `OKB_EMAIL_CODES` with the value `on`. No new version is needed; remove it to go back to passwords.
- One approved e-mail per RO or DEO. A newer approved memorandum replaces the older account.
- Regional Offices and DEOs see **every waterway of their region**, and the ones registered next door whose line also lies in their region. Each submission is saved under the office that sent it.

### Bureau of Equipment and OKB Task Force

- On the sign-in page, choose **Central offices (administrators)** in the region list.
- They register the same way: official e-mail and a password of their own, then the scanned memorandum. An administrator approves them.
- They sign in with the office, **their own e-mail and their own password**.
- **Several people** can each have their own account in the same central office.
- To let someone in without registering, put the e-mail in `Config.gs`:

  ```js
  { id: 'CO-BUREAU-OF-EQUIPMENT', name: 'Bureau of Equipment', short: 'Bureau of Equipment', emails: ['name@dpwh.gov.ph'] }
  ```

  Remove the e-mail and deploy a new version to end that access.
- Keep each `id` as it is once people have registered. Their accounts are filed under it.

---

## Administrator pages

### Targets
- Type a number, or a sum like `68700+70095`. A sum is kept in the sheet as a formula, the way the plan tab already does it.
- Leave the box blank to remove a target.
- A comma goes only between thousands (`68,700`). `191,56` is refused, so it cannot be read as 19,156.
- Nothing changes in the SSOT until you press **Review and save**. You see the old and the new value first.
- A waterway that is not on the plan tab yet is added below the last row, with the formulas of the rows above it.
- **The plan tab decides the target of a waterway it lists.** For a waterway the plan tab does not list, the target written beside its last log entry is used.

### Plan tab check
On the Targets page for **All regions**, a yellow note appears when:
- a row of the plan tab matches no waterway in `SitevsWaterway`. Its figures are not in the portal's totals. Usually the name is spelled differently on the two tabs. Make the two names the same and the row joins its waterway.
- a name is listed twice on the plan tab. The first row is used.

A plan-tab name that is the waterway's name followed by its site, like `RIZAL CREEK, ILOILO CITY` for `RIZAL CREEK` in ILOILO CITY, is matched by itself.

### Corrections and deletes
- Open a waterway. Each volume entry has **Correct** and **Delete**.
- A reason is required. The totals of the later entries and `accomplished_volume` on the plan tab are worked out again.
- The office that sent the entry gets an e-mail.
- A deleted entry or photo is copied to the **Deleted Items** tab of the "OKB Portal — Accounts & Requests" sheet first. A deleted photo's file goes to the Drive trash, where it stays for 30 days.

### Daily photos
- Photos are grouped by the day they were **taken** (Manila time). A photo with no date of its own stays on the day it was uploaded.
- The page opens on today. While today has no photos yet, it opens on the latest day that has (yesterday, as a rule) and a line above the pictures says so. A day chosen by hand is shown as chosen.
- The top bar holds the title, the four counts (photos, waterways, regions, offices), **Pictures / List** and **PDF**.
- The strip shows the last 14 days and how many photos each day has (7 days on a phone or in a narrow window). The arrows beside it go to the earlier or later day that has photos.
- Each waterway is its own card: the name as a section heading with its region, place, number of photos and office, then its photos as a collage. The layouts take turns, so rows do not look the same. On a computer each card takes 80% of the page width, with 10% left and right; on a phone or tablet it takes the full width. There is a clear gap between waterways.
- The small tag on a picture is the **photo's own date**, as `mm/dd/yyyy`. A photo with no date has no tag. Pointing at a picture also gives the time it was uploaded.
- Open a photo to see its details or delete it.
- **PDF report.** Choose **This day**, **This week** (Monday to Sunday, up to today) or **This month**. The report has the counts, a table by waterway, photos-per-day bars for a week or month, and the photos with their dates. It follows the region filter. A day shows every photo; a week shows up to 12 photos of each waterway for each day and a month up to 6, and the report says so; the counts are always complete. File names: `OKB-Photo-Report_2026-12-03.pdf`, `OKB-Photo-Report_Week_2026-11-30_to_2026-12-03.pdf`, `OKB-Photo-Report_2026-12.pdf`, with the region added at the end when one is chosen.
- The PDF is made in the browser. If the browser is not allowed to copy the pictures into a file, the print window opens with the same report, and "Save as PDF" there gives the file.
- **Kept, not reloaded.** While another page of the portal is open, the Daily photos page is kept whole and put back as it was. After 20 seconds it asks the server quietly and redraws only when something changed. After the portal is closed and opened again, the list shows from the copy saved on the device. **Refresh**, and deleting a photo, fetch everything fresh.

### Requests from the Registration Portal

Regions that still use the Registration Portal send their requests to **that portal's own list**. This portal keeps its own, separate list ("Waterway Requests" in the Accounts & Requests sheet). The two lists only meet in the SSOT, when a request is approved.

So that nothing is missed, **Registration ▸ Waiting** (its own tab in the left menu since 23 December 2026; before that a tab of the Admin console) shows both:

- **Sent through this portal**: this portal's own list, as before.
- **From the Registration Portal**: what waits in the Registration Portal right now.

**Linking (once).** In "From the Registration Portal", type the **Secretariat passcode** of the approval page (`oplankontrabaha.github.io/registrationapprovals`) and click **Link**. The passcode is kept in this project's Script Properties, never in the page or on the device. After that every administrator sees the list. **Unlink** at the bottom of the list removes the passcode.

**Reviewing.** Each card shows the name, region, site, type, length, who sent it, how long it has waited, and the duplicate check. **Review on the map** opens the line. A line already in the main file that it overlaps is drawn as a blue band under it.

**Deciding.** **Approve**, **Reject**, or approve under a corrected name (new registrations only). Remarks are optional, as on the approval page. The decision is passed to the Registration Portal's server and saved there, so:

- the receipts go out the same way, and an approved line is copied into the SSOT by the same bridge;
- a request decided here disappears from the approval page too, and the other way round;
- a request someone else decided a moment ago is reported as "already decided" and is not decided twice.

Each decision made from here is also written to this portal's **Activity** tab, with the administrator's e-mail.

**Good to know.**

- The first load can take up to a minute: the Registration Portal checks every request for duplicates before it answers. This portal's own list does not wait for it.
- The count beside "Registration" in the menu and the "Waterway requests" figure of the Admin console include these requests. The count beside "Admin console" is for office registrations only.
- If the passcode is changed (`OKB_QUEUE_NEW_PASSCODE` in the Registration Portal's project), the list asks for the new one. The old one is not tried again.
- If the Registration Portal's web app gets a new `/exec` link, put it in `API_URL` at the top of `RegPortal.gs`. `ENABLED: false` there hides the list.
- Only requests that are still **waiting** are shown. Approved and rejected ones stay on the approval page.

---

## Weak or no signal

- When an office presses Submit, the work is **saved on the device first**. The window says **"Saved on this device"** and shows a turning circle.
- The page sends it to the SSOT by itself. When the SSOT has it, the window changes to **"Saved in the SSOT"** with a green tick.
- With no signal, it waits in the **Outbox** (Account page, or the chip in the top bar) and is sent when the signal is back. If the page was closed, it is sent the next time the portal is opened on that device.
- Every report and every photo carries its own ID, so one that is sent twice is saved **once**, even when the second try comes the next day.
- The dashboard, waterway list and map open from the copy kept on the device, then update when new figures arrive.
- **Limits:** unsent work lives in that browser on that device. Clearing the browser's data, or using a private window, loses it. Sending continues only while the portal is open.

---

## What it writes (same format as your current tools)

| Action | Where |
|---|---|
| Cleaned stretches | SSOT `WaterwayVsCoordinates` (Cleaned YES/NO and Date Cleaned) and one row per changed point in `CleanedChangeLog` |
| Volume | SSOT `Accomplishment Log` ("UPDATE TO" / "UPDATE BY"), plus `accomplished_volume` on `WaterwayVsAccomplishment` when the waterway is listed there. A new **`submitted_by_office`** column is added at the end of the log; it can be turned off with `ADD_OFFICE_COLUMN` |
| Photos | Your photo folder (shared by link, as before) and the **Photo Uploading List**, using the same columns and 5-digit Submission IDs |
| Target | `planned_volume_office` on `WaterwayVsAccomplishment` |
| Corrected or deleted entry | The row in `Accomplishment Log`, the totals of the later rows, and `accomplished_volume` on the plan tab |
| Deleted photo | Its row in the Photo Uploading List is removed and the file goes to the Drive trash |
| Approved new waterway | SSOT `SitevsWaterway`, `SiteVsRegion` (new site), `WaterwayVsCoordinates` (every 20 m, Cleaned = NO) and `WaterwayVsCity` |
| Approved extension | New segment numbers in `WaterwayVsCoordinates`, a `WaterwayExtensions` row, and Extensions / Last Extended on `SitevsWaterway` |

After each of these, `DATA_VERSION` goes up so your other OKB tools reload. Every administrator action is written to the **Activity** tab.

---

## Moving the page to GitHub Pages later

1. In `index.html`, set `API_URL: ''` (near the top of the script) to your `/exec` link.
2. Upload `index.html`, `sw.js` and this `README.md` to the repository's main folder, without any `.gs` files. Then set **Settings ▸ Pages ▸ main / (root)**.
3. In `Config.gs`, set `APP_URL` to the GitHub Pages link so e-mails point there. Then deploy a new version.

`sw.js` works only on GitHub Pages. With it, the page itself can open with no signal. Inside Apps Script the page still needs a signal to open, but an open page keeps working and sends later.

---

## Good to know

- After editing the SSOT or PGD by hand, run **`clearCaches`** once so the app reloads them right away.
- An office's ID comes from its name in the PGD "DPWH DEOs" tab. If you rename an office there, update its **Office ID** in the Accounts tab too.
- The 24/7 Flood Report is a link (`LINKS.floodReport`) until it is merged into the app.
- A sketch keeps "cleaned" per point, like the Sketcher. One stretch left unmarked between two cleaned stretches cannot be kept, so the page draws it dashed and says so before you submit.
- A number typed with a comma for the decimal point in a sheet, like `191,56`, is read as 191.56.
- Average progress counts a waterway that is past its target as 100%.
