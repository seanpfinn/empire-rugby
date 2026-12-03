# Empire Rugby — redesign proposal

[![Empire Rugby social preview: every club lights up across a night map of NY, NJ and CT as the headline 50+ clubs, three states, one union lands, the 2026 national titles scroll by and the mobile tab bar rises](og/og-preview.gif)](og/og-video.mp4)

<sub>Social preview video, 1200×630 at 60 fps. Click for the full-quality mp4.</sub>

A single-file concept homepage for **Empire GU Rugby**, the USA Rugby Geographical Union for New York State, Northern New Jersey and Connecticut. The live site sits at **xplorer.rugby/empire** (Rugby Xplorer, a hosted platform), while the union's own domain **empire.rugby** still serves an abandoned 2021 site.

## Concept

**There's a light on near you.** Empire's whole job is in its first sentence: rugby for 50+ clubs across three states. So the page's set piece is a night map of the footprint where every club switches on like a floodlight, west to east from Buffalo to Montauk, while a counter runs to 50+ and a searchlight sweeps up from Manhattan (a nod to the Empire State Building in the crest). The same map comes back as the **club finder**: pick Upstate NY, Metro NY, New Jersey or Connecticut (the regions the union already uses for High Performance), filter by men's or women's sides, and the matching clubs stay lit while the rest dim.

The 2026 season is told as **stadium scoreboards** (Old Blue's D1 and Syracuse's D3 national finals, Old Blue's Club 7s title, the Women's D2 and D3 championships), and the site is reorganized around **who's visiting** — play, run a club, referee, coach — instead of the platform's Info / Competition / Discipline dropdowns.

