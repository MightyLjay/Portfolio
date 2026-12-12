# Portfolio and résumé

A one-page hiring site that is also the résumé. Everything lives in one file, `index.html` (about 125 KB), with HTML, CSS and JavaScript inline, plus the three typefaces in `fonts/`. There is no build step and no framework, and the page makes no requests to other sites unless a visitor opens a project demo.

The page is styled like the front of a Manila jeepney, the "Route board". Your name is painted on a navy signboard, the projects are stops on a route placard in the windshield, and each project opens on a signboard of its own. Until 11 December 2026 it was a mid-century paperback series; section 18 describes the change.

**Status (11 December 2026):** the Route board redesign is built and checked (section 18). Project No. 1 is [Docket](https://github.com/MightyLjay/Docket), an offline-first kanban board built for this portfolio, and project No. 2 is [Project Barangay](https://github.com/MightyLjay/Project-Barangay), a disaster-response app for Philippine barangays, and project No. 3 is [FrictionLens](https://github.com/MightyLjay/FrictionLens), where AI personas test a website in a real browser. Project No. 4 is HITTRACK, the gym management system from your Experience section, built in a capstone team (on screen only; it has no links yet). Your details from your résumé are in. Three placeholders are left in `[square brackets]` (see "Before publishing"). The repository is public and the site is live at <https://mightyljay.github.io/Portfolio/> through GitHub Pages, from `main`.

![Proof mode on the About section](proof-mode-preview.png)

---

## Files

| File | What it is | Commit it? |
|---|---|---|
| `index.html` | The whole site | Yes |
| `README.md` | This file: what was built and what is left | Yes |
| `fonts/` | The self-hosted Cabin and Source Serif 4 files (variable woff2) and Alfa Slab One (woff2), each in Latin and Latin Extended, with their SIL Open Font License texts | Yes |
| `images/` | Project screenshots (WebP), named after their project, and `resume-preview.webp`, the picture of your résumé's page shown in the preview | Yes |
| `.gitignore` | Keeps this machine's Impeccable state out of the repo | Yes |
| `DESIGN.md` | The design system: colours, type, layout, components and the rules behind them | Yes |
| `PRODUCT.md` | The product brief: who the site is for and what it must do. Lines marked "(inferred)" are assumptions to confirm | Yes |
| `.impeccable/config.json` | Design-checker settings, including four recorded exceptions (see "Known limitations") | Yes |
| `.impeccable/design.json` | Machine-readable copy of `DESIGN.md`, generated from it | Yes |
| `.impeccable/surfaces/index-html.md` | The design direction the page was built to | Yes |
| `Lowell-Jaystyn-Ang-Resume.pdf` | Your résumé (made in Canva), downloaded from the résumé preview | Yes |
| `404.html` | The page GitHub Pages shows for an address under `/Portfolio/` that does not exist | Yes |
| `sitemap.xml` | Lists the page for search engines; submit it in Google Search Console | Yes |
| `og-image.png` | The 1200 × 630 link-preview picture for LinkedIn, Messenger, Slack and X | Yes |
| `proof-mode-preview.png` | Screenshot used above | Optional |
| `.impeccable/config.local.json`, `.impeccable/hook.cache.json` | Local state for this machine | No. `.gitignore` already excludes them |
| `.impeccable/mocks/`, `questions/`, `review/` | Local working files | No. Each folder already ignores itself |

---

## What we built

### 1. First build (7 December 2026)

**Page order:** hero, about, experience, projects, skills, education, contact, then the colophon.

**Design.** Since 11 December 2026 the site is "The Route board": the portfolio seen as the front of a Manila jeepney (see section 18). The first design, a mid-century paperback series in one navy, is described in sections 1–17 as history only.
- A navy signboard with your name painted in yellow, and the jeepney's red, yellow and blue pinstripes.
- A windshield on the first screen: the projects are stops on a route card, and the chosen one is shown on the glass.
- Three typefaces with fixed jobs: Alfa Slab One for painted lettering, Cabin for labels and controls, Source Serif 4 for reading.
- The full system is in `DESIGN.md`.

**Features:**
- **Sticky top bar.** It highlights the section you are reading, and the links move into a drop-down menu on small screens.
- **Light and dark themes.** The page follows the system setting, and the toggle choice is remembered with no flash on load.
- **Scroll reveal.** It is subtle and only starts after the first scroll, so nothing is ever hidden at rest.
- **Present mode.** The "Present projects" button, or a link ending in `#present`, turns each project into a full-screen slide. There is a title slide, one slide per project and a contact slide. Arrow keys move between slides and Esc closes. A Full screen button appears where the browser allows it.
- **Résumé preview.** The Résumé and View résumé buttons show your résumé's page on screen, with Download PDF for `Lowell-Jaystyn-Ang-Resume.pdf` (see sections 19 and 20). Printing the page (Ctrl+P) still gives a clean two-page résumé from a dedicated print stylesheet, with link URLs printed in full.
- **Copy email.** The address copies with one click.
- **Metadata.** Open Graph and Twitter tags give link previews, and JSON-LD structured data (Person and ProfilePage) lets search engines and hiring tools read the details correctly.

**Accessibility:**
- WCAG AA contrast everywhere, and AAA for most text.
- Every control is at least 44 px tall and has a visible 3 px focus ring.
- A skip link and correct heading order.
- `prefers-reduced-motion` is respected.
- The page works without JavaScript, minus the interactive extras.

**Checks passed:**
- No horizontal scrolling or console errors at 375, 768, 1024 and 1440 px, light and dark.
- 200% zoom works at 720, 640 and 512 px wide.
- Print is 2 pages on A4 and on Letter.
- JSON-LD parses.
- The Impeccable design detector reports 0 findings.

**Fixed during checking:**
- The header overflowed at 320 px. The Menu button now drops its label below 360 px.
- The printed skills overlapped in 4 columns, so print now uses 2 columns with a left-aligned header.
- The mobile menu had a drop shadow, which breaks the no-shadows rule. It is now a flat dim behind the panel.
- The scroll reveal now runs at the specified 400 ms.
- Section spacing was tightened, project text was aligned with the other sections, and "Outcome" now comes first in each project.

### 2. Curiosity upgrade (8 December 2026)

The goal was to make an interviewer curious. The page now proves its own craft in the visitor's browser instead of claiming it.

**Proof mode.** The "Proof" button sits in the top bar. On phones and tablets it is a square icon button beside the theme toggle. A second "See the proof" button sits in the footer, and a link ending in `#proof` opens it directly. It lays a printer's proof over the live page, marked in red pencil:
- Column guides, with a ruler under the top bar naming each margin, column and gap in pixels.
- Dashed boxes with labels on headings, paragraphs and a button. Each label gives the typeface, weight, size and line height (for example "Cabin 700 · 46/48 px"), the line length in `ch` where it matters, the button's touch-target height, and the measured colour contrast with its WCAG grade. Contrast is rounded down, so it never flatters the page.
- Section spacing is hatched and labelled in pixels.
- A proof sheet, measured live in the visitor's browser:
  - screen size and grid columns
  - fonts loaded
  - how many text elements pass contrast, and the lowest ratio
  - HTML size (plus the compressed size when the server compresses it), font files, other requests and load time
  - largest paint and layout shift
  - element and script counts
  - the visitor's theme and motion settings

  It is a bottom sheet on phones and opens collapsed on smaller laptops.
- Esc or Close turns it off. An open menu or presentation takes Esc first, and focus returns to the button that opened it. Proof marks never print.

**Colophon imprint.** After the page loads, the footer adds a line written in the visitor's browser, for example: "This copy was set in your browser at 4:43 AM on December 8, 2026: one 111 KB file, loaded in 696 ms. Checked just now, all 153 text elements pass WCAG AA contrast." Every number is measured. None is typed in.

**Design system.** `DESIGN.md` gained Proof Red (`#B42318`, or `#F97066` in dark mode) and the Red Pencil Rule: red appears only while proof mode is on and never on the published page or in print.

**Fixed while writing this file:** the proof sheet's request count left out the two font files. In our tests, Chrome left fonts loaded by the Google Fonts stylesheet out of its resource timing, even when the page was served over HTTP. The sheet now counts font files from the browser's own font list.

**Checks passed:**
- All of the first build's checks again, with Proof both on and off.
- Keyboard flow, the `#proof` link, and live updates when the theme or window size changes.
- The Impeccable detector reports 0 findings.

### 3. Docket, project No. 1 (8 December 2026)

The portfolio's first project, built to show front-end engineering an interviewer can check for themselves. It lives in its own public repository, [MightyLjay/Docket](https://github.com/MightyLjay/Docket), and is served from that repository's GitHub Pages at `https://mightyljay.github.io/Docket/` once Pages is switched on there (see "Host it" below). Its [README](https://github.com/MightyLjay/Docket#readme) covers running it, how it works and the tests.

- **What it is.** A kanban board that works with no connection and no account. Changes are saved in the browser (IndexedDB), open tabs stay in step (BroadcastChannel), and after the first visit it runs offline from a service worker and can be installed as an app.
- **The hook.** An "Under the hood" panel shows what is stored, what is cached, how many tabs are open and a journal of every change, so a reviewer can watch the offline and sync behaviour instead of taking a README's word for it.
- **Design.** "The Departures Board": a black band with split-flap counters that flip when a count changes, departure yellow for action and movement, and white cards on a concrete ground. The system is in Docket's [`DESIGN.md`](https://github.com/MightyLjay/Docket/blob/main/DESIGN.md), separate from the portfolio's own design.
- **Size.** Plain HTML, CSS and JavaScript modules with no framework, build step or runtime dependencies: under 45 KB of gzipped code, and 219 KB for everything it caches, fonts and icons included.
- **Checks passed:** 23 unit tests (`npm test`), 104 functional and 9 touch checks in Chromium, and an axe-core audit of 20 states with 0 violations (`npm run test:browser`). Separate checks during the build swept every width from 1440 down to 320 px in both themes, and covered reduced motion, focus rings and keyboard order.
- **Portfolio entry.** Project No. 1 now has Docket's one-liner, outcome, stack, hardest part, and live and source links. "My role" is still a placeholder for you to fill in. The copy is short on purpose: the printed résumé had no spare line on US Letter, so each field keeps to the length of the placeholder it replaced.
- **Print.** Project links now print their address without `https://`, like the hero links, so each pair fits on one line. A link can set its own shorter `data-print-url`. With Docket's entry the résumé is still 2 pages on A4 and on Letter, checked with both the local and the hosted address.
- **Fixed on 9 December.** Two start-up crashes found while testing in a sandboxed preview. In a sandboxed frame without `allow-same-origin`, reading `navigator.serviceWorker` throws, which stopped Docket loading. And when the browser blocked storage, the warning message ran before its timer was declared, which stopped start-up partway. Both are fixed, and the functional suite now checks both cases.

### 4. Polish: covers and the first screen (9 December 2026)

A review of the page found three weak spots: the project covers were type only, the work did not appear until the fourth screen, and phones showed no covers at all. All three are fixed, in the same paperback look.

- **Cover art.** Docket's cover now shows its own flip-board (To do 03, Doing 01, Done 02), drawn in the series colours. The art shrinks before the cover does, so every cover stays 2:3 at every width.
- **The work on the first screen.** A shelf under the hero buttons lists the first three projects: a miniature of each cover, its number and its title, each linked to the project. It is built from the projects themselves, so there is nothing extra to edit. It fits the screen it is on. With room, it shows covers. On shorter laptop screens, it shows the titles only. Below 48rem wide or 40rem tall, it does not show at all. The hero's bottom band stays on the first screen wherever it did before.
- **Phones.** Each project now opens with a small version of its cover beside the title. The two hero buttons stack at one width. The hint beside "Present projects" no longer mentions arrow keys on touch screens.
- **Accessibility.** The masthead name link now takes its name from its text, which clears the one rule axe-core flagged ("label-content-name-mismatch").
- **Checks passed:** an axe-core audit of 14 states with 0 violations (light and dark, four screen sizes, menu, Proof and Present). The résumé still prints on 2 pages on A4 and Letter, identical to before. There are no console errors, layout shift is 0.003, and the Impeccable detector reports 0 findings.

### 5. Proof on phones (9 December 2026)

Below 64rem, Proof used to sit inside the menu. It is now a 44 px square icon button in the top bar, beside the theme toggle, so it is one tap away. From 64rem the labelled Proof button in the navigation takes over, and the menu no longer repeats it. Pressed, it turns white with the red-pencil icon, like the desktop button.

- **Checks passed:** no horizontal scrolling at 320, 360, 375, 768, 1024 and 1440 px in light and dark. The button is 44 × 44 px and turns Proof on, and Esc turns it off. axe-core reports 0 violations with Proof off and on at every width. The résumé still prints on 2 pages on A4 and Letter, and there are no console errors.
- **Trade-off:** the extra button leaves the masthead name about 55 px on a 375 px phone, so it is cut short with an ellipsis. The full name is on the hero cover directly below.

### 6. Self-hosted fonts (10 December 2026)

The page used to load Cabin and Source Serif 4 from Google Fonts. The fonts now come from `fonts/` in this repo, so the page makes no requests to other sites. Visitors' addresses are no longer sent to Google, there is one fewer connection to open, and the page keeps its typefaces offline.

- **What is included.** Four variable woff2 files, the same ones Google served: Cabin (width 75–100%, weight 400–700) and Source Serif 4 (optical size 8–60, weight 400–700), each in Latin and Latin Extended. The browser downloads Latin Extended only when the page uses one of its characters, so a visit normally downloads 2 files, about 160 KB. Italics are left out because the page sets none. If you add italic text, add the italic files too, or the browser will slant the upright ones.
- **Licence.** Both typefaces are under the SIL Open Font License, which allows this. Its text is in `fonts/OFL-Cabin.txt` and `fonts/OFL-SourceSerif4.txt`, and must stay beside the fonts.
- **No preload.** A `crossorigin` font preload fails when `index.html` is opened straight from disk. The stylesheet is inline, so the browser finds the fonts at once without one.
- **Checks passed:** the fonts load with no console errors and no outside requests, both from disk and over HTTP. The proof sheet reads "Cabin and Source Serif 4, 2 of 4 font files loaded … 0 other requests". axe-core reports 0 violations at all six widths in both themes with Proof off and on, the résumé still prints on 2 pages on A4 and Letter, and nothing scrolls sideways.

### 7. Project Barangay, project No. 2 (10 December 2026)

[Project Barangay](https://github.com/MightyLjay/Project-Barangay) replaces the second placeholder: an offline-first disaster-response app for Philippine barangays, with an SMS fallback for phones without data. It has a live demo at `https://project-barangay.pages.dev`.

- **Entry.** The one-liner, Outcome (125 API and 12 end-to-end tests, and a load test of 5,000 phones reconnecting in 60 s), My role (solo), Built with and Hardest part, the same fields as Docket. It has three links: Live demo, Try the staff side (one-click sign-in to the staff screens) and Source code. Updated the same day when photos on help requests reached the project's `main`: the test counts, and the 2G highlight now says a photo is shrunk on the phone to about 100 KB.
- **More than the other entries, on screen only.** A short description, four highlights as square navy bullets (offline-first, SMS fallback, built for 2G, privacy by design) and a muted note that the free-plan demo can take about a minute to wake up. Print and Present mode leave these out, so the résumé and the slide keep the same shape as the other projects. The staff-side link is left out of print too.
- **Plates.** Three screenshots from the project's `docs/screenshots/` on its `main` branch: the staff dashboard, then the resident home screen and a help request saved offline on a phone. They are set side by side at one height (each image's flex-grow is its width-to-height ratio), with a hairline border and one caption. When the column is narrower than 30rem (a container query), the dashboard goes full width with the two phones in a row under it. They are WebP, sized for their largest display at 2x (dashboard 960 px wide, phones 541 px), 152 KB together, lazy-loaded and with `width` and `height` set so nothing shifts as they load. Each has alt text. Retaken the same day after Project Barangay's interface redesign ("Typhoon Bulletin") reached its `main`; the numbers in the entry were updated with them.
- **Cover art.** A text message sent with no data: one signal bar of four, "NO DATA", an outgoing navy message "TULONG" (Tagalog for "help", one of the app's SMS commands) and an outlined reply, "RECEIVED". It uses the series colours only, and the lit bar and outlines switch to pale blue in dark mode.
- **Print.** The printed entry has the one-liner, the four facts and two links, the same as the other projects. Its "Built with" list is longer than Docket's, so the entry takes about 9 lines against Docket's 6. The résumé still prints on 2 pages on A4 and Letter with today's placeholders. Check again once your real experience is in.
- **Checks passed:** no horizontal scrolling at 320, 360, 375, 768, 1024 and 1440 px in light and dark, all three images load at every width, there are no console errors, Present mode shows the project as slide 3 of 5 with its three links, and the hero shelf lists it as No. 2.
- **Not checked this time:** axe-core and the Impeccable detector were not run, because neither is installed in this repo.

### 8. Docket live on the page, and ready to host (10 December 2026)

- **Docket's entry is up to date.** Outcome now counts 245 automated checks (35 unit, 210 in the browser), Built with names WebRTC, Hardest part is syncing devices with no server, and My role reads "Solo: design, build and tests." Each line stays about the length of the one it replaced.
- **Try it on this page.** Under Docket's links, a "Try it on this page" button opens the live board in a frame below it, full column width, with a 1px hairline and square corners like the plates. Nothing loads until the button is pressed, so the page still makes no outside requests on load. Close the board removes the frame, so nothing keeps running. The frame is a `.demo` block: `data-demo` holds the address and `data-demo-title` the frame's accessible name, so any project can have one. Print, Present mode and the page without script leave it out. Docket shows its columns side by side when the frame is wider than 720 px (about 1440 px windows), and its phone layout below that.
- **Ready to host.** The canonical link, `og:url`, `og:image` and JSON-LD ids now use `https://mightyljay.github.io/Portfolio/`, the GitHub links use `MightyLjay`, and an empty `.nojekyll` makes Pages serve the files as they are. The LinkedIn handle and email stay placeholders.
- **Checks passed:** no outside requests on load, the live board renders in the frame and only talks to `mightyljay.github.io`, closing removes it, no console errors, Present mode has no demo, axe-core reports 0 violations at 320, 375, 768, 1024 and 1440 px in light and dark with the board closed and open, nothing scrolls sideways, and the résumé still prints on 2 pages on A4 and Letter.

### 9. FrictionLens, project No. 3 (10 December 2026)

[FrictionLens](https://github.com/MightyLjay/FrictionLens) replaces the third placeholder: AI personas (a 72-year-old with low vision, a keyboard-only user, someone on a budget phone over slow 3G and others) test a website in a real browser and show where customers get stuck.

- **Entry.** The same fields as the other projects. Outcome counts what has been checked: its automatic checks catch 7 of the 8 flaws planted in its demo shop (the eighth, a hidden mobile search, needs the AI model), and 124 automated tests pass. It has no user numbers because it is not hosted yet.
- **On screen only,** like Project Barangay: a short description, four highlights and a muted note that it is not hosted yet. Its only link is Source code.
- **Cover art.** Its confusion-by-step chart: "CONFUSION" over seven outlined bars, with one tall navy bar where the persona got stuck. Series colours only; the outlines switch to pale blue in dark mode.
- **Print.** The first draft pushed the résumé to 3 pages on Letter, so the printed facts are short: Built with names five tools, and My role matches Docket's. It prints on 2 pages on A4 and Letter again.
- **Checks passed:** axe-core reports 0 violations in light and dark, nothing scrolls sideways at 320, 375 and 800 px, there are no console errors, the hero shelf lists it as No. 3, and Present mode shows it as slide 4 of 5.
- **Later:** plates and a "Live site" link once FrictionLens is hosted.

### 10. Your details from your résumé (10 December 2026)

Every placeholder the résumé could answer is now filled in.

- **Identity:** Lowell Jaystyn Ang, web and mobile application developer, Manila, Philippines, graduating in 2027. The initials mark is now "LJA" on the page and in the browser-tab icon. The page title, link-preview tags and JSON-LD match.
- **Hero and About:** the pitch and About text come from the résumé's summary. The About facts are Studying, Recent work, Focus and Certified.
- **Experience:** one entry, HITTRACK: Boxing Gym Management System for Wild Bout Boxing Gym, with the résumé's six bullets lightly tightened. The dates are still a placeholder.
- **Skills:** each skill now shows where it was used (a project or course) instead of a self-rated level. The groups are Languages, Frameworks, Data and APIs, and Practice. The résumé's professional skills, plus Microsoft Office and Google Workspace, are in the note under the groups.
- **Education:** the BSIT degree at FEU Institute of Technology (2022 – 2027), the three Certiport IT Specialist certifications as one entry, PMI Project Management, and the four completed courses. The résumé gives no years for the certifications or courses, so those entries have no date. To add a year later, put `<p class="entry__dates">2025</p>` under the entry's title.
- **Kept off the page:** your street address and phone number. Anything on the page, or in its source, is public once it is hosted. The phone line is still commented out in the Contact section.
- **Print.** Two things changed so the résumé stays on 2 pages:
  - Entries in print never had their own column layout, so titles were squeezed into the 24 mm date column. The placeholders were short enough to hide this. Print now places dates in the margin and everything else beside them.
  - The printed résumé leaves out what it already prints elsewhere: the About facts, the second About paragraph and the professional-skills note. It also leaves out the completed courses, which did not fit on US Letter. All of these still show on screen.
- **Checks passed:** 2 pages on A4 and Letter, axe-core 0 violations at 320–1440 px in light and dark with Proof off and on, nothing scrolls sideways, no console errors, and the JSON-LD parses.

### 11. Link-preview picture (10 December 2026)

Shared links now show a picture. `og-image.png` is a 1200 × 630 card in the series style, and the Open Graph and X tags already pointed to it.

- **What it shows.** A navy band with the LJA mark and "Portfolio and résumé". Below it, your name, role, a navy rule and "IT student at FEU Institute of Technology", beside the three project covers, No. 1 to No. 3. A closing band reads "Manila, Philippines · Graduating in 2027" and the site's address.
- **How it was made.** It was rendered in a browser from the page's own stylesheet, fonts and cover markup, so the colours, type and covers match the site exactly. It is 64 KB.
- **Keep it current.** If your name, role or the first three projects change, the picture needs rendering again. Link previews are cached, so LinkedIn may show the old picture until you refresh it in its Post Inspector.
- **Checks passed:** exactly 1200 × 630 px. Nothing important sits within 15 px of the top or bottom edge, so X's slightly narrower crop loses nothing.

### 12. FrictionLens plates and a recorded demo (10 December 2026)

FrictionLens now shows the work the way Project Barangay does: plates under its one-liner and a demo link.

- **Plates.** Three screenshots of FrictionLens testing its demo shop: a replay in the dashboard at the moment Jordan, a first-time visitor, meets a surprise $7.99 fee at the review step; then, on a phone, the report's scores and results matrix, and the finding that fee became. They use the same sizes as Barangay's (960 × 825 and 541 × 1101 WebP, 153 KB together), so they line up at one height. Each has alt text.
- **Recorded demo.** FrictionLens needs a server with a browser and about 2 GB of memory, which no free host gives without a card, so the "Recorded demo" link opens a saved copy of one real test on GitHub Pages: <https://mightyljay.github.io/FrictionLens/>. It shows all 18 runs (6 personas × 3 journeys) with their replays and the full report. The note under the links says it is a saved copy. FrictionLens's DEPLOY.md ("Recorded demo") says how to record and publish a new one.
- **Outcome** now says 132 automated tests.
- **Checks passed:** axe-core reports 0 violations in light and dark; nothing scrolls sideways at 320, 375 and 1280 px; the three plates share one height at 1280 px, and at 375 px the replay spans the row with the phones two across; no console errors; the résumé still prints on 2 pages on A4 and Letter.

### 13. Docket shown like Project Barangay (10 December 2026)

Docket's entry now has the same parts as Project Barangay's, and its screenshots show the interface after a design critique and fixes in Docket itself (its repository, commit `243dcb6`).

- **Plates.** Three screenshots in `images/`: the board on a laptop with Under the hood open on its journal (`docket-board.webp`), then a phone: the board with its column switcher (`docket-phone.webp`), and the time bar stepped back to step 2 of 5 (`docket-time-travel-phone.webp`). Each was taken in Chromium at 2x from a real session (one card moved, two added, one finished), then scaled and encoded as WebP in the browser to the plate sizes Project Barangay uses: 960 × 825 for the wide shot and 541 × 1101 for phones, so the existing plate layout sets them at one height with no CSS change. 111 KB together, lazy-loaded, with alt text and one caption.
- **About and highlights.** A short description (every change is an operation in a log, and the board is what the log adds up to), then four highlights as square navy bullets: time travel, device sync with no server, flow insights, and keyboard and touch drag and drop with 0 axe violations. Print and Present mode leave them out, as they do for Project Barangay.
- **Outcome.** Now 262 automated checks (37 unit, 225 in the browser), after the new checks that came with two rounds of design fixes in Docket. The plates were retaken after the second round. The "Try it on this page" board is unchanged and still loads only when asked.
- **Retake the plates** if Docket's look changes. The script that made them drives the live board, so a new set takes a minute.

### 14. HITTRACK, project No. 4 (10 December 2026)

HITTRACK, the gym management system for Wild Bout Boxing Gym that you built in a capstone team, is now a project as well as the Experience entry. It is No. 4, after the three solo projects. Experience already shows it above Projects, so the hero shelf, the other covers and `og-image.png` stay as they were.

- **Entry.** The same fields as the other projects. Outcome: deployed and tested with the gym, with the issues from its QA round fixed. My role: the web app's admin, coach and member portals and their Firestore data, in a capstone team. Built with: React 19, Vite, Firebase Auth and Firestore and Vercel, plus Expo and TensorFlow Lite for the phone app. Hardest part: three parts of the system each saved a member's level, so one function now decides it. Every fact was checked in the code of the two apps (from `HITTRACK-Web.zip` and `HITTRACK-App-main.zip`), and the wording does not repeat the Experience bullets.
- **On screen only.** A short description, four highlights (the adaptive coach's seven rules, the camera training lab, classes that cannot be overbooked, and the Firestore security rules) and plates. The whole entry is `screen-only`, because Experience already prints HITTRACK, so the résumé is unchanged. Present mode shows it as slide 5 of 6.
- **No links yet.** The GitHub addresses tried (`MightyLjay/HITTRACK`, `HITTRACK-Web` and `HITTRACK-App`) return 404, and the code lives in a groupmate's repositories. When you have the address, copy a `<ul class="project__links">` block from another project, with Source code (and Live site if there is one).
- **Plates.** Three screenshots of the web app on invented demo data, not the gym's: the coach portal with one member's punch analytics from the phone's camera lab (`project-hittrack-coach.webp`), then on a phone, the adaptive coach on the member home screen (`project-hittrack-adaptive-phone.webp`) and the Beginner division of the leaderboard (`project-hittrack-leaderboard-phone.webp`). The web app ran locally with Firebase swapped for an in-memory stand-in holding demo members and coaches, so nothing touched the gym's real project. The screenshots were taken in Chromium at 2x and encoded as WebP at the plate sizes (960 × 825 and 541 × 1101), 104 KB together. The caption says the data is a demo. The camera lab itself runs only in a phone build, so it has no plate.
- **Cover art.** The app's last-14-days grid: "LAST 14 DAYS" over two weeks of day tiles, navy with a white tick on trained days and outlined on rest days, then "11 TRAINED". The ticks use a new `.tick` class, a white stroke. The outlines switch to pale blue in dark mode, like the other covers.
- **Also changed.** The Projects intro now says four projects: the first three solo, and HITTRACK with a capstone team. The About paragraph now says "the first three projects below are my own". Present mode's stage is now focusable (`tabindex="0"`, with its focus ring drawn inside it). HITTRACK's slide has no links, so on a short screen its text scrolled with nothing a keyboard could reach, and axe-core flagged that at 320 px.
- **Checks passed:** axe-core reports 0 violations at 320, 360, 375, 768, 1024, 1280 and 1440 px in light and dark, with Proof off, Proof on, and Present open on HITTRACK's slide (42 states). Nothing scrolls sideways, there are no console errors or outside requests, all three plates load, and at 1280 px they share one height. The résumé prints on 2 pages on A4 and Letter, at the same layout height as before.

### 15. Every project on the first screen (11 December 2026)

The hero shelf used to list only the first three projects, so HITTRACK, No. 4, did not appear under the buttons. It now lists every project.

- **Fit.** All four sit on one row from 768 to 1920 px wide, with no overflow. The hero is exactly as tall as it was with three, so the bottom band stays on the first screen wherever it did before. Phones still skip the shelf.
- **Checks passed:** axe-core 0 violations at 320–1440 px in light and dark with Proof off and on, nothing scrolls sideways, and the résumé still prints on 2 pages on A4 and Letter.
- **Later:** a fifth project would need another fit check at 768 px, where four already reach the page edges.

### 16. Project row removed from the first screen (11 December 2026)

With four projects, the row of small covers under the hero buttons (the "shelf") looked crowded, so it is gone. The first screen is now the name, role, pitch and the two buttons, centred, with the navy band below. The Projects link in the menu still goes straight to the work.

- **Fit.** Without the row, the navy bottom band now fits on the first screen at 1024 × 768 and 1366 × 768 laptop sizes, where it used to sit just below the fold.
- **Checks passed:** axe-core 0 violations at 320–1440 px in light and dark with Proof off and on, nothing scrolls sideways, no console errors, and the résumé still prints on 2 pages on A4 and Letter.
- **Later:** the redesign will decide how the projects appear on the first screen.

### 17. Screenshots in Present mode, with a zoom viewer (11 December 2026)

Present mode now shows each project's screenshots, and any of them opens full size.

- **Title slide.** It now reads "4 projects." without "strongest first".
- **Project slides.** On laptops and larger screens, the text sits in a left column and the three screenshots fill the right, as large as the screen allows. On tablets and phones they stack: title, screenshots, then the facts and links. From 1366 × 768 up, no slide needs scrolling. On a 1024 × 768 screen only Project Barangay's slide scrolls, by 38 px.
- **Viewer.** Selecting a screenshot opens it as large as the screen allows, with its description underneath. Zoom, or a click on the image, doubles its size on the point you clicked. You can then drag it with a mouse, or scroll or swipe. Previous, Next and the ← → keys move through that project's screenshots, and Esc goes back to the slide.
- **Built from the page.** The slides copy the screenshots and their alt text from each project's plates, so a new project with plates gets this automatically.
- **Checks passed:** axe-core 0 violations on the slides, in the viewer and while zoomed (light and dark, 375, 1366 and 1898 px), plus the usual 320–1440 px page checks with Proof off and on. Nothing scrolls sideways, there are no console errors, and the résumé still prints on 2 pages on A4 and Letter.
- **Still says it:** the Projects section intro on the page kept "Four projects, strongest first." until section 21 removed it.

### 18. Redesign: the Route board (11 December 2026)

The page is no longer a paperback series. It is now styled like the front of a Manila jeepney, so the projects lead the page instead of waiting below it.

- **Colours.** Brushed-steel grey ground, a navy signboard, sign-painter yellow, and the red, yellow and blue pinstripes of a jeepney's paint. Yellow fills only two things: the chosen project and the main button, Email me (Present projects is now an outlined button). Night mode is dark steel with the same signboard; the windshield keeps a rubber edge and the number plate stays white.
- **Type.** Names and section titles are painted like a signboard: a heavy slab face in yellow, outlined in red, with a hard shadow and a slight forward lean. The stops on the placard are printed in condensed Cabin, like a card, so only the signboards are painted. Cabin stays for labels and buttons, Source Serif 4 for reading.
- **The slab face is self-hosted.** The painted lettering is Alfa Slab One (SIL Open Font License), downloaded from Google Fonts into `fonts/` on 11 December 2026: two files, Latin (11.6 KB) and Latin Extended (12.1 KB), with its licence text in `fonts/OFL-AlfaSlabOne.txt`. It has one heavy weight; the page asks for 800 so Rockwell Extra Bold is the stand-in while it loads, and never makes it bolder. Alfa Slab One is about 4% wider than Rockwell, so the name is a little smaller (up to 68 px) to keep the route beside it at 1440 px. The colophon now reads "Set in Alfa Slab One, Cabin and Source Serif 4". The 404 page uses it too.
- **First screen.** The signboard carries your name and the route "Web ⇄ mobile, via FEU Tech · Manila". Under the pinstripes, a windshield shows a project's screenshot, with a route placard listing all four projects as stops. Choosing a stop swaps the screenshot with a short wipe; the placard shows one number from that project (262 checks, 5,000 phones, 7 of 8 flaws, 3 portals), and the screenshot's tag links to the project, its live site and its source. Arrow keys move along the route. Below, the bumper has your role, pitch, the two buttons and a "LJA 2027" number plate. The top bar now shows only the LJA ring, as in the chosen mockup; your name stays there for screen readers.
- **On phones** the placard sits above the screen as a compact list of stops, the screen shows the project's phone screenshot (readable at phone size), and the tag is one row: the stop, the name and three icon links.
- **Keyboard and screen readers.** The stops are tabs: Tab reaches the chosen stop, then its links; arrow keys move along the route, Home and End jump to its ends.
- **Projects.** Each project opens on its own signboard (stop number and painted name), then its screenshots behind dark glass at the full page width, then the story on the left and the facts on a white placard on the right. The paperback covers and their art are gone.
- **Sections.** Titles are painted signs with the pinstripes running out to the edge. About's quick facts are a placard, sections meet at a seam, and Contact is a closing signboard.
- **Present mode** is on the steel ground with black bars. The title slide is a signboard, each project slide opens on its own signboard (stop number, painted name, pinstripes), and the screenshots sit behind dark glass. From 1366 × 768 up no slide scrolls; on 1024 × 768 only Project Barangay's slide scrolls, by 18 px (38 px before).
- **Education** reads as ruled rows, and every row has a label in the left column: the years for the degree, "Certificate(s)" for the certifications and "Courses" for the course list.
- **Proof mode** now names the typeface and weight the browser actually draws (for example Rockwell if Alfa Slab One has not loaded, and weight 400, the only one Alfa Slab One has), not the first one the page asks for. Its sheet reads "Cabin, Source Serif 4 and Alfa Slab One".
- **The print résumé is unchanged:** plain type, 2 pages.
- **404 page and sitemap.** `404.html` is a "Wrong route" signboard with a placard of three stops (start, projects, contact). GitHub Pages serves it at the missing address itself, so its links and fonts use paths starting `/Portfolio/`; opened straight from disk they will not resolve. `sitemap.xml` lists the page. There is no `robots.txt`: search engines read it only at the root of a domain (`mightyljay.github.io/robots.txt`), which belongs to a repository named `MightyLjay.github.io`, not this one. The page is open to indexing anyway, so nothing is lost.
- **Review.** An independent design review compared the build with the chosen mockup. Its fixes are in: Present mode, the phone windshield, the placard lettering, Education, dark mode and the Proof label. The mockups are saved in `.impeccable/mocks/` (local, not committed).
- **Checks passed:** axe-core 0 violations at 320–1440 px in light and dark with Proof off and on, on the windshield at every stop, and in Present and the viewer (slide, viewer, zoomed). Nothing scrolls sideways at 320–1440 px, there are no console errors, and the résumé prints on 2 pages on A4 and Letter. The 404 page has 0 violations at 320, 375 and 1440 px.
- **`DESIGN.md` rewritten** for the Route board, from the shipped page rather than from the plan: 48 colours (day, night, Proof and print), 35 type roles, the radii, spacing and shadows, every component, and rules such as "Paint is for signboards" and "The Two Fills Rule". `.impeccable/design.json` was regenerated from it. The design checker now reports 0 findings on `index.html` and `404.html` (31 before, all because the old `DESIGN.md` described the paperback design).
- **404 page:** its route code ("404 · Page not found") now sits under the heading, like the route under your name, because the design rules put no label above a heading.
- **Adding a project:** the windshield reads each project's `id`, `data-stop-line` (its line on the placard) and `data-callout` / `data-callout-text` (one number, and what it counts). Stop numbers are counted automatically.

---

### 19. Your résumé PDF on the site (11 December 2026)

- **What changed.** Your new résumé, `Resume.pdf` from 11 December, is now on the site as `Lowell-Jaystyn-Ang-Resume.pdf` (216 KB, one A4 page). The three Download résumé controls (the top bar's Résumé, the button under your pitch and the one in Contact) are now links that download it. They no longer open the print dialog, and they work without JavaScript.
- **Accessibility.** Each link tells screen readers it is a PDF of 216 KB. On the phone menu the link closes the menu, as the old button did.
- **The page's own résumé stays.** Printing the page still gives the two-page résumé on A4 and Letter.
- **The page text already matched the new résumé:** the summary, HITTRACK's six points, the four certifications, the skills, the four courses and your degree. Nothing else on the page changed.
- **Public now:** the PDF carries your photo, phone number and street address. Anyone who downloads it can see them. The page itself still shows neither the phone nor the address.
- **To fix in Canva, then replace the file:** the degree line says "Bacherlor" (should be "Bachelor"), and the PDF's title is Canva's template name, "White and Dark Grey Minimalistic Profesional Cv Resume", which some browsers show as the tab title when the PDF opens. Rename the design in Canva before downloading it again.
- **A fix found on the way:** the top bar's link styles caught the new Résumé link, so on hover it went white on white. Those styles now skip buttons. The design checker reports 0 findings again.
- **Checks passed:** each link downloads the PDF at 1440 and 375 px (also from the phone menu); axe-core 0 violations in light and dark; nothing scrolls sideways; the printed page is still 2 pages on A4 and Letter; no console errors.

### 20. Résumé preview (11 December 2026)

- **What changed.** The résumé buttons now show your résumé before anyone downloads it. The top bar's button is still "Résumé"; the buttons under your pitch and in Contact now read "View résumé", with a page icon. Each opens a full-screen preview of the PDF's page, with **Download PDF** (yellow, the main action there), **Zoom** and **Close** in the black bar.
- **The preview is a picture of the PDF,** `images/resume-preview.webp` (1600 × 2264 px, 216 KB), made by rendering your PDF in Chrome and cropping it to the page. A picture shows the same on every phone; many phone browsers cannot show a PDF inside a page. It loads only when someone opens the preview, or points at a résumé button. On a desktop it fills the width up to a reading size and scrolls; Zoom doubles it, and clicking the page zooms where you click.
- **It reuses the screenshot viewer from Present mode,** in a "document" setting: no Previous and Next, and the title reads "Résumé · One page". Present mode's screenshots work as before.
- **Accessibility.** The buttons announce that they open a dialog; the preview's picture has a description of what the résumé contains; Esc closes it and puts focus back on the button you used (on a phone, on the Menu button, because the menu closes). Without JavaScript the buttons open the PDF itself, and Ctrl+click or a middle click opens the PDF in a new tab.
- **A fix found on the way:** buttons could not be hidden with the `hidden` attribute (their display rule won), so a one-screenshot viewer would have shown Previous and Next. They hide properly now.
- **Checks passed:** the preview opens from all three buttons at 1440, 1024 and 375 px (light and dark), Download PDF downloads the file, Zoom and Esc work, and axe-core reports 0 violations with it open. The rest still pass: 0 violations on the page, in Present and in the screenshot viewer; nothing scrolls sideways; print is 2 pages on A4 and Letter; the design checker reports 0 findings.

### 21. No date placeholders, no ranking (12 December 2026)

- **HITTRACK in Experience** no longer shows `[Mon YYYY] – [Mon YYYY]`. Its left column now reads "Capstone project", like the labels in Education, so the row keeps its shape. Your résumé gives no dates for it either. If you want dates later, put them back in that column.
- **Projects intro** now reads "Four projects. I designed, built and tested the first three on my own, and HITTRACK with a capstone team." It no longer says "strongest first". The comment above project 1 no longer calls it "your strongest", and `PRODUCT.md` no longer asks for that order.
- **Why FrictionLens has a recorded demo, not a live one.** A live FrictionLens needs a server that runs a real browser for each persona, with about 2 GB of memory, plus a database. No free host offers that without a card. Its `DEPLOY.md` has a one-container live demo ready for a Hugging Face Docker Space, but since late 2026 Docker Spaces need Hugging Face's paid PRO plan. Any Docker host with about 2 GB of memory can run the same image. Until then, the "Recorded demo" link opens a saved copy of one real test on GitHub Pages: all 18 runs with their replays and the full report.
- **Why HITTRACK has no links.** HITTRACK is the gym's real system: its web app is on Vercel for Wild Bout Boxing Gym, behind a login, with real members' data. Visitors could not sign in, and they should not see that data. Its code is in a groupmate's repositories, which are not public. A public demo would need a separate copy running on made-up data (as the screenshots do), and your team's agreement to publish it.
- **Checks passed:** axe-core 0 violations in light and dark; nothing scrolls sideways; the résumé prints on 2 pages on A4 and Letter.

## To develop

### Before publishing (required)

1. **Fill in the last details.** Your résumé filled in everything else. This command lists what is left:
   ```bash
   grep -nE '\[([A-Z]|e\.g\.|front-end|open to)|YOUR-HANDLE' index.html
   ```
   - **LinkedIn:** replace `YOUR-HANDLE` in the hero, the Contact section and the JSON-LD `sameAs`. If you have no LinkedIn, remove those three links instead.
   - **Contact line:** what you are open to (internship, junior role, remote or on-site) and how fast you reply.
   - **Optional:** a portrait (commented out in About) and your phone number (commented out in Contact).
   - When you publish, update `dateModified` in the JSON-LD and "Last updated" in the footer.
2. **Write result-first bullets.** Use a verb, what changed, and a number with a baseline and timeframe. Cut anything you could not defend in an interview. For example:
   - "Improved performance" becomes "Cut checkout page load from 4.1 s to 1.2 s by code-splitting the product gallery."
   - "Responsible for the design system" becomes "Built a component library now used by 6 teams, cutting new-screen build time by about 30%."
3. **Hosting is on.** The site is live at `https://mightyljay.github.io/Portfolio/` from branch `main`, folder `/ (root)`, through GitHub Pages. Every push to `main` updates it within a few minutes. The canonical link, `og:url`, `og:image` and the JSON-LD ids use this address. If you rename the repo to `mightyljay.github.io` for a shorter address, or add a custom domain, change them to match. Docket is live too, at `https://mightyljay.github.io/Docket/`.
4. **Re-check after the last details.** Re-run the checks: print still fits 2 pages, and nothing overflows at 320–1440 px.
5. **Confirm the assumptions.** You chose the Route board mockup, but the colour and rule names in `DESIGN.md` (such as "Sign Yellow" and "The Two Fills Rule") and the "(inferred)" lines in `PRODUCT.md` were written without your review.

### Next: a fifth project, or a stronger third

Docket is project No. 1, Project Barangay No. 2, FrictionLens No. 3 and HITTRACK No. 4. FrictionLens links to a recorded demo; if it is ever hosted live, swap that link for "Live demo" (section 21 says why it is not live). The page does not rank the projects; put first the one you most want a visitor to see, since the windshield opens on it. Other ideas:
- **Accessible colour-palette builder** that only produces colours passing WCAG contrast. It is small and pairs naturally with Proof mode.
- **Dashboard on a public data source** (transit, weather or open government data) with fast tables and charts.

To add a project, fill in a `<li class="project">` block in the Projects section, with its `id`, `data-stop-line` and `data-callout` attributes (see section 18). The windshield, Present mode and the print layout pick it up automatically, and the stop numbers count themselves.

### Improvements (later)

- **Show the projects.** All four projects have screenshots (see Screenshot glass in `DESIGN.md`), and Docket can also be tried on the page (see Demo). Give a new project plates the same way (its first, wide screenshot is the one the windshield shows), or a 30-second recording (WebP, sized for display, with alt text).
- **Link-preview picture.** `og-image.png` still shows the old paperback design. Re-render it in the Route board look.
- **Automate the checks.** Docket's browser checks are in its repository (`tests/browser`); the portfolio page's checks are not in a repository yet. Bring those in too, then run both, plus the Impeccable detector, on every push with GitHub Actions.
- **Optional extras:**
  - privacy-friendly analytics, to see whether visitors open Present or Proof
  - a case-study page per project
- **Retake `proof-mode-preview.png`** once real content is in.

### Known limitations

- **Inside a sandboxed preview frame,** print and full screen are blocked by the sandbox. Both work once the page is hosted.
- **Largest paint and layout shift** come from browser APIs that not every browser has, and layout shift is Chromium-only. Where one is missing, the proof sheet leaves it out.
- **Design-checker exceptions.** Four are recorded in `.impeccable/config.json`, each with its reason: "cramped padding" on the full-width bands of the main page and of the 404 page (text measured at 15 px or more from every edge), the 12 px base size of the print stylesheet, and the red hatching in Proof mode, which marks measurements and is not decoration. With those, the checker reports 0 findings on both pages.
- **Impeccable warnings.** Impeccable reports one stale setting (no build path configured), which does not matter for a single-file site. Its online design catalogue (`impeccable.style`) was blocked by the environment's network policy, so it chose the design direction from its offline list.

---

## Working on it

- **Edit:** open `index.html` in any editor. A comment at the top explains the placeholder conventions.
- **Preview:** open the file in a browser. Add `#present` to the address to start the presentation, or `#proof` for the proof.
- **Download the résumé:** click "View résumé", then "Download PDF" for your PDF; or print the page (Ctrl+P) and choose "Save as PDF" for the page's own two-page version.
- **Update the résumé:** replace `Lowell-Jaystyn-Ang-Resume.pdf` with the new file under the same name, and make a new `images/resume-preview.webp` from it (its one page, 1600 px wide; if the page is not A4, change the width and height in the viewer script too). Change "216 KB" on the Download PDF button if the size changes. A comment at the top of `index.html` says the same.
- **Change the design:** follow the rules in `DESIGN.md`:
  - yellow fills only the chosen stop and the main button
  - the painted slab face only for names and titles; Cabin for labels and controls, Source Serif 4 for reading
  - the placards, tag and plate stay light at night: they are objects, not page chrome
  - proof red only in proof mode
