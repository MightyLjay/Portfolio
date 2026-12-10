---
name: Personal portfolio and résumé
description: A one-page hiring site set as a paperback non-fiction series, with navy bands, condensed titles, serif text and one accent.
colors:
  series-navy: "#1E3A5F"
  series-navy-deep: "#172F4E"
  paper: "#F8FAFC"
  paper-raised: "#FFFFFF"
  ink: "#0F172A"
  ink-muted: "#475569"
  rule: "#CBD5E1"
  rule-strong: "#94A3B8"
  fill-muted: "#E9EEF5"
  on-series: "#FFFFFF"
  on-series-muted: "#C7D3E3"
  series-navy-dark: "#24476F"
  series-text-dark: "#A9C6EE"
  series-text-dark-hover: "#C3D7F3"
  paper-dark: "#0B1220"
  paper-raised-dark: "#121C2F"
  ink-dark: "#E6EDF7"
  ink-muted-dark: "#A3B3C9"
  rule-dark: "#2B3B55"
  rule-strong-dark: "#475A78"
  fill-muted-dark: "#18243A"
  proof-red: "#B42318"
  proof-red-dark: "#F97066"
  flap-hinge: "rgb(0 0 0 / 0.35)"
typography:
  display:
    fontFamily: "Cabin, Gill Sans, Gill Sans MT, Seravek, Calibri, sans-serif"
    fontSize: "clamp(3rem, 1.6rem + 6.4vw, 6rem)"
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "-0.02em"
    fontVariation: "'wdth' 82"
  headline:
    fontFamily: "Cabin, Gill Sans, Gill Sans MT, Seravek, Calibri, sans-serif"
    fontSize: "clamp(2rem, 1.5rem + 1.8vw, 2.875rem)"
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: "-0.01em"
    fontVariation: "'wdth' 85"
  title:
    fontFamily: "Cabin, Gill Sans, Gill Sans MT, Seravek, Calibri, sans-serif"
    fontSize: "clamp(1.625rem, 1.3rem + 1.2vw, 2.25rem)"
    fontWeight: 700
    lineHeight: 1.1
    fontVariation: "'wdth' 88"
  title-sm:
    fontFamily: "Cabin, Gill Sans, Gill Sans MT, Seravek, Calibri, sans-serif"
    fontSize: "1.4375rem"
    fontWeight: 700
    lineHeight: 1.25
  group-title:
    fontFamily: "Cabin, Gill Sans, Gill Sans MT, Seravek, Calibri, sans-serif"
    fontSize: "1.1875rem"
    fontWeight: 700
    lineHeight: 1.25
  slide-title:
    fontFamily: "Cabin, Gill Sans, Gill Sans MT, Seravek, Calibri, sans-serif"
    fontSize: "clamp(2.5rem, 1.4rem + 4.6vw, 5.5rem)"
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "-0.02em"
    fontVariation: "'wdth' 82"
  slide-title-shots:
    fontFamily: "Cabin, Gill Sans, Gill Sans MT, Seravek, Calibri, sans-serif"
    fontSize: "clamp(2.5rem, 1rem + 2.5vw, 3.75rem)"
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "-0.02em"
    fontVariation: "'wdth' 82"
  role:
    fontFamily: "Cabin, Gill Sans, Gill Sans MT, Seravek, Calibri, sans-serif"
    fontSize: "clamp(1.25rem, 1.05rem + 0.9vw, 1.75rem)"
    fontWeight: 500
    lineHeight: 1.25
  lede:
    fontFamily: "Source Serif 4, Iowan Old Style, Palatino Linotype, Palatino, Georgia, serif"
    fontSize: "1.3125rem"
    fontWeight: 400
    lineHeight: 1.55
  lede-compact:
    fontFamily: "Source Serif 4, Iowan Old Style, Palatino Linotype, Palatino, Georgia, serif"
    fontSize: "1.1875rem"
    fontWeight: 400
    lineHeight: 1.55
  slide-lede:
    fontFamily: "Source Serif 4, Iowan Old Style, Palatino Linotype, Palatino, Georgia, serif"
    fontSize: "clamp(1.125rem, 1rem + 0.6vw, 1.5rem)"
    fontWeight: 400
    lineHeight: 1.45
  body:
    fontFamily: "Source Serif 4, Iowan Old Style, Palatino Linotype, Palatino, Georgia, serif"
    fontSize: "1.125rem"
    fontWeight: 400
    lineHeight: 1.6
  body-compact:
    fontFamily: "Source Serif 4, Iowan Old Style, Palatino Linotype, Palatino, Georgia, serif"
    fontSize: "1.0625rem"
    fontWeight: 400
    lineHeight: 1.6
  label:
    fontFamily: "Cabin, Gill Sans, Gill Sans MT, Seravek, Calibri, sans-serif"
    fontSize: "0.9375rem"
    fontWeight: 600
    lineHeight: 1.3
  button:
    fontFamily: "Cabin, Gill Sans, Gill Sans MT, Seravek, Calibri, sans-serif"
    fontSize: "1rem"
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: "0.01em"
  mark:
    fontFamily: "Cabin, Gill Sans, Gill Sans MT, Seravek, Calibri, sans-serif"
    fontSize: "0.8125rem"
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "0.08em"
  proof-label:
    fontFamily: "Cabin, Gill Sans, Gill Sans MT, Seravek, Calibri, sans-serif"
    fontSize: "0.8125rem"
    fontWeight: 600
    lineHeight: 1
    letterSpacing: "0.01em"
    fontFeature: "tnum, lnum"