**Page order:** map hero → at-a-glance band → 2026 season (scoreboards, President's quote, coming up) → start here (role tabs) → find a club (map + list) → competition (15s, 7s route, High Performance) → news → about & board → FAQ → contact by topic → footer.

**Carried over from the live brand:** the crest (traced from the site's 1000px PNG), the black/white palette and the black header, the site's Futura (FuturaMaxi) carried as **Jost**, and the union's own phrases ("governing body and driving force behind the growth of rugby…", "manages and fosters rugby for more than 50 men's and women's clubs"). The floodlight amber is the one added color.

## Audit summary (live site, December 2026)

1. **Two homes, and Google can find the wrong one.** `empire.rugby` still serves a 2021 site ("No Fixtures Available", the 2021 AGM, COVID-era competition plans) while the current site lives on a vendor path, `xplorer.rugby/empire`. → Point `empire.rugby` at the current site (or 301 it) so the brand domain and search results agree.
2. **No description, and shares credit the wrong union.** `description`, `og:description` and `twitter:description` are empty on every page checked; the title is "Home |  Empire" (double space, no "Rugby", no region); `twitter:site`/`creator` are **@rugbycomau** (Rugby Australia, the platform default); the favicon is a generic platform icon. → Full metadata, OG video/image, Empire icons, JSON-LD.
3. **Volunteers' personal emails are published in bulk.** The men's and women's club directories list ~100 personal Gmail/Yahoo/AOL addresses in plain text; the High Performance page lists two directors' personal Gmail addresses and three "TBD" rows. → Route through role addresses (the union already has 11) and club pages; the redesign shows no personal addresses.
4. **"Register" and "Find a club" leave Empire.** The homepage Register card goes to `myaccount.rugbyxplorer.com.au` (an Australian domain) with no explanation; Find a Club goes to USA Rugby's generic `play-rugby-today` page, even though Empire lists its own 46 club pages lower down. → A real club finder on the homepage and a labeled registration step.
5. **The club grid has no names.** 23 empty `<h4>` headings in the homepage club grid; club link labels are raw slugs ("bayonne-rugby", "montclair 2", "Brooklyn Rugby woMen", "12th rock"). Names also conflict between pages ("Old Maroon Essex" vs "Old Maroon Bronx RFC"; "Mohawk Valley" vs "Utica Shockers"). → One clean, named list.
6. **Navigation is hover-only dropdowns.** Info holds nine items; bylaws and policies open as raw CloudFront PDFs with UUID filenames; the About page lists officers, but the Director of High Performance named in news (Dean Hottum) isn't on it.
7. **Contact is one line.** "Email us at info@empire.rugby", although the About page lists role addresses for men's, women's, sevens, referees, community, governance and administration. → Contact by topic.
8. **Generic hero.** The homepage leads with a stock-style image of two models in black kit over a skyline, in a year with three national titles and two regional champions. → Lead with the union's footprint and its real results.
9. **Accessibility:** the viewport sets `maximum-scale=1`, which blocks pinch-zoom (WCAG 1.4.4); empty headings; news images with empty alt text; footer is just "2026" and three icon-only social links. → This build: **0 axe violations** at 1440 and 390px.

## What's in the redesign

- Map hero (inline SVG from US Census state outlines, 41 club lights), counter, searchlight sweep, "I want to… Play / Run a club / Referee / Coach" chips that open the matching tab.
- At-a-glance band: July 2012 · 50+ clubs · 3 states · 4 regions · 3 national titles in 2026.
- 2026 season scoreboards, President Dannish Patel's quote, and "Coming up": Women's Selects at the Mary Graham All-Star Tournament (Dec 5–6, with a computed "in N days / this weekend / played" label), the Atlantic Super Regional (May 1–2), 2027 Summer 7s hosts.
- Start here: four role tabs (`role=tablist`, arrows/Home/End, `hidden` panels, tallest panel reserved, horizontal orientation on phones) with real links.
- Find a club: region and side filters (`aria-pressed`), `aria-live` count, map pins dim/glow, scrollable list with each club's Empire page link(s). Barracks Rangers has no pin (location unknown).
- Competition: 15s formats, the 2026 7s route (Binghamton → Rockaway Point → Danbury → Saratoga), High Performance regions and U23 Selects.
- News (4 latest, dated), About (merger timeline, board and leadership with role addresses, bylaws/policies), 7-question FAQ (matches JSON-LD), contact by topic, socials.
- **Mobile tab bar** (≤980px): crest · Clubs · Season · Email · **Register** pill; scroll-spy on Clubs, Season and Contact; rises after load, visible through the footer, hidden on desktop.

## Spacing & performance

- Tokens 8/12/16/24/32/48/64px; section padding `clamp(64px,9vw,112px)`; `--lh-body:1.65`, `--track-label:.12em`.
- Fonts: **Jost** 500/700/800 (display, the brand's Futura), **Instrument Sans** 400–600 (body), **Big Shoulders Display** 700/800 (scoreboard numerals, labels), **Newsreader** italic 500/600 (accents, quote).
- One `backdrop-filter` (sticky header), one rAF scroll handler, map geometry shared through one `<symbol>`, no blend modes.
- Load sequence: header → headline lines rise from padded masks → lede, CTAs, chips → map card springs in → club lights ignite west to east with the counter → searchlight sweep → tab bar rises. Gated on `load` + `fonts.ready` + 250ms (4s fallback); reduced motion shows the final state; no JS shows everything.
- Phones: chips, scoreboards, coming-up cards, club list, competition and news become snap-scrolling swipe rows.
- Verified at 1440/390/360: no horizontal overflow, no console errors, axe 0 violations, no targets under 24px, tab bar visible at every scroll position, one scroll-spy item per mapped section.

## Notes before launch

- **Crest:** traced from the site's PNG. Replace with the union's master vector (`<symbol id="brand-logo">`, `logo.svg`, `favicon.svg`, icons).
- **No photos used.** The site's hero looks like stock or AI imagery and its news images are graphics; swap in real match photography if the union has rights to it.
- **No invented claims.** Every fact is from the live site and its news posts. Confirm: Old Blue's Men's Club 7s title is from 2026 (counted in "3 national titles"); club regions and pin locations (placed by club name: Genesee, Lansdowne, Old Maroon and 12th Rock especially); men's/women's sides (from the directories); whether Mohawk Valley and Utica Shockers are the same club; Barracks Rangers' location.
- Register links to the Rugby Xplorer dashboard the live site uses; confirm that's the right destination for new players.
- Newsletter (Constant Contact) link omitted; add it back with the union's opt-in URL.

## Files

`index.html` · `logo.svg` · `favicon.svg` · `apple-touch-icon.png` · `icon-192.png` · `icon-512.png` · `site.webmanifest` · `og/og-video.mp4` · `og/og-image.jpg` · `og/og-preview.gif` · `og/og-video.html`

## Social preview & metadata

Live: https://empire-rugby.vercel.app

`og:url` and the canonical point at the deploy URL until launch, so Facebook and LinkedIn show this preview instead of re-scraping the old site. **At launch, find-and-replace the deploy URL with the real domain** in `index.html`, then run it through the Facebook Sharing Debugger.
