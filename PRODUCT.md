# Product

<!-- impeccable:product-schema 1 -->

> Written without the usual interview: the owner asked for the whole build to run unattended
> ("don't stop working until the project is done"). Facts quoted from the owner's brief are marked
> (brief). Everything marked (inferred) is an assumption to confirm. The owner's MY DETAILS block was
> left as the blank template, so no personal facts exist yet.

## Platform

web

## Stack

Static HTML/CSS/JS: one self-contained `index.html`, CSS and JS inline, no build step, no framework,
no dependencies. The brief allowed Google Fonts. The typefaces are now self-hosted in `fonts/`, so the page makes no third-party requests.

## Users

- **Recruiters and hiring managers** screening candidates for the owner's target role (brief: "a
  recruiter gives this 30 seconds"). Scene (inferred): at a desk during work hours, on a laptop or
  monitor, with the page open in one of many tabs next to an ATS and LinkedIn.
- **The owner, presenting their own projects** live in interviews and portfolio reviews (brief: "where
  i can display my projects for me to present that"). Scene (inferred): screen-sharing on a video
  call, or on a meeting-room display.
- **Machines**: search engines, AI assistants and applicant-tracking tools that read the page's
  structured data (brief: JSON-LD so they "read my details correctly").

## Product Purpose

A personal hiring site that is also the résumé. Success means the visitor knows within one viewport who
this is, what role they want and at what level. They should find proof (experience with numbers,
projects with live links) within seconds, and then contact the owner or download the résumé (brief).

## Positioning

Undecided. It depends entirely on the owner's real record, which has not been supplied. Target role
is assumed to be **front-end developer**, the first example in the brief's template (inferred).

## Operating Context

- Skimmed on desktop during screening; opened on phones from LinkedIn and email links (inferred).
- Shared as a link and previewed by Open Graph and Twitter cards (brief).
- Saved or printed as a one- or two-page PDF résumé through the "Download resume" control (brief).
- Projects are presented live by the owner, one project per screen (brief + inferred).

## Capabilities and Constraints

- Section order is fixed: hero (name, role, pitch, primary CTA) → about → experience → projects,
  strongest first → skills → education → contact. A sticky nav highlights the current section
  (brief).
- Light and dark modes, following `prefers-color-scheme` with a manual toggle (brief).
- Motion is a subtle scroll reveal only. Nothing may delay reading, and `prefers-reduced-motion`
  disables all of it (brief).
- Icons are inline SVG from Heroicons or Lucide. No emoji as icons (brief).
- Must hold at 375, 768, 1024 and 1440px, with no clipping at 200% zoom (brief).
- Undecided, pending from the owner: name, target role, location and remote preference, pitch,
  contact links, experience, projects, skills, education and certifications.

## Brand Commitments

- "Formal yet innovative" (brief, owner's words).
- One accent colour, used consistently (brief).
- No purple-to-pink gradients, no generic card grids, no stock hero blob shapes (brief).

## Evidence on Hand

None. No name, employers, dates, metrics, projects, links, photos, logos or certificates have been
supplied. Future work must not invent any of them. Every such slot ships as a visibly marked
placeholder until the owner fills it in.

## Product Principles

1. Legible and credible before clever. A hiring page loses if the reader has to work.
2. Proof over claims. Every experience bullet carries a number, and every project carries a link.
3. Built for the 30-second scan. Role, level and best proof are visible without scrolling far.
4. Projects are the centrepiece, and must work both as a skim and as a live presentation.
5. One source, many outputs: web page, printed résumé, link preview, structured data.

## Accessibility & Inclusion

WCAG 2.2 AA. Text contrast of at least 4.5:1 in both themes, visible focus on every interactive
element, full keyboard navigation, reduced-motion support, semantic landmarks and heading order, alt
text on every image, and readable at 200% zoom (brief).