rounded:
  none: "0px"
  cartouche: "50%"
spacing:
  gutter: "clamp(1.25rem, 0.75rem + 2.5vw, 3rem)"
  section: "clamp(4rem, 2.5rem + 4.5vw, 7rem)"
  header: "4rem"
  rule: "3px"
components:
  button-primary:
    backgroundColor: "{colors.series-navy}"
    textColor: "{colors.on-series}"
    typography: "{typography.button}"
    rounded: "{rounded.none}"
    padding: "11px 22px"
    height: "48px"
  button-primary-hover:
    backgroundColor: "{colors.series-navy-deep}"
    textColor: "{colors.on-series}"
  button-secondary:
    backgroundColor: "transparent"
    textColor: "{colors.series-navy}"
    typography: "{typography.button}"
    rounded: "{rounded.none}"
    padding: "11px 22px"
    height: "48px"
  button-secondary-hover:
    backgroundColor: "{colors.fill-muted}"
    textColor: "{colors.series-navy}"
  button-on-band:
    backgroundColor: "transparent"
    textColor: "{colors.on-series}"
    typography: "{typography.button}"
    rounded: "{rounded.none}"
    padding: "8px 16px"
    height: "44px"
  button-on-band-hover:
    backgroundColor: "{colors.on-series}"
    textColor: "{colors.series-navy}"
  icon-button:
    backgroundColor: "transparent"
    textColor: "{colors.on-series}"
    rounded: "{rounded.none}"
    size: "44px"
  nav-link:
    textColor: "{colors.on-series-muted}"
    typography: "{typography.label}"
    height: "44px"
  nav-link-active:
    textColor: "{colors.on-series}"
  cartouche:
    textColor: "{colors.on-series}"
    typography: "{typography.mark}"
    rounded: "{rounded.cartouche}"
    width: "48px"
    height: "34px"
  series-cover:
    backgroundColor: "{colors.paper-raised}"
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
  proof-chip:
    backgroundColor: "{colors.proof-red}"
    textColor: "{colors.on-series}"
    typography: "{typography.proof-label}"
    rounded: "{rounded.none}"
    padding: "5px 8px"
  proof-sheet:
    backgroundColor: "{colors.paper-raised}"
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
    width: "24rem"
