---
version: 1
slug: "index-html"
primary_target: "index.html"
related_targets: []
---

# Surface brief: index.html (personal hiring portfolio + résumé)

Mode: persuade. Visitor: recruiter or hiring manager on a 30-second desk-side scan. Second visitor: the owner presenting projects on a screen-share.
Job: know who, what role, what level, see the projects working, then email or save the résumé. Proof: four projects with screenshots, test counts, live and repo links; dated experience.
Constraints: fixed section order; SVG icons only; light and dark modes plus a toggle; 2-page print résumé on A4 and Letter (print stays a plain résumé, not the world); JSON-LD; 0 axe-core violations; self-hosted fonts only; no invented facts.
Owner request (11 December 2026): new colours, a modern look, the projects far more exposed. The Non-Fiction Series world is replaced.
Approved comp: .impeccable/mocks/a-route.png (with a-route.html), the route-board mockup the owner chose on 11 December 2026 over b-exhibit and c-concourse.
Unresolved: LinkedIn handle and the Contact "open to" line are still placeholders (HITTRACK's dates were dropped on 12 December 2026; its Experience row reads "Capstone project"). The painted display face needs a self-hosted OFL font (owner to approve the download); until then the stack falls back to Rockwell and Georgia.

## Direction contract

THESIS: The portfolio as a Manila jeepney seen from the front: the owner's name is the route signboard, the projects are the stops on the route placard, and the windshield shows the stop you chose. It refuses the category default (dark dev hero, gradient glow, 3-up card grid with tech pills) and the old centred paperback cover.

OWN-WORLD: Brushed stainless-steel ground (#DDE2E6 by day, #15191E by night) with panel seams. Signboard navy #0B2B70 with sign-painter yellow #FFC72C lettering outlined in jeepney red #D52B1E and dropped in a hard shadow, set in a heavy slab, skewed 7°. Livery pinstripes red, yellow and blue (#1F4FC2). White cardboard route placards with ink rows. Windshield panes in black rubber frames. Cabin for UI and route codes (condensed), Source Serif 4 for reading text. Yellow marks only the active stop and the primary action. The primary button (Email me) carries the lettering's hard drop, 3 px, the only control that does. Placard stop names are printed in Cabin condensed, not painted: the painted face is for signboards only.

STORY: The signboard says who; the placard lists the four projects as stops and the windshield shows one working; the bumper gives the role, pitch, Email me and the résumé. Lower sections keep the steel ground, each opening on a painted title over the pinstripes; each project opens on its own signboard with its route number.

FIRST VIEWPORT: Ink strip nav (LJA ring, links, Résumé, Proof, theme). Full-bleed signboard: name in painted slab up to 5.25rem, route "WEB ⇄ MOBILE / VIA FEU TECH · MANILA" right. Pinstripes. Windshield across the wrap: left pane the active project's screenshot with a tag (No., name, See project, Live, Source); a 14px pillar; right pane a tilted white placard listing the four stops, the active one yellow, and a red call-out circle with that project's headline number. Bumper: role, pitch, Email me (primary, yellow), Download résumé, and a white plate "LJA 2027 / GRADUATING · MANILA".

FORM: Route-board system, candidate 4 of 7 on the ordered list; seed:89d974e70c23415e. Raises: from the event display, choosing a stop isolates it and dims the rest; from the orienteering map, yellow is reserved for the active stop and the primary action; from the build-instruction book, each stop carries a 1:1 call-out of its one number. Signature interaction: the stops are tabs; selecting one swaps the windshield with a short wipe, arrow keys move along the route. Motion grammar: the wipe, a 12px rise on entering view, nothing else; reduced motion removes both.

FINISH: unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance
