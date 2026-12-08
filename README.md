# Portfolio and résumé

A one-page hiring site that is also the résumé. Everything lives in one file, `index.html` (about 112 KB), with HTML, CSS and JavaScript inline. There is no build step and no framework, and the only outside request is Google Fonts.

The page is styled like a mid-century paperback series called "The Non-Fiction Series". Navy bands open and close the page, the hero is a white cover, each project is a numbered book cover, skills read like a contents page, and a colophon closes the page.

**Status (8 December 2026):** design, features and checks are done. All personal content is still placeholder text in `[square brackets]`, and the site is not hosted yet.

![Proof mode on the About section](proof-mode-preview.png)

---

## Files

| File | What it is | Commit it? |
|---|---|---|
| `index.html` | The whole site | Yes |
| `README.md` | This file: what was built and what is left | Yes |
| `.gitignore` | Keeps this machine's Impeccable state out of the repo | Yes |
| `DESIGN.md` | The design system: colours, type, layout, components and the rules behind them | Yes |
| `PRODUCT.md` | The product brief: who the site is for and what it must do. Lines marked "(inferred)" are assumptions to confirm | Yes |
| `.impeccable/config.json` | Design-checker settings, including three recorded exceptions (see "Known limitations") | Yes |
| `.impeccable/design.json` | Machine-readable copy of `DESIGN.md`, generated from it | Yes |
| `.impeccable/surfaces/index-html.md` | The design direction the page was built to | Yes |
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

**Proof mode.** The "Proof" button sits in the top bar, inside the menu on phones. A second "See the proof" button sits in the footer, and a link ending in `#proof` opens it directly. It lays a printer's proof over the live page, marked in red pencil:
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

---

## To develop

### Before publishing (required)

1. **Fill in your details.** Every placeholder is in `[square brackets]` or uses `YOUR-HANDLE`, `you@example.com`, `your-domain.example` or the `YN` initials. This command lists them all:
   ```bash
   grep -nE '\[([A-Z]|e\.g\.|front-end|open to)|YOUR-HANDLE|you@example\.com|your-domain\.example|project-(one|two|three)\.example|og-image\.png|>YN<' index.html
   ```
   - **Identity:** name, role, pitch, city and country, remote status, first and last name in the link-preview tags, and the `YN` initials (seven marks on the page plus the browser-tab icon).
   - **Links:** GitHub and LinkedIn handles, email address, your domain, and the live demo and source links for each project.
   - **About:** two paragraphs and four quick facts. A portrait slot is commented out with alt text ready.
   - **Experience:** for each role, the title, company, dates, location, a one-line company description and result bullets.
   - **Projects:** an intro line, then for each project the name, a one-liner, Outcome, My role, Built with, Hardest part, and live and source links. Each project name appears 4 times: heading, cover and two hidden link labels.
   - **Skills:** names and levels. **Education:** degree, university, certifications and years.
   - **Contact:** an availability line. A phone line is commented out.
   - **Structured data:** skills, university and certifications are repeated in the JSON-LD at the top of the file, so change both. Set `dateModified` and the footer's "Last updated [Month YYYY]" when you publish.
2. **Write result-first bullets.** Use a verb, what changed, and a number with a baseline and timeframe. Cut anything you could not defend in an interview. For example:
   - "Improved performance" becomes "Cut checkout page load from 4.1 s to 1.2 s by code-splitting the product gallery."
   - "Responsible for the design system" becomes "Built a component library now used by 6 teams, cutting new-screen build time by about 30%."
3. **Make `og-image.png`** (1200 × 630). The tags already point to it, but the file does not exist yet, so shared links have no picture.
4. **Host it.** This repo can serve the site with GitHub Pages, which is free for public repos. In the repo's Settings, open Pages, choose "Deploy from a branch", then pick branch `main` and folder `/ (root)`. The site goes live at `https://mightyljay.github.io/Portfolio/` within a few minutes. For a shorter address, rename the repo to `mightyljay.github.io` (the site is then `https://mightyljay.github.io/`) or add a custom domain. Then replace `your-domain.example` everywhere: canonical link, `og:url`, `og:image` and the JSON-LD ids.
5. **Re-check with real content.** Long names and titles behave differently from placeholders. Re-run the checks: print still fits 2 pages, nothing overflows at 320–1440 px, and the masthead name and cover titles fit.
6. **Confirm the assumptions.** The target role is assumed to be front-end developer. The design name and colour names in `DESIGN.md` and the "(inferred)" lines in `PRODUCT.md` were written without your review.

### Next: a new project to showcase

Build one strong project and put it first (projects are ordered strongest first). Ideas:
- **Offline-first notes or kanban app** that syncs once back online. This is the recommended pick, since it shows real front-end engineering: state, storage, service worker and accessibility.
- **Accessible colour-palette builder** that only produces colours passing WCAG contrast. It is small and pairs naturally with Proof mode.
- **Dashboard on a public data source** (transit, weather or open government data) with fast tables and charts.

To add it, copy a `<li class="project">` block in the Projects section. Present mode and the print layout pick it up automatically. Renumber the covers by hand ("No. 1", "No. 2" and so on), because each cover's number is written in the markup.

### Improvements (later)

- **Show the projects.** The covers are type only. Add one screenshot or a 30-second recording per project (WebP, about 1600 px wide, with alt text).
- **Back up the skills.** Self-rated "Expert" invites doubt. Replace levels with evidence ("4 years, production") or list skills strongest first.
- **Sharpen the role line** in the hero, for example "Front-end engineer, design systems and accessibility".
- **Self-host the fonts.** This removes the only third-party request, which helps privacy and speed and lets the page work offline.
- **Automate the checks.** Bring the Playwright check scripts into the repo (for example `tests/`) and run them, plus the Impeccable detector, on every push with GitHub Actions.
- **Proof mode on phones.** It is only reachable through the menu or the footer there. Consider a visible entry point.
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