---

<!-- Written unattended at the owner's request ("don't stop working until the project is done"). Tokens come from
     the shipped index.html. The descriptive language (North Star, colour names, rules) is taken from the
     direction contract in .impeccable/surfaces/index-html.md and has not yet been confirmed by the owner. -->

# Design System: Personal portfolio and résumé

## Overview

**Creative North Star: "The Non-Fiction Series"**

The site is set like a mid-century paperback series. One series colour is laid as full-bleed horizontal bands. Covers are centred and text pages are flush left. The page reads as the series' catalogue: a cover for the person, dated entries like a contents list, and one numbered cover per project. The formality comes from the series discipline: one colour, square corners, generous margins, two typefaces with fixed roles. The innovation lies in how the pieces open. Present mode turns every project into a full-screen cover for screen-sharing. Proof mode turns the whole page into a printer's proof, its grid, type, contrast and speed measured live in the visitor's browser and marked up in red pencil.

Density is low on screen and high in print. Screen sections breathe for a 30-second skim. The same markup prints as a tight two-page résumé with a label column. Light is the default because the visitor reads at a desk during working hours. Dark mode follows the OS or a toggle, and it lightens the same navy rather than adding a colour.

**Key Characteristics:**
- Tri-band composition: navy band, white cover, navy band, at the top of the page and on every project cover and slide.
- One hue. Navy carries bands, the primary action, links, rules and focus, and slate neutrals do everything else.
- Cabin, narrowed to 82–88% width, for titles and interface text; Source Serif 4 for reading.
- Square corners everywhere. The oval initials cartouche is the only curve and acts as the series mark.
- Flat surfaces. Bands, space and a 3px rule separate content, never shadows or cards.
- Motion only ever reveals; content is visible at rest and with reduced motion.

## Colors

A cool slate paper with a single deep navy series colour. Nothing warm, nothing bright.

