# Portfolio and résumé

A one-page hiring site that is also the résumé. Everything lives in one file, `index.html` (about 125 KB), with HTML, CSS and JavaScript inline, plus the two typefaces in `fonts/`. There is no build step and no framework, and the page makes no requests to other sites unless a visitor opens a project demo.

The page is styled like a mid-century paperback series called "The Non-Fiction Series". Navy bands open and close the page, the hero is a white cover, each project is a numbered book cover, skills read like a contents page, and a colophon closes the page.

**Status (10 December 2026):** design, features and checks are done. Project No. 1 is [Docket](https://github.com/MightyLjay/Docket), an offline-first kanban board built for this portfolio, and project No. 2 is [Project Barangay](https://github.com/MightyLjay/Project-Barangay), a disaster-response app for Philippine barangays, and project No. 3 is [FrictionLens](https://github.com/MightyLjay/FrictionLens), where AI personas test a website in a real browser. Project No. 4 is HITTRACK, the gym management system from your Experience section, built in a capstone team (on screen only; it has no links yet). Your details from your résumé are in. Three placeholders are left in `[square brackets]` (see "Before publishing"). The repository is public and the site is live at <https://mightyljay.github.io/Portfolio/> through GitHub Pages, from `main`.

![Proof mode on the About section](proof-mode-preview.png)

---

## Files

| File | What it is | Commit it? |
|---|---|---|
| `index.html` | The whole site | Yes |
| `README.md` | This file: what was built and what is left | Yes |
| `fonts/` | The self-hosted Cabin and Source Serif 4 files (variable woff2, Latin and Latin Extended) and their SIL Open Font License texts | Yes |
| `images/` | Project screenshots (WebP), named after their project | Yes |
| `.gitignore` | Keeps this machine's Impeccable state out of the repo | Yes |
| `DESIGN.md` | The design system: colours, type, layout, components and the rules behind them | Yes |
| `PRODUCT.md` | The product brief: who the site is for and what it must do. Lines marked "(inferred)" are assumptions to confirm | Yes |
| `.impeccable/config.json` | Design-checker settings, including three recorded exceptions (see "Known limitations") | Yes |
| `.impeccable/design.json` | Machine-readable copy of `DESIGN.md`, generated from it | Yes |
| `.impeccable/surfaces/index-html.md` | The design direction the page was built to | Yes |
| `og-image.png` | The 1200 × 630 link-preview picture for LinkedIn, Messenger, Slack and X | Yes |
| `proof-mode-preview.png` | Screenshot used above | Optional |
| `.impeccable/config.local.json`, `.impeccable/hook.cache.json` | Local state for this machine | No. `.gitignore` already excludes them |
| `.impeccable/mocks/`, `questions/`, `review/` | Local working files | No. Each folder already ignores itself |

---

## What we built

### 1. First build (7 December 2026)

**Page order:** hero, about, experience, projects, skills, education, contact, then the colophon.

**Design.** The brief asked for "formal yet innovative". The suggested system was a "Resume / CV" palette in a minimal Swiss style. We cut it down to one accent colour and gave it a stronger identity:
- One colour, series navy `#1E3A5F`, used for bands, buttons, links, rules and focus rings. Dark mode lightens the same navy instead of adding a colour.
- Cabin (a humanist sans, narrowed to 82–88% width) for titles and controls, with Source Serif 4 for reading text. These replaced the suggested Poppins and Open Sans.
- Square corners everywhere, no shadows, and an oval initials mark (the "cartouche") as the series logo.
- The full system is in `DESIGN.md`.

**Features:**
- **Sticky top bar.** It highlights the section you are reading, and the links move into a drop-down menu on small screens.
- **Light and dark themes.** The page follows the system setting, and the toggle choice is remembered with no flash on load.
- **Scroll reveal.** It is subtle and only starts after the first scroll, so nothing is ever hidden at rest.
- **Present mode.** The "Present projects" button, or a link ending in `#present`, turns each project into a full-screen slide. There is a title slide, one slide per project and a contact slide. Arrow keys move between slides and Esc closes. A Full screen button appears where the browser allows it.
- **Download résumé.** This is the browser's print dialog with a dedicated print stylesheet, which gives a clean two-page résumé with link URLs printed in full.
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
- **Still says it:** the Projects section intro on the page keeps "Four projects, strongest first."

---

## To develop

### Before publishing (required)

1. **Fill in the last details.** Your résumé filled in everything else. This command lists what is left:
   ```bash
   grep -nE '\[([A-Z]|e\.g\.|front-end|open to)|YOUR-HANDLE' index.html
   ```
   - **LinkedIn:** replace `YOUR-HANDLE` in the hero, the Contact section and the JSON-LD `sameAs`. If you have no LinkedIn, remove those three links instead.
   - **HITTRACK's dates:** `[Mon YYYY] – [Mon YYYY]` in Experience.
   - **Contact line:** what you are open to (internship, junior role, remote or on-site) and how fast you reply.
   - **Optional:** a portrait (commented out in About) and your phone number (commented out in Contact).
   - When you publish, update `dateModified` in the JSON-LD and "Last updated" in the footer.
2. **Write result-first bullets.** Use a verb, what changed, and a number with a baseline and timeframe. Cut anything you could not defend in an interview. For example:
   - "Improved performance" becomes "Cut checkout page load from 4.1 s to 1.2 s by code-splitting the product gallery."
   - "Responsible for the design system" becomes "Built a component library now used by 6 teams, cutting new-screen build time by about 30%."
3. **Hosting is on.** The site is live at `https://mightyljay.github.io/Portfolio/` from branch `main`, folder `/ (root)`, through GitHub Pages. Every push to `main` updates it within a few minutes. The canonical link, `og:url`, `og:image` and the JSON-LD ids use this address. If you rename the repo to `mightyljay.github.io` for a shorter address, or add a custom domain, change them to match. Docket is live too, at `https://mightyljay.github.io/Docket/`.
4. **Re-check after the last details.** Re-run the checks: print still fits 2 pages, and nothing overflows at 320–1440 px.
5. **Confirm the assumptions.** The design name and colour names in `DESIGN.md` and the "(inferred)" lines in `PRODUCT.md` were written without your review.

### Next: a fifth project, or a stronger third

Docket is project No. 1, Project Barangay No. 2, FrictionLens No. 3 and HITTRACK No. 4. FrictionLens links to a recorded demo; if it is ever hosted live, swap that link for "Live demo". Other ideas (projects are ordered strongest first, so reorder if a new one is stronger):
- **Accessible colour-palette builder** that only produces colours passing WCAG contrast. It is small and pairs naturally with Proof mode.
- **Dashboard on a public data source** (transit, weather or open government data) with fast tables and charts.

To add a project, fill in a `<li class="project">` block in the Projects section. Present mode and the print layout pick it up automatically. Renumber the covers by hand ("No. 1", "No. 2" and so on), because each cover's number is written in the markup.

### Improvements (later)

- **Show the projects.** All four covers have art. Give each new project cover art in the series colours (see Series Cover in `DESIGN.md`). All four projects have screenshots (see Plates in `DESIGN.md`), and Docket can also be tried on the page (see Demo). Give a new project plates the same way, or a 30-second recording (WebP, sized for display, with alt text).
- **Automate the checks.** Docket's browser checks are in its repository (`tests/browser`); the portfolio page's checks are not in a repository yet. Bring those in too, then run both, plus the Impeccable detector, on every push with GitHub Actions.
- **Optional extras:**
  - privacy-friendly analytics, to see whether visitors open Present or Proof
  - a case-study page per project
  - a 404 page and `robots.txt` once hosted
- **Retake `proof-mode-preview.png`** once real content is in.

### Known limitations

- **Inside a sandboxed preview frame,** print and full screen are blocked by the sandbox. Both work once the page is hosted.
- **Largest paint and layout shift** come from browser APIs that not every browser has, and layout shift is Chromium-only. Where one is missing, the proof sheet leaves it out.
- **Design-checker exceptions.** Three are recorded in `.impeccable/config.json`, each with its reason: "cramped padding" on the full-width bands (measured at 21 px or more), the 12 px base size of the print stylesheet, and the red hatching in Proof mode, which marks measurements and is not decoration.
- **Impeccable warnings.** Impeccable reports one stale setting (no build path configured), which does not matter for a single-file site. Its online design catalogue (`impeccable.style`) was blocked by the environment's network policy, so it chose the design direction from its offline list.

---

## Working on it

- **Edit:** open `index.html` in any editor. A comment at the top explains the placeholder conventions.
- **Preview:** open the file in a browser. Add `#present` to the address to start the presentation, or `#proof` for the proof.
- **Download the résumé:** click "Download résumé" and choose "Save as PDF" in the print dialog.
- **Change the design:** follow the rules in `DESIGN.md`:
  - navy is the only colour on the page
  - square corners and no shadows
  - Cabin for titles and controls, Source Serif 4 for reading
  - proof red only in proof mode