### Primary
- **Series Navy** (#1E3A5F): full-bleed bands (masthead, hero facts band, project cover bands, contact band, colophon), the primary button, link text, the 3px section rule and the focus ring on paper. In dark mode bands become **Series Navy, Night** (#24476F), and navy used as text, buttons or rings becomes **Pale Series Blue** (#A9C6EE) for contrast.
- **Series Navy, Pressed** (#172F4E): the primary button's hover state only.

### Neutral
- **Cool Paper** (#F8FAFC): the page field behind every text section.
- **Cover White** (#FFFFFF): the hero cover band, the middle panel of project covers, the Present mode stage and `kbd` keys.
- **Slate Ink** (#0F172A): all reading text and headings.
- **Muted Slate** (#475569): dates, meta lines, fact labels, hints and the skills legend.
- **Hairline** (#CBD5E1): dividers above fact grids and under section intros.
- **Leader Grey** (#94A3B8): dotted contents-page leaders, `kbd` borders and the scrollbar thumb.
- **Wash** (#E9EEF5): the secondary button's hover fill.
- **On-Band White** (#FFFFFF) and **On-Band Mist** (#C7D3E3): text on navy, with Mist for nav links at rest and muted band text.
- **Flap Hinge** (black at 35%): the hairline across each digit tile in cover art drawn as a split-flap board. It darkens the tile's own navy in both themes rather than adding a colour, and appears nowhere else.

### Proof
- **Proof Red** (#B42318): correction ink for proof mode only. It colours chips (white text, 6.6:1), dashed measurement boxes, column guides (50% alpha), the padding hatch (16% alpha), the ruler and the proof sheet's border and header. In dark mode it becomes **Proof Red, Night** (#F97066) with Night Paper text on chips (6.7:1).

### Named Rules
**The One Series Colour Rule.** Navy is the only hue on the published page. A second accent, a status green or a gradient breaks the series; dark mode shifts the same hue lighter instead. Screenshots of a project (Plates) are the one exception: they show the work in its own colours, framed by a hairline, and the page around them stays in the series colours.

**The Red Pencil Rule.** Proof Red is the printer's correction ink. It appears only while proof mode is on, only on marks that measure the page, and never on the published page or in print. Its one appearance outside the overlay is the icon inside the pressed Proof button, which belongs to the same state.

**The Band Rule.** Navy appears as full-bleed horizontal bands or as text, rules and buttons, never as tinted boxes floating in the page.

## Typography

**Display Font:** Cabin (variable width 75–100, weight 400–700), falling back to Gill Sans, Seravek and Calibri
**Body Font:** Source Serif 4 (variable optical size), falling back to Iowan Old Style, Palatino and Georgia

Both are self-hosted as variable woff2 files in `fonts/` (upright only, Latin and Latin Extended), so the page makes no third-party requests.

**Character:** A humanist sans in the Gill tradition, narrowed for titles, set over a sturdy text serif. Together they read like a 1950s paperback cover above its typeset pages.

### Hierarchy
- **Display** (700, clamp(3rem → 6rem), line-height 1, 82% width): the person's name on the hero cover. **Slide title** is its Present-mode twin (clamp(2.5rem → 5.5rem)).
- **Headline** (700, clamp(2rem → 2.875rem), line-height 1.05, 85% width): section titles, always preceded by the 3px series rule.
- **Title** (700, clamp(1.625rem → 2.25rem), line-height 1.1, 88% width): project titles.
- **Title, small** (700, 1.4375rem, line-height 1.25): job, degree and certification titles.
- **Group title** (700, 1.1875rem): skill group headings above their navy underline.
- **Role** (500, clamp(1.25rem → 1.75rem)): the role line under the name.
- **Lede** (400 serif, 1.3125rem from 64rem; **lede-compact** 1.1875rem below, line-height 1.55): first paragraphs, project one-liners, section intros. **Slide lede** (clamp(1.125rem → 1.5rem)) is the Present-mode one-liner.
- **Body** (400 serif, 1.125rem from 64rem; **body-compact** 1.0625rem below, line-height 1.6, max 66ch): bullets, prose and fact values.
- **Label** (600 or 500 sans, 0.9375rem, line-height 1.3): fact labels, dates (tabular lining figures), meta lines and hints.
- **Proof label** (600 sans, 0.8125rem, line-height 1, tabular lining figures): proof chips and the column ruler. Measurements are set in Cabin, never in a monospace costume.

### Named Rules
**The Fixed Roles Rule.** Cabin titles, labels and controls; Source Serif 4 is for anything read as a sentence. Never set a paragraph in Cabin or a heading in the serif.

**The Narrow Title Rule.** Titles are narrowed through the width axis (82–88%), never by faux condensing or letter-spacing squeeze.

## Layout

The container is `min(100% - 2 × gutter, 76rem)`. The gutter scales from 1.25rem to 3rem, and sections are padded top and bottom by the section token (4rem → 7rem). Covers are centred: the hero cover, the Present slides and the contact email on the closing slide. Text pages are flush left.

From 64rem every text section is a two-column grid, `minmax(12rem, 1fr)` and `3fr`, with a gap of clamp(2.5rem, 5vw, 5rem). The section title sits in the narrow column and sticks below the masthead. Project covers occupy that same narrow column, so every text column on the page shares one left edge. Experience and education entries add their own date column (9.5rem) from 48rem. Below 64rem sections stack.

Responsive steps:
- **22.5rem:** the menu button drops its label.
- **30rem:** below this the hero buttons stack at one width (up to 20rem).
- **37.5rem:** project covers move into their own column; below it each cover is a 5rem miniature beside the project title.
- **40rem:** fact grids and skills go to two columns.
- **48rem:** entry date columns appear, the hero facts band becomes left, centre, right.
- **64rem:** full navigation and the two-column sections.
- **75rem:** the masthead shows the name beside the cartouche again.

Print uses a 27mm label column beside the content, 12px root type and 13mm × 14mm margins, and targets two pages. It drops the bands and prints in Slate Ink, Muted Slate and Leader Grey on white.

## Elevation & Depth

The system is flat and has no shadows. Depth comes from the band structure, where navy bands sit in front of white covers and cool paper, and from space. Overlays use flat tints and never cast shadows: the open mobile menu dims the page with a 50% Slate Ink scrim, and Present mode uses a 72% backdrop. The proof sheet floats over the page on a 2px Proof Red border alone.

### Named Rules
**The Flat Series Rule.** No `box-shadow`, no glass, no blur. When two layers need separating, use a band edge, a 1px hairline, a 3px rule or a flat scrim.

## Shapes

Every rectangle has square corners (0px). Rules are the main ornament: 3px navy for section openers and the hero, 1px hairlines between content groups, 2px for button borders and for the skill-group underline, and dotted 2px for contents-page leaders.

The single curve is the **cartouche**, an oval (border-radius 50%, 3rem × 2.125rem, 2px stroke) holding the owner's initials in letter-spaced capitals. It is the series mark: in the masthead, centred in the hero facts band, at the foot of every project cover, in the Present top bar and in the colophon.

### Named Rules
**The Square Corner Rule.** Radius is 0 for every control and surface. The cartouche is the only exception, and it is never reused as a generic pill or badge.

## Components

### Buttons
Formal and quiet: square, 2px bordered, Cabin 600.
- **Shape:** square corners (0px); minimum height 48px (44px small), padding 11px × 22px.
- **Primary:** solid Series Navy with white text; in dark mode Pale Series Blue with Night Paper text. One per view, for the main action (email, Present projects).
- **Secondary:** transparent with a 2px current-colour border and navy text; fills with Wash on hover. Used for Download résumé.
- **On-band:** transparent with a 70% white border on navy; inverts to white with navy text on hover.
- **Hover / Focus:** colour transitions of 200ms; a 1px press on active; focus is a 3px solid outline offset from the control, navy on paper and white on bands.
- **Disabled:** `aria-disabled`, 45% opacity, still focusable.

### Navigation
A sticky navy masthead with the cartouche and name on the left. On desktop the links follow: Cabin 500, 15px, Mist at rest, white on hover and when current. The current section gets a 2px underline that draws from the left. A small on-band Résumé button and a 44px square theme toggle complete the bar. Below 64rem the links and the Résumé button move into a navy drop-down panel, and Proof becomes a 44px square icon button in the bar beside the theme toggle under the bar, which dims the page with a flat scrim and closes on Escape, an outside tap or a link tap.

### Series Cover (signature)
Each project carries a 2:3 portrait cover in the narrow column. The top navy band reads "No. N", the white middle panel holds the title between two navy hairlines, and the bottom band holds the cartouche. Covers are decorative (`aria-hidden`), number the series strongest first, and are hidden in print.
- **Cover art:** a project may draw a picture of itself above its title, in the series colours only: navy shapes, white figures, Slate Ink labels, outlines in the accent rule colour (navy, or pale blue in dark mode) and, for a split-flap board, the Flap Hinge. Docket's cover is its flip-board: To do 03, Doing 01, Done 02. Project Barangay's is a text message sent with no data: one signal bar lit out of four, "NO DATA", a navy outgoing message "TULONG" and an outlined reply "RECEIVED". FrictionLens's is its confusion-by-step chart: "CONFUSION" over seven outlined bars, with one tall navy bar at the step where the persona got stuck. HITTRACK's is its last-14-days grid: "LAST 14 DAYS" over two rows of seven day tiles, navy with a white tick where the member trained and outlined where they rested, then "11 TRAINED". The art shrinks before the cover does, so every cover stays 2:3 at every width.
- **Phones:** below 37.5rem the cover becomes a 5rem miniature (the same cover zoomed down) beside the project title, with the one-liner, facts and links running full width underneath.
- **Optional extras, screen only:** a project may add a short description (body text), highlights as square navy bullets like the entries, plates (see below) and a muted note under its links (label type, Muted Slate), for example that a free-plan demo takes time to wake. Print and Present mode leave them out, so every project prints and presents with the same fields.

### Plates
Screenshots of a project, set like the plates in a book, after the one-liner. The wide shot comes first, then phone shots, side by side at one height (each image's flex-grow is its width-to-height ratio), up to 48rem wide. When the column is narrower than 30rem (a container query), the wide shot spans the row and the phones sit two across beneath it. Each image has a 1px Hairline border, square corners and no shadow, and one caption in muted Cabin 500 (0.9375rem) sits under the row. Images are WebP sized for their largest display at 2x, lazy-loaded, with `width` and `height` set so nothing shifts, and every one has alt text. Plates never print.

### Demo
A project's live site, opened on the page. After the links sits a secondary small button, "Try it on this page", beside a muted note (Cabin 500, 0.9375rem, Muted Slate) that says where the site loads from. Pressing it puts the site in a frame below, the full width of the text column and clamp(32rem, 75vh, 44rem) tall, with a 1px Hairline border, square corners and no shadow, like a plate. The button then reads "Close the board" (or the project's own words) and removing the frame unloads the site. Nothing loads until the visitor asks, so the page makes no outside requests on load. Demos never print, never appear in Present mode and are absent without script.

### Present Mode (signature)
A native modal dialog that rebuilds the projects as full-screen tri-band slides:
- **Bars:** a navy top bar shows the cartouche, name, slide label, count and Close. A navy bottom bar shows Previous, a segmented progress rule, Full screen and Next.
- **Slides:** a title slide (name, role and the project count), one slide per project and a contact slide. A project without screenshots keeps the centred cover: title, one-liner, three facts across and the hardest part, links.
- **Screenshot slides:** a project with plates leads with them. Below 64rem the slide stacks the title and one-liner, the screenshots, then the facts and links. From 64rem the text takes a left column (24rem, 30rem from 80rem) with the title at up to 3.75rem, the one-liner at 1.1875rem, and the facts stacked in a single column at 1rem with 0.875rem labels. The screenshots fill the right column as one row that shares a height, as tall as the stage allows. The row's width follows from that height and the shots' width-to-height ratios, so it never crops. Each shot is a button with a 2.25rem navy zoom badge in its lower-right corner, and under the row a muted line reads "Select a screenshot to see it full size." From 1366 × 768 up, no project slide scrolls.
- **Viewer:** a second modal dialog that opens over Present mode with the same navy top and bottom bars. The top bar names the project and "Screenshot N of M", with Zoom (a toggle, filled when on) and Close; below 30rem both are icon-only. The paper stage shows one shot as large as fits. Zoom, or a click on the image, doubles it and keeps the clicked point under the pointer; a mouse drags it around, and touch screens scroll it. The bottom bar carries Previous, the alt text as a centred caption in On-Band Mist, and Next, with the caption on its own row below 48rem. ← and → move between shots, except on a zoomed shot with focus on the stage, where they scroll it. Esc closes the viewer first and returns focus to the shot that opened it.
- **Controls:** arrow, Page, Space, Home and End keys, Escape to close, and a `#present` deep link. The stage between the bars is focusable, with its focus ring drawn inside it, so a keyboard can scroll a slide that is taller than the screen and has no links. The hint beside the Present button names the keys; on a touch screen it reads "Full screen walkthrough, one project per slide." instead.
- **Motion:** slides slide 24px over 320ms.

### Proof Mode (signature)
A Proof toggle in the masthead (a labelled button from 64rem, a square icon button in the bar below it) and "See the proof" in the colophon lays a printer's proof over the live page:
- **Guides and ruler:** fixed column guides at the wrap edges and the grid's column edges, with a ruler under the masthead naming each span in pixels (Margin, Column, Gap).
- **Marks:** dashed boxes with chips on the name, pitch, a hero button, every section title, the first lede, a fact label, the first entry and project titles, the first project cover, the skills legend and the contact email. Each chip gives the face, weight and size/leading ("Cabin 700 · 46/48 px"), the measure in `ch` where it matters, a touch-target height for the button, and the rendered WCAG contrast rounded down with its grade.
- **Rhythm:** section padding is hatched and dimensioned in pixels at the right edge of the wrap.
- **Proof sheet:** a fixed panel (a bottom sheet below 40rem) with the screen, grid, fonts loaded, contrast pass count and lowest ratio, HTML weight (with its compressed size when served compressed), font files and other requests, load time, largest paint and layout shift, element and script counts, and the visitor's theme and motion settings. It opens expanded only on screens of at least 1200 × 800.
- **Behaviour:** turning proof on reveals all content and unsticks section titles so marks hold still. Marks rebuild on resize, font load and theme change. Esc or Close turns proof off (an open menu or presentation takes Esc first), and `#proof` deep-links into it. Print never shows it.
- **Motion:** guides draw downward over 700ms, staggered 70ms, and marks fade in over 300ms; nothing moves under reduced motion.

### Colophon Imprint
After load, the colophon adds one line written in the visitor's browser: the local time and date, the HTML file's size, the load time and the number of text elements that pass WCAG AA. Nothing in it is hard-coded.

### Link Preview Card
`og-image.png`, 1200 × 630, is the series cover laid sideways. A 72px navy band carries the cartouche and "Portfolio and résumé" in On-Band Mist. The white panel sets the name in Display type (88px, 82% width, balanced over two lines), the Role line, the 3px × 64px series rule and one serif line in Muted Slate, beside the first three project covers at 170px wide. An 84px navy band closes it with the location, the graduation year and the site's address. It uses the light theme only, and the gutters stay at 64px so crops lose nothing.

### Contents Leaders
Skills are set like a book's contents page: a 2px navy-underlined group heading, then each skill with a dotted leader running to its evidence in muted Cabin: the project or course where it was used, such as "HITTRACK, Barangay". There are no self-rated levels. A legend beneath the groups says what the right-hand column means; on screen it also lists the professional skills.

### Entries
Experience and education read like a CV. Dates sit in tabular lining figures in a margin column, then the title and organisation, a muted meta line and square navy bullets.

## Do's and Don'ts

### Do:
- **Do** open sections with the 3px × 2.5rem series rule above a Cabin headline, and nothing else above it.
- **Do** use full-bleed navy bands to open and close the page and to frame covers and slides.
- **Do** keep every control at least 44px tall with a visible 3px focus outline (white on navy, navy on paper).
- **Do** keep motion to reveals and state changes: 200ms for hover, 400ms rise of 12px for scroll reveal, and none at all under `prefers-reduced-motion`.
- **Do** number projects ("No. N") only because the series order carries meaning: strongest first.
- **Do** measure instead of asserting: every number in proof mode and in the colophon imprint is computed in the visitor's browser and rounded down, never typed in.

### Don't:
- **Don't** add a second hue, a gradient or gradient text to the published page; the series has one colour, and proof red lives only in proof mode.
- **Don't** use shadows, glass, blur or rounded corners; separate with bands, hairlines, rules and space.
- **Don't** put a label or kicker above a heading; the series rule is the only element that sits there.
- **Don't** lay projects out as a grid of equal cards with tech pills; they are numbered covers with facts.
- **Don't** put a screenshot on a cover; covers are drawn in the series colours, and screenshots go in the plates.
- **Don't** hide content until it animates in; the page must read completely with no script and no scrolling.
