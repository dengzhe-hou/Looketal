# SO-Arena Results Board — Style Reference

> A race-day results board in a quiet newsroom, with an ink serif headline carrying one wine and one blue italic word, a top-six results card pinned beside it, and a two-tone ring that spells out the arena's full name when you come near.

**Theme:** light

Values come from a headless Chrome render at 1440×900 (`tools/computed_style.py`, computed styles, loaded fonts, first-viewport color share), the 1440×900 and 1440×2700 captures from `tools/snap.py`, full-page captures at 1440, 768 and 375, width probes at 1024 and 1280, DevTools probes of the opened wordmark, the "System One" popover, a chart tooltip, the model drawer and forced hover states, and a render with `prefers-color-scheme: dark`, which changes nothing because the page declares `color-scheme: light` and has no dark rules. `site.css`, `app.js`, `data.js` and `data/arena.json` were fetched with curl, and the repository README and `assets/img/logo.svg` through the GitHub API. The page is a hand-written static site with no build step. One stylesheet built on CSS custom properties sets the look, and `app.js` draws the hero board, every chart, the leaderboard and the drawers from `data.js` as inline HTML and SVG. Instrument Serif, Inter and JetBrains Mono are self-hosted woff2 files (Latin subsets from Google Fonts). The wordmark is inline SVG made of Fraunces glyph outlines, so it is not text.

## Overview

A white page, 9,290px tall at 1440, of which the last 459px are empty (see Do's and Don'ts). A 61px white sticky bar carries a small two-tone ring and "SO-Arena" on the left, seven grey monospaced uppercase anchors, and three icon links (Paper, GitHub, Dataset) on the right. Under it, faint wine and blue radial washes tint the top of the hero, and a black serif wordmark "S◯-Arena", about 480px wide inside a 788px SVG, is centred, its O a thick ring split into a blue and a red arc. The hero below is two columns in a 1200px container. On the left sits a three-line Instrument Serif title at 54px in near-black ink, with "capability" in wine italics, "reliability" in blue italics and "System One" quietly underlined, then four small icon tags with dotted underlines, one line of authors, a mono footnote line, and a row of one black and three outlined buttons. On the right sits a white card with a 14px radius and a soft shadow listing the top six System One models, each with a round logo, a wine score bar with an orange GPT-6 Luna tick, a thin grey latency bar and tabular numbers. A full-width row of four key-result tiles between hairlines closes the first screen, each with a large serif number and a small bar chart. Seven numbered sections follow, each opened by a mono kicker ("01 — AT A GLANCE"), a 48px serif heading and a right-aligned lead. They hold two scatter-chart panels, a 22-row sortable leaderboard, a robot demo of the two reliability tests with a ranking chart, a tabbed domain-gap chart, the benchmark steps with a domain table and a scoring formula, three dark code cards and a BibTeX box. Sections are separated only by 104px of white. Almost every box is a white or #f7f7f4 panel with a 1px #e7e6e0 hairline and a 12px radius (the board uses 14px).

## First Viewport

Color share (1440×900, 8-color quantize): white #ffffff 63.1%; pale blue-white #f7f9fa 9.5% (the blue wash on the right and the board's near-white edges); light grey #eeedee 6.9% (hairlines, bar tracks, the segmented-control track and the board shadow anti-aliased together); pale rose-white #fcfafa 6.5% (the wine wash on the left); near-white #fdfdfd 6.0%; mid grey #8f8d94 5.7% (title, wordmark, ring, text and bars anti-aliased together); near-whites #fffffe 1.8% and #feffff 0.5%. Sampled wash pixels are #f9f1f3 at (172, 62) and #f0f5f9 at (1324, 105). The wine and blue accents are too small to form clusters of their own.

Anatomy in DOM order. `.wrap` is `width: min(1200px, 100% - 48px)`, so the column runs x=120–1320.

1. **Nav bar** (`header.nav`, sticky, top 0): 0–61, white, 60px row (`.nav-in`, flex, gap 28px) plus a 1px bottom border that is transparent at the top and #e7e6e0 once `scrollY > 8`.
   - **Brand** (`a.brand`): x=120, y=17.2, 105.9×25.6. A 22px ring mark (two arcs, #2e76c9 and #c63f5d) and "SO-Arena" in Inter 16px / 650, letter-spacing −0.16px, #0f1216, 9px apart.
   - **Anchors** (`nav.nav-links`, 8px left margin, gap 2px): seven links x=262–874, y=15, each 30px tall. JetBrains Mono 12px / 500, line-height 12px, letter-spacing 0.72px, uppercase, #5d646c, padding 9px 10px, radius 6px.
   - **Icon links** (`div.nav-end`, `margin-left: auto`, gap 6px): "Paper" at x=1053, "GitHub" at x=1138, "Dataset" at x=1229.5–1320, y=12.2, 35.6px tall. Inter 13.5px / 500 #2d3238 with 15px line icons, padding 7px 10px, radius 6px.
2. **Hero** (`section.hero`, from y=61, padding-top 48px): `::before` paints two washes over its top 560px (see Surfaces).
3. **Wordmark** (`div.hero-logo`, margin −8px 0 26px, flex centred): inline SVG 788×109 at x=326, y=101. At rest only "S◯-Arena" shows. The S is 58×84 at x=479, y=110.5, the ring 97px across at x=550, y=104, and "-Arena" 302×69 at x=659, y=125. Gap 26px.
4. **Hero grid** (`div.hero-grid`): y=236, columns 640.6px and 503.4px with a 56px gap, `align-items: center`, 451.5px tall (the board sets the height). The text column is 349.3px tall, so it is centred at y=287.1–636.4.
   1. **Title** (`h1`): Instrument Serif 54px / 56.16px, letter-spacing −0.81px, #0f1216, left-aligned, three lines at y=287.1–455.6 ("Benchmarking the *capability* / spectrum and *reliability* of / System One models"). "capability" is italic #a83a52, "reliability" italic #2c6aa8, and "System One" (`span.s1`) carries a 1.5px rgba(15, 18, 22, .22) underline with an 8.64px offset. Gap 22px.
   2. **Highlights** (`ul.hl`, flex-wrap, gap 8px 18px): y=477.5, one 21.6px row. Four items in Inter 13.5px / 500 #2d3238, each with a 16px line icon (stroke 1.6) in #796f50, #61847a, #8f6556 and #2c6aa8, and a dotted 1.5px rgba(15, 18, 22, .3) underline with a 3.78px offset. Gap 26px.
   3. **Authors** (`p.authors`): y=525.1, Inter 14.5px / 23.2px #0f1216, five names on one line, `*` and `†` superscripts at 10.5px #5d646c. Gap 4px.
   4. **Author note** (`p.authors-note`): y=552.3, JetBrains Mono 11.5px / 16.1px, letter-spacing 0.23px, #5d646c ("* Equal contribution · † Corresponding author"). Gap 28px.
   5. **Buttons** (`div.cta`, gap 10px): y=596.4, 40px tall. "View the leaderboard →" 198.2px (dark), then "Paper ↗" 91.6px, "Code ↗" 88px and "Dataset ↗" 104px (outlined) at x=328.2, 429.8 and 527.8.
   6. **Board** (`div.board`, right column): x=816.6, y=236, 503.4×451.5. Header 61px (y=237–298) with the "TOP SYSTEM ONE MODELS" label at y=260.5 and a 168.3×34 segmented control at x=1134.7, y=251. Six 55.6px rows from y=304 to 637.5 (6px list padding). Footer bar y=643.5–686.5.
5. **Key results** (`div.kres`, margin-top 40px): y=727.5, a 1px #e7e6e0 rule above and below, four 300px tiles at y=728.5–960.5 (the first without left padding). The big numbers sit at y=750.5, the tile headings at y=802.5 and the first mini-chart rows at y=840.5. The viewport ends inside the mini charts, and the hero ends at y=961.4.

## Tokens — Colors

| Name | Value | Token | Applies to (rendered elements) |
|---|---|---|---|
| Paper | #ffffff | `--bg` | page, nav bar, board, chart panels, tables, outlined buttons, step cells, run cards, tooltip, popovers, drawer |
| Ink | #0f1216 | `--ink` | body text, title, section headings, brand, wordmark letters, dark button fill, pressed filter chip, score values, "R" symbol tile, switch track when on |
| Ink 2 | #2d3238 | `--ink-2` | icon links, highlight tags, section leads, table cells, chart point labels, mini-chart values, step text, BibTeX code, copy-button text |
| Muted | #5d646c | `--muted` | nav anchors, mono kickers and table headers, author note and superscripts, model meta lines, legends, notes, panel subtitles, board footer, inactive tabs, Luna line in the dot strip |
| Faint | #737a81 | `--faint` | chart tick labels, row chevrons, the " →" after tile headings, search icon, hover border of outlined buttons, chips and the BibTeX copy button |
| Soft | #f7f7f4 | `--soft` | board footer, hover fill of anchors, icon links, board rows and key-result tiles, reliability demo strip, score box, BibTeX box, domain strip, question pictures |
| Soft 2 | #f1f0eb | `--soft-2` | segmented-control and tab tracks, bar tracks (board, table, mini charts, race, drawer), domain-bar tracks, highlight-tag hover, "Details ›" pill |
| Line | #e7e6e0 | `--line` | board, panel, table, step, run-card, BibTeX and formula borders, table row rules, key-result rules and dividers, scrolled nav border, footer rule, image-logo rings |
| Line 2 | #d8d7cf | `--line-2` | outlined-button, filter-chip, search, info, replay, close and copy-button borders, chart axes, dot-strip track |
| Capability | #a83a52 | `--cap` | "capability" italics, score bars in the board, table, mini charts and drawer, System One race bar, "dropped", robot antenna tip; hero wash at 7% |
| Reliability | #2c6aa8 | `--rel` | "reliability" italics, reliability bars and ranking chart (0.85 opacity), "N" symbol tile, focus ring, link hover, tooltip "Click for details", the fourth highlight icon; hero wash at 7% |
| Stability | #3d7fbf | `.sym.s` | "S" symbol tile |
| System Two | #b0652d | `--s2` | GPT-6 Luna tick on score bars, GPT-6 reference bars (0.5 opacity in the table), System Two diamonds, "GPT-6 Luna 79.68" in the domain strip, GPT-6 race bar |
| Latency | #8b9299 | `--lat` | thin latency bars in the board, latency meters in the table, "Slowest open" mini bar, latency key |
| Good | #2f7d57 | `--good` | verdicts in the demo ("Correct", "Same answer"), "kept", check marks, copied state of copy buttons |
| Copied Border | #a9d3bb | `.copy.ok` | border of a copy button after copying |
| Verdict Badge | #e3f1e9 | demo SVG | 16px circle behind the verdict check |
| API Amber | #d4a24e | `API` in `app.js` | closed-API diamonds in charts and legends |
| Size 0.4B | #9fd0c8 | `SIZE` in `app.js` | smallest open-weight dots and initials avatars |
| Size 4B | #6fb5ad | `SIZE` | 4B dots and avatars, hybrid ring in the legend |
| Size 9B | #3f8f8f | `SIZE` | 9B dots |
| Size 27B | #2b6474 | `SIZE` | 27B dots and initials avatars ("K") |
| Size 31B | #1d3f55 | `SIZE` | 31B dots and initials avatars ("KL", "S") |
| Semantic | #4b79a5 | family color | semantic-domain bars, family squares, key-result dots |
| Knowledge | #5f9668 | family color | knowledge-domain bars, squares, dots |
| Safety | #ad5563 | family color | safety-domain bars, squares, dots |
| Evidence | #c0904a | family color | evidence-domain bars, squares, dots |
| Agent | #7a69a8 | family color | agent-domain bars, squares, dots |
| Gap Wine | #8e2c43 | `G1` in `app.js` | GLiDE (27B) bars in the domain-gap chart and question pictures |
| Gap Pink | #dba1ae | `G2` in `app.js` | StartLux Instant (4B) bars in the domain-gap chart |
| Ring Blue | #2e76c9 | logo SVG | blue arc of the wordmark ring and the nav mark |
| Ring Red | #c63f5d | logo SVG | red arc of the wordmark ring and the nav mark |
| Highlighter | #ffe38a | `.s1` | marker band behind "System One" on hover or focus |
| Spotlight | rgba(12, 14, 18, .11) | `.spot` | edge of the radial dimming around "System One" while its popover is open |
| Dark Hover | #262b31 | `.btn-dark:hover` | dark button fill and border on hover |
| Code Background | #14171b | `.run pre` | command blocks |
| Code Ink | #e8e6df | `.run pre` | command text |
| Option Ink | #1b2129 | `.op`, robot SVG | option-block outline, letters and picked fill, robot body |
| Robot Face | #2b3442 | robot SVG | robot visor |
| Robot Eyes | #9fd4ff | robot SVG | robot eyes |
| Removed Option | #c4c8cd | `.op.gone` | dashed outline of a removed option |
| Labels Icon | #796f50 | inline style | "Verified labels" icon |
| Tiers Icon | #61847a | inline style | "Difficulty tiers" icon |
| Sandbox Icon | #8f6556 | inline style | "Agent sandboxes" icon |
| Reference Row | #fcfbf8 | `.lb.flat tr.ref td` | GPT-6 Sol and GPT-6 Luna rows in the table |
| Row Hover | #fafaf8 | `.lb tr:hover td` | table row hover |
| Chart Grid | #efeee9 | `.chart .grid line` | chart gridlines |
| Explainer Panel | #f4f4f0 | `.hv .pn` | "Other benchmarks" panel in the highlight-tag popovers |
| Switch Track | #d6d5ce | `.sw-t` | "Ranked view" switch when off |
| New Tag | #285f9e on #e3ecf7 | `.tag.new` | "NEW" tag after Gemini Decision 1 |
| Selection | #bcd2ea | `--rel-mid` | text selection |

Declared but not visible: `--api` #c08a2c (charts take #d4a24e from the script), `--rel-soft` #e9f0f8, and `--cap-soft` #f7eaed, whose only use (`.step .flow span.no`) is reset to no background by a later rule. The tag colors for "API", "System Two" and "Auto" are declared but no tag of those kinds renders in the table.

## Tokens — Typography

| Family | Declared | Rendered (`fonts_loaded`) | Substitute |
|---|---|---|---|
| Display serif (title, section headings, panel titles, headline numbers, symbol tiles, option letters) | `--display`: "Instrument Serif", "Iowan Old Style", Georgia, serif | Instrument Serif 400 roman and italic, self-hosted. A narrow, high-contrast display serif with a tight fit; 54px sets "Benchmarking the capability" in about 530px | none needed (Instrument Serif on Google Fonts, `ital@0;1`) |
| Sans (body, controls, all numbers in rows) | `--sans`: "Inter", ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, Arial, sans-serif; `body { font: 400 15.5px/1.6 var(--sans); font-feature-settings: "cv11", "ss01", "ss03" }` | Inter variable 400–700, self-hosted. Rendered weights 400, 500, 550, 600, 650, 700; the render keeps a double-storey a | none needed (Inter on Google Fonts) |
| Mono (kickers, nav, table headers, ticks, code) | `--mono`: "JetBrains Mono", ui-monospace, SFMono-Regular, Menlo, Consolas, monospace | JetBrains Mono variable 400–600, self-hosted. Rendered 400 and 500 | none needed (JetBrains Mono on Google Fonts) |
| Wordmark (SVG paths, not text) | README: "glyph outlines of Fraunces" | a heavy, soft-serif Fraunces with ball terminals on a and r. The weight and optical size cannot be read back from outlines; a width comparison against Fraunces 600–900 at opsz 72–144 fits several pairs, so heavy (700–900) is inferred | Fraunces on Google Fonts if the mark must be redrawn, otherwise reuse the SVG |
| Info glyph | `.info`: italic 600 11px Georgia, serif | Georgia (system) | Georgia |

`fonts_loaded`: Instrument Serif 400 and 400 italic, Inter 400–700, JetBrains Mono 400–600. Every rendered family is on Google Fonts, so no `font_fit.py` comparison was needed.

| Role | Selector | Size / weight / line-height | Color |
|---|---|---|---|
| Title | `.hero h1` | Instrument Serif `clamp(34px, 3.75vw, 54px)`, 54px / 400 / 56.16px at 1440, letter-spacing −0.81px (−.015em) | #0f1216 |
| Title italics | `h1 em`, `h1 em.r` | same, italic | #a83a52, #2c6aa8 |
| Brand | `.brand` | Inter 16px / 650 / 25.6px, −0.16px | #0f1216 |
| Nav anchor | `.nav-links a` | JetBrains Mono 12px / 500 / 12px, 0.72px, uppercase | #5d646c; #0f1216 when hovered or current |
| Icon link | `.ext` | Inter 13.5px / 500 / 21.6px | #2d3238 |
| Highlight tag | `.hl li` | Inter 13.5px / 500 / 21.6px | #2d3238 |
| Authors | `.authors` | Inter 14.5px / 400 / 23.2px; `sup` 10.5px | #0f1216; superscripts #5d646c |
| Author note | `.authors-note` | JetBrains Mono 11.5px / 400 / 16.1px, 0.23px | #5d646c |
| Button | `.btn` | Inter 14px / 550 / 22.4px | #0f1216; white on the dark button |
| Kicker label | `.label` | JetBrains Mono 11.5px / 500 / 14.95px, 0.92px (.08em), uppercase | #5d646c |
| Board name / meta | `.board-list .who b`, `.who span` | Inter 14px / 600 / 22.4px; 12px / 400 / 19.2px | #0f1216; #5d646c |
| Board rank | `.board-list .rk` | Inter 12.5px / 500, tabular | #5d646c |
| Board score / latency | `.board-list .v`, `.v.lat` | Inter 14px / 600 tabular; 11.5px / 500 tabular | #0f1216; #5d646c |
| Segmented button | `.seg button` | Inter 12.5px / 550 / 20px | #0f1216 selected, #5d646c otherwise |
| Key-result number | `.kr .big` | Instrument Serif 40px / 400 / 40px, −0.4px; `small` 20px; arrow Inter 26px | #0f1216; #5d646c |
| Key-result heading | `.kr h3` | Inter 15px / 650 / 24px, −0.075px, plus " →" | #0f1216, arrow #737a81 |
| Mini-chart label / value / caption | `.mr`, `.mv`, `.kcap` | Inter 12px / 400; 12px / 500 tabular; 11.5px | #5d646c; #2d3238; #5d646c |
| Section heading | `h2` | Instrument Serif `clamp(34px, 3.6vw, 48px)`, 48px / 400 / 49.92px at 1440, −0.576px; `em` italic in the same ink | #0f1216 |
| Section lead | `.sec-lead` | Inter 16px / 400 / 25.6px | #2d3238 |
| Panel title | `.panel-head h3` | Instrument Serif 26px / 400 / 28.6px; 24px / 26.4px in the paired panels | #0f1216 |
| Panel subtitle | `.panel-head p` | Inter 13.5px / 400 / 21.6px | #5d646c |
| Chart tick | `.chart text.tick` | JetBrains Mono 11px / 400, 3.5px white halo | #737a81 |
| Chart axis title | `.chart .axis-t` | Inter 12px / 500 | #5d646c |
| Chart point label | `.chart text.lbl` | Inter 11.5px / 500, 3.5px white halo; top three 700 | #2d3238; top three #0f1216 |
| Legend, notes | `.legend`, `.note` | Inter 12.5px / 20px; 13px / 20.15px | #5d646c |
| Table header | `.lb thead th`, `.dtable th` | JetBrains Mono 11px / 500 / 13.2px, 0.66px, uppercase | #5d646c |
| Table model name / meta | `.lb .mcell b`, `small` | Inter 14.5px / 600 / 23.2px; 12.5px / 20px | #0f1216; #5d646c |
| Table score | `.lb .scell .num` | Inter 15px / 650 tabular (sorted column) | #0f1216 |
| Table reliability / latency | `.lb .c-n` | Inter 14px / 500 tabular | #2d3238 |
| Tag | `.tag` | JetBrains Mono 10px / 500, 0.4px, uppercase | #285f9e on #e3ecf7 |
| Domain strip | `.dsel .fam`, `.dsel b`, `.dsel .dm`, `.dsel .lu` | Mono 10.5px / 500 uppercase; Instrument Serif 20px / 22px; Inter 13px; Mono 12.5px / 500 | #5d646c; #0f1216; #5d646c; #b0652d |
| Demo scene heading | `.scene2 .sh` | Inter 14px / 650 / 22.4px | #0f1216 |
| Option letter | `.op` | Instrument Serif 20px italic | #1b2129 |
| Symbol tile letter | `.sym` | Instrument Serif 15px italic | #ffffff |
| Domain-gap group | `.gap-c h4` | Instrument Serif 20px / 24px | #0f1216 |
| Step number | `.step .big` | Instrument Serif 52px / 52px, −0.52px | #0f1216 |
| Step heading / caption | `.step h3`, `.step .big-cap` | Inter 16px / 650 / 25.6px; 13px / 20.8px | #0f1216; #5d646c |
| Domain table cell | `.dtable td`; `.num`; `.src` | Inter 13.5px / 21.6px; JetBrains Mono 13px; Inter 12.5px | #2d3238; #2d3238; #5d646c |
| Code | `.run pre` | JetBrains Mono 11.2px / 19.04px, −0.112px | #e8e6df on #14171b |
| BibTeX | `.bib pre` | JetBrains Mono 13px / 22.1px | #2d3238 |
| Tooltip | `.tip`, `b`, `.m`, `.tip-cta` | Inter 12.5px / 18.75px, name 650; values JetBrains Mono 12px; CTA 11.5px / 600 | #0f1216; #2c6aa8 for the CTA |
| Drawer name / big values | `.dr-body h2`, `.kv b` | Instrument Serif 36px / 37.44px; 30px / 30px | #0f1216 |
| Footer | `.foot p`, `.foot nav a` | Inter 13px / 20.8px; 13.5px / 21.6px | #5d646c; #2d3238 |

## Tokens — Spacing & Shapes

| Element | Radius | Border | Shadow |
|---|---|---|---|
| Board | 14px | 1px #e7e6e0 | `0 1px 2px rgba(15, 18, 22, .04), 0 8px 24px rgba(15, 18, 22, .06)` (`--shadow`) |
| Chart panel, table box, steps, domain table, run card, BibTeX box, demo strip, score box | 12px (`--r`) | 1px #e7e6e0 | none |
| Formula box, domain strip, tooltip, KV grid in the drawer | 10px | 1px #e7e6e0 | tooltip only: `0 12px 32px rgba(15, 18, 22, .14)` |
| Popovers ("System One", highlight tags) | 12px | 1px #e7e6e0 | `0 18px 50px -12px rgba(15, 18, 22, .28), 0 2px 6px rgba(15, 18, 22, .06)` |
| Drawer | 0 | left 1px #e7e6e0 | `0 24px 60px rgba(15, 18, 22, .16)` (`--shadow-lg`); backdrop rgba(15, 18, 22, .28) |
| Button | 8px | 1px #d8d7cf; dark 1px #0f1216 | none |
| Segmented control | track 8px, buttons 6px | none | selected `0 1px 2px rgba(0, 0, 0, .08), 0 0 0 1px rgba(0, 0, 0, .04)` |
| Filter chip | 999px | 1px #d8d7cf | none |
| Search field | 8px | 1px #d8d7cf | none |
| Anchor, icon link | 6px | none | none |
| Code block | 9px | none | none |
| Copy button | 6px in run cards, 7px on BibTeX | 1px #d8d7cf | none |
| Info button | 50% (17px) | 1px #d8d7cf | none |
| Option block | 10px | 1px #1b2129 (1.5px declared, 1px at 1×) | `0 3px 0 rgba(15, 18, 22, .14)`; picked `0 3px 0 rgba(15, 18, 22, .3), 0 0 0 5px rgba(27, 33, 41, .08)` |
| Symbol tile | 6px (22px tile), 4px (16px tile in tabs) | none | none |
| Model avatar | 50% (26px in the board, 28px in the table) | image logos 1px #e7e6e0 | none |
| Bar meter | 3px (6px tall), 4px (8px drawer bars) | none | none |
| Domain bar | 2px | none | none |
| Tag | 4px | none | none |

## Layout Metrics

- **Container**: `.wrap { width: min(var(--wrap), 100% - 48px); margin-inline: auto }` with `--wrap: 1200px`, and `min(1200px, 100% - 32px)` at ≤760px. At 1440 the column is 1200px at x=120–1320.
- **Hero**: padding-top 48px (a later rule overrides the 72px base and the 44px phone value, so it is 48px at every width). Wordmark margin −8px 0 26px. Nav 61 + 48 − 8 = 101 → wordmark 101–210, 26px → grid 236–687.5, 40px → key results 727.5–961.5.
- **Hero grid**: `minmax(0, 1.12fr) minmax(0, .88fr)`, gap 56px, so 640.6px and 503.4px. The text column (349.3px) is vertically centred on the 451.5px board.
- **Board**: head padding 14px 16px 12px (61px with its rule), list padding 6px 0, rows `26px 26px minmax(0, 1fr) 236px 10px` with a 10px gap and padding 7px 16px (55.6px tall). The 236px metrics cell is `minmax(0, 1fr) 58px` with a 12px column gap and a 9px row gap, so bars are 166px. Footer padding 11px 16px.
- **Key results**: `repeat(4, minmax(0, 1fr))`, 300px tiles, padding 22px 22px 20px (left 0 on the first), 1px #e7e6e0 dividers; mini rows `92px minmax(0, 1fr) 40px`, gap 8px, 19.2px tall, 8px apart.
- **Sections**: `.sec { padding: 104px 0 0 }` (76px at ≤760px); no borders. Head grid `1fr 1fr`, gap 40px, `align-items: end`, margin-bottom 32px; kicker 14px above the heading; lead `justify-self: end`, max 560px. At 1440 the sections start at y=961.4 (At a glance), 1816.3 (Leaderboard), 3537.2 (Reliability), 4768.1 (Domains), 6148.4 (Benchmark), 7508.3 (Evaluate) and 8053.1 (Cite); the footer runs 8602.7–8831.3 after a 112px margin.
- **At a glance**: two 590px panels, gap 20px, panel head padding 20px 22px 0 with a 14px gap, chart column padding 8px 22px 16px; SVG charts 544×490.
- **Leaderboard**: toolbar 32px + 14px, domain strip 46px + 10px, table box 1200×1318.2 (40.2px header, 22 rows of 58px), keys 14px below. Columns at 1440: rank 68.5, model 220, score 356.7, by domain 202.8, reliability 160, latency 190. Header cells stick at `top: 60px` under the nav.
- **Reliability**: demo strip 1200×210.4 in three 399.3px cells (padding 22px 24px 20px, gap 14px, stage 206×96), key row 16px below (centred, gap 10px 28px), ranking panel 20px below, 1200×697.8.
- **Domains**: one 1200×1115.5 panel; tabs, then the question picture in a #f7f7f4 box (margin 2px 22px 8px, padding 12px 16px 8px, radius 12px, 720px SVG), then rows `230px minmax(0, 1fr)` with a 18px gap and 1px rules.
- **Benchmark**: steps strip 1200×270.2 (three cells, padding 26px 24px), domain table 20px below (616.3px, 11 rows), score box 20px below (padding 26px 28px, two 555px columns, gap 32px).
- **Evaluate**: `repeat(3, minmax(0, 1fr))`, gap 16px, 389.3px cards, padding 18px 18px 16px, gap 12px inside.
- **Footer**: border-top 1px #e7e6e0, padding 32px 0 48px, `justify-content: space-between` with wrap; at 1440 the 739px link row wraps under the 520px paragraph.
- **Drawer**: fixed right, `width: min(620px, 100%)`, head 61px (padding 14px 20px), body padding 22px 24px 40px, KV grid 2×2 with cells padding 14px 16px, domain-bar rows `10px 110px minmax(0, 1fr) 46px`.

| Breakpoint | Gutter | Body size | Title / h2 size | Grid change |
|---|---|---|---|---|
| ≥1248px (incl. 1440) | (viewport − 1200)/2, 120px at 1440, 40px at 1280 | 15.5px | 54 / 48px at 1440; 48 / 46.08px at 1280 | two-column hero, four key-result tiles, paired charts, three-cell demo, steps and runs |
| 1081–1247px | 24px | 15.5px | 3.75vw / 3.6vw | same grids in a narrower column |
| 1001–1080px | 24px | 15.5px | 38.4 / 36.86px at 1024 | anchors fold into a 38px burger with a two-column drop-down; hero stacks (gap 40px, board full width); key results 2×2; paired charts and the demo strip stack |
| 761–1000px | 24px | 15.5px | 34 / 34px at 768 (title floor from 906px, h2 floor from 944px) | table drops the By-domain column and a domain `<select>` pill appears; family keys hidden; ≤900px hides the reliability and latency meters |
| 521–760px | 16px | 15px | 34 / 34px | icon links lose their labels (35×29); sections 76px; section heads, steps, runs, score box and key results stack; leaderboard rows become cards (`26px minmax(0, 1fr) auto`, about 86px tall) |
| ≤520px | 16px | 15px | 34 / 34px | buttons become a grid of three 109px cells under a full-width dark button (343px at 375) |

No width from 375 to 1440 scrolls the page sideways (scrollWidth equals the viewport). Rendered heights are 9,290px at 1440, 9,272 at 1280, 10,995 at 1024, 11,585 at 768 and 13,947 at 375, each including 459px of empty space after the footer.

## Components

- **Primary and outlined buttons**: 40px tall, padding 0 16px, radius 8px, Inter 14px / 550, gap 8px before a "→" or "↗" glyph. The dark one is #0f1216 with white text and a #0f1216 border (hover #262b31). The outlined ones are white with a 1px #d8d7cf border and #0f1216 text (hover border #737a81). Both press down 1px on `:active`.
- **Top-models board**: white card, 1px #e7e6e0, radius 14px, `--shadow`, overflow hidden. Header row with a mono 11.5px kicker and a segmented control (track #f1f0eb, padding 3px, radius 8px, two 80.2×28 buttons in Inter 12.5px / 550; a white thumb with radius 6px and the selected-button shadow slides between them over .22s `cubic-bezier(.2, .8, .2, 1)`). Each row: a right-aligned rank in Inter 12.5px / 500 #5d646c, a 26px round logo (image logos on white with a 1px #e7e6e0 ring at 82% size; others are initials in white Inter 9.36px / 650 on their size color), name and meta, a 6px #f1f0eb track with a #a83a52 fill (#2c6aa8 in Reliability mode) and a 3×12 #b0652d GPT-6 Luna tick at 0.8 opacity, the value in Inter 14px / 600, a 3px #8b9299 latency bar under it with an 11.5px value, and an 18px #737a81 "›" that turns #0f1216 and moves 2px right on hover. Rows fill #f7f7f4 on hover and open the drawer. Bars grow from 0 over .9s on load; on a mode switch rows slide to their new order (FLIP, .45s). The footer is #f7f7f4 with a 1px #e7e6e0 top rule, padding 11px 16px, Inter 12.5px #5d646c keys and a "Full leaderboard →" link in 600 #0f1216 (hover #2c6aa8).
- **Key-result tile**: a link block with a 40px Instrument Serif number (20px #5d646c suffix, 26px Inter #5d646c arrow between ranks), a 15px / 650 heading followed by " →" in #737a81, a 17px info button at top 24px, right 22px, then two or three mini bar rows (6px #f1f0eb tracks with #a83a52, #b0652d, #8b9299 or #2c6aa8 fills) and an 11.5px #5d646c caption. The fourth tile is a dot strip instead: a 1px #d8d7cf line from "−50" to "+10" (JetBrains Mono 10.5px #5d646c), eleven 9px dots in the family colors with a 1px white ring, a 1px #5d646c line at 0 labelled "Luna" in 10.5px / 600 #2d3238. Hover fills the tile #f7f7f4 and turns the heading #2c6aa8.
- **"System One" term**: underlined 1.5px rgba(15, 18, 22, .22); on hover or focus a #ffe38a band from 58% to 92% of the line height sweeps in over .4s, the underline fades, the page dims with `radial-gradient(ellipse var(--rx) var(--ry) at var(--x) var(--y), transparent 55%, rgba(12, 14, 18, .11) 100%)`, and a 360px popover opens 10px below the title (white, 1px #e7e6e0, radius 12px, padding 16px 18px 14px, popover shadow). It holds a mono kicker, a 14px #2d3238 definition and a two-row race (`112px minmax(0, 1fr) 68px`): a #a83a52 bar fills in 113ms for GLiDE and a #b0652d bar in 2.698s for GPT-6 Luna on 6px #f1f0eb tracks, with "thinking…" until the time appears.
- **Highlight tag**: icon plus label with a dotted underline; hover or focus gives a #f1f0eb fill (radius 7px, padding 3px 8px with matching negative margins) and opens a 436px popover (327px tall for "Difficulty tiers", same frame and shadow as the "System One" popover, padding 15px 18px 14px) placed under the tag. It holds a mono kicker, an animated SVG of two equal panels, "OTHER BENCHMARKS" on #f4f4f0 and "SO-ARENA" on white outlined in the tag's icon color with small robots, then a 13.5px #2d3238 paragraph and a 12.5px / 600 #0f1216 "→" link (hover #2c6aa8).
- **Chart panel**: white, 1px #e7e6e0, radius 12px; optional tab row (the segmented control, tabs with 16px symbol tiles) above an Instrument Serif title and a 13.5px #5d646c subtitle. Charts are inline SVG: #efeee9 gridlines, #d8d7cf axes, JetBrains Mono 11px #737a81 ticks, open-weight models as circles in the size ramp (radius 4.2–7.6 by size) with a 1.5px white stroke, closed APIs as #d4a24e diamonds, GPT-6 as #b0652d diamonds, the hybrid model as a ring, and a dashed #2d3238 Pareto frontier. Labels carry a 3.5px white halo. Pointing at a dot fades the others to 0.35 and the labels to 0.5, strokes the dot 2px #0f1216, and shows the tooltip.
- **Tooltip**: fixed, white, 1px #e7e6e0, radius 10px, padding 10px 12px, max 260px, shadow `0 12px 32px rgba(15, 18, 22, .14)`. Name in 650, meta #5d646c, numbers in JetBrains Mono 12px, and a "Click for details" line in 11.5px / 600 #2c6aa8 above a 1px #e7e6e0 rule.
- **Leaderboard table**: toolbar of pill filter chips (30px, radius 999px, 1px #d8d7cf, Inter 12.5px / 500 #2d3238; pressed #0f1216 with white text), a "Ranked view" switch (34×20 track #d6d5ce, 16px white knob with `0 1px 3px rgba(15, 18, 22, .3)`, #0f1216 when on), and a 32px search field. Under it the #f7f7f4 domain strip names the current sort. Rows are 58px with 1px #e7e6e0 rules: rank, a 28px avatar with name and meta, a flexible 6px score bar with a 2px #b0652d Luna tick and the score, eleven domain bars (about 12px wide, up to 26px tall, 2px apart within a family and 7px between families, family colors at 0.8 opacity on #f1f0eb), an 84px 5px #2c6aa8 reliability meter, a 72px 5px #8b9299 latency meter, and a "›" at 14px from the right. GPT-6 rows sit on #fcfbf8 in #5d646c with bars at 0.5 opacity. Hover fills #fafaf8 and slides in a "Details ›" pill (#f1f0eb, Inter 10.5px / 600 #2d3238). Choosing a domain widens that column to 38% over .42s and swaps the eleven bars for one 8px bar.
- **Reliability demo**: a #f7f7f4 strip of three cells divided by 1px #e7e6e0. Each cell has a 14px / 650 heading with a 22px symbol tile (S #3d7fbf, N #2c6aa8, white Instrument Serif italic 15px), a 206×96 stage with 40px option blocks (white, 1px #1b2129, radius 10px, Instrument Serif italic 20px), a 28×34 robot (#1b2129 body, #2b3442 visor, #9fd4ff eyes, #a83a52 antenna tip) that walks under the blocks and hops, a picked block filled #1b2129, a removed block dashed #c4c8cd, and a 12.5px / 600 #2f7d57 verdict with a 16px #e3f1e9 check badge. The scenes replay on a loop while visible; a 30px pause button sits 14px from the top right.
- **Domain table**: 1px #e7e6e0 box, radius 12px; mono 11px headers with padding 12px 14px; cells padding 13px 14px; a 170px family column in Inter 13.5px / 600 #0f1216 with an 8px family square and a mono task count; numbers in JetBrains Mono 13px; sources in 12.5px #5d646c.
- **Score box**: #f7f7f4, 1px #e7e6e0, radius 12px, padding 26px 28px, a 16px / 650 heading and 14.5px #2d3238 text on the left, and a white formula card (1px #e7e6e0, radius 10px, padding 18px) with MathML at 20px on the right.
- **Run card**: white, 1px #e7e6e0, radius 12px; a mono kicker ("STEP 01 · GET THE DATA"), a #14171b command block (radius 9px, padding 14px 16px, JetBrains Mono 11.2px #e8e6df), a 13.5px caption with an info button. A "Copy" button (26px, min-width 78px, 1px #d8d7cf, radius 6px, Inter 12px / 500 #2d3238 on white) sits 12px from the top and 14px from the right (hover #0f1216 text and a #2d3238 border); after copying it shows a check and "Copied" in #2f7d57 with a #a9d3bb border for 1.5s.
- **BibTeX box**: #f7f7f4, 1px #e7e6e0, radius 12px, JetBrains Mono 13px / 22.1px #2d3238 with padding 22px 24px, a 30px "Copy" button (radius 7px, 1px #d8d7cf, Inter 12.5px / 550) 12px from the top right.
- **Info button**: 17px white circle, 1px #d8d7cf, an italic Georgia "i" in 600 11px #5d646c; hover or focus turns it #0f1216 with a #2d3238 border and shows its text in the tooltip.
- **Model drawer**: a 620px dialog sliding in from the right (.26s `cubic-bezier(.32, .72, 0, 1)` from 28px), white, 1px #e7e6e0 left border, `--shadow-lg`, backdrop rgba(15, 18, 22, .28). A 61px sticky head with a mono kicker and a 32px close button (1px #d8d7cf, radius 8px); the body shows a logo and a 36px serif name, a 13.5px #5d646c meta line, a 2×2 grid of 30px serif values with 12px captions, domain bars (8px #f1f0eb tracks, #a83a52 fills, a 2px #0f1216 median tick at 0.5 opacity, JetBrains Mono 12.5px / 500 values) and a tier grid of mono cells tinted with the wine color.
- **Wordmark**: inline SVG, letters #0f1216, ring two arcs #2e76c9 and #c63f5d. At rest it reads "S◯-Arena" with the ring turned −180°. When the pointer comes within 0.85 ring-widths of the ring's centre for 120ms (or on focus or tap) the S slides left, the letters of "ystem" and "ne" fade in one by one (delays 479–834ms), the ring turns to 0° over 1.15s `cubic-bezier(.65, 0, .35, 1)`, and white "CAPABILITY" and "RELIABILITY" lettering appears on the arcs after .8s, so it reads "System One-Arena" (about x=327–1110 at 1440). It closes when the pointer leaves the SVG box by more than 36px.
- **Section reveal**: `.rv` blocks start at opacity 0 and 14px down and ease in over .7s when 8% is visible; reduced motion disables every animation on the page.

## Page Modules

| Module | Present | How it is styled |
|---|---|---|
| Navbar | Yes | 61px white sticky bar with ring mark, mono uppercase anchors that light up for the current section, and three icon links |
| Wordmark | Present but non-standard | centred animated SVG that unfolds "SO-Arena" into "System One-Arena" |
| Title / authors | Yes | left-aligned 54px serif title with wine and blue italic words, one line of authors, a mono footnote |
| Affiliations | No (absent from the source) | only a "Correspondence:" email in the Cite section |
| Venue badge | No (absent from the source) | the paper is an arXiv preprint; the BibTeX is `@misc` with `eprint = {2611.15777}` |
| Link buttons | Yes | one dark "View the leaderboard →" and three outlined ("Paper ↗", "Code ↗", "Dataset ↗"), repeated as nav icon links |
| Highlights | Present but non-standard | four icon tags with dotted underlines that open animated explainers |
| Teaser | Present but non-standard | the top-six results card instead of a figure |
| Key results | Yes | four ruled tiles with serif numbers and mini bar charts |
| Abstract | No (absent from the source) | a one-sentence definition appears only in the "System One" popover |
| Results charts | Yes | two scatter panels, a tabbed reliability ranking, a tabbed domain-gap chart |
| Leaderboard | Yes | filterable, searchable, sortable table with domain bars and a detail drawer |
| Interactive demo | Yes | three-scene robot demo of option shuffling and a missing answer |
| Benchmark overview | Yes | three-step number strip, domain table, scoring formula box |
| Usage / code | Yes | three dark command cards with copy buttons |
| Video | No (absent from the source) | none |
| BibTeX | Yes | #f7f7f4 box with a Copy button |
| Footer | Yes | brand, a 13px results disclaimer, a link row |

## Adapting to Other Content

- **More authors**: keep the single Inter 14.5px paragraph in the 640.6px text column; each wrapped line adds 23.2px. Because the column is centred on the 451.5px board, about 102px (four extra lines) fits before the hero grid grows; beyond that the grid grows by the excess and pushes the key results down.
- **Affiliations**: add a JetBrains Mono 11.5px / 16.1px #5d646c line 4px under the authors, in the style of the author note, with 10.5px #5d646c superscript numbers; each line adds 20.1px to the text column.
- **A results table**: use the leaderboard recipe in the 1200px column: a 1px #e7e6e0 box with a 12px radius, 40px mono 11px uppercase header, 58px rows with 1px #e7e6e0 rules, Inter 14px / 500 tabular numbers, and 6px #f1f0eb meters filled #a83a52 for the main metric.
- **Long publication or news lists**: use the domain-table recipe (13.5px rows, padding 13px 14px, a 170px left column in 600 #0f1216, dates in JetBrains Mono 13px) inside a 12px-radius hairline box, newest first.
- **No leaderboard card**: keep the 503.4px right column and put a static teaser in a card with the same frame (white, 1px #e7e6e0, radius 14px, `--shadow`). A 16:10 image makes the card 503.4×315px, the 349.3px text column then sets the grid height, and the key results start at y=625.3 instead of 727.5.
- **No wordmark**: drop `.hero-logo`; the hero grid then starts at y=109 and the key results at y=600.5, and the 22px ring mark in the nav carries the identity.
- **No key results**: drop `.kres`; the hero ends at y=687.5 and the first section kicker lands at y=791.5.
- **No charts or demo** (a method paper): put each figure in the chart-panel frame (white, 1px #e7e6e0, radius 12px, head padding 20px 22px 0, body padding 8px 22px 18px), which gives a 1154px-wide image area at 1440, or two 544px areas in the paired 590px panels.

## Do's and Don'ts

- Do keep one color per meaning everywhere: #a83a52 for capability and score, #2c6aa8 for reliability, #b0652d for the System Two reference, #8b9299 for latency, and the five family colors for domains.
- Do set headline numbers in Instrument Serif (40px tiles, 52px steps, 30px drawer values) and every number in rows in Inter with tabular figures; keep JetBrains Mono for kickers, headers, ticks and code.
- Do keep boxes flat with 1px #e7e6e0 hairlines and a 12px radius; shadows belong only to the board, tooltip, popovers and drawer.
- Do keep the logo ring's #2e76c9 and #c63f5d for the wordmark and nav mark only; content uses the deeper #2c6aa8 and #a83a52.
- Don't leave a hidden absolutely positioned menu at the end of the body: the 463px domain menu (`.dock`, `visibility: hidden` but `display: flex`) adds 459px of empty scroll below the footer at every width.
- Don't use #737a81 for 11px text you need readable; the chart ticks reach 4.35:1 on white.
- Don't set 12.5px #b0652d text on #f7f7f4; "GPT-6 Luna 79.68" in the domain strip reaches 4.12:1. The white "S" on #3d7fbf reaches 4.21:1.
- Don't expect the board to show full names on phones; at 375 the name column is 85px and "KnowLine-31B", "Sieve-31B-v3" and "Gemini Decision 1" are cut with an ellipsis.

## Surfaces

White page and white sticky nav (`.nav { background: #fff }` overrides the earlier translucent rgba(255, 255, 255, .86) and .97 values, so the declared `backdrop-filter: saturate(1.6) blur(14px)` shows nothing). The hero's `::before` is 560px tall with `radial-gradient(600px 300px at 12% 0%, rgba(168, 58, 82, .07), transparent 70%), radial-gradient(700px 320px at 92% 8%, rgba(44, 106, 168, .07), transparent 70%)`, centred at (172.8, 61) and (1324.8, 105.8) on the page at 1440. White cards with 1px #e7e6e0 hairlines carry all content; #f7f7f4 marks secondary surfaces (board footer, demo strip, score box, BibTeX, domain strip, question pictures, hover fills); #f1f0eb is reserved for tracks; #14171b for command blocks. There is no dark theme: the page declares `color-scheme: light`, and a render with `prefers-color-scheme: dark` is identical.

## Imagery

No photographs. The signature graphic is the wordmark, Fraunces outlines with a two-tone ring that carries "CAPABILITY" and "RELIABILITY" when opened. Everything else is drawn by `app.js`: the board's bars, the scatter and bar charts, the domain bars, the robot and option blocks of the demo, small animated explainers in the highlight popovers and the question pictures in section 04. Model logos are 26–28px PNGs in white circles (the developers' marks), and models without a logo get initials on their size color. Icons are 15–16px line drawings stroked in `currentColor` or the highlight colors.

## Layout

A 1200px column throughout. The hero has a centred wordmark over two columns (title block left, board right), then a four-tile key-results row between hairlines. Seven numbered sections follow, each with a two-column head (kicker and serif heading left, lead right, bottom-aligned): paired chart panels, the full-width leaderboard, the demo strip with a ranking panel, the domain-gap panel, the benchmark strip with table and formula box, three code cards, and the BibTeX box. A ruled footer ends the content at 8,831px at 1440.

## Agent Prompt Guide

Quick colors: page #ffffff, text #0f1216, secondary text #2d3238, muted #5d646c, faint #737a81, hairline #e7e6e0, control border #d8d7cf, soft surface #f7f7f4, track #f1f0eb, capability #a83a52, reliability #2c6aa8, System Two #b0652d, latency #8b9299, good #2f7d57, code #14171b with #e8e6df text. Families #4b79a5, #5f9668, #ad5563, #c0904a, #7a69a8; size ramp #9fd0c8 → #1d3f55.

1. "Build a hero in a 1200px column on white: a 61px white sticky nav with a 22px two-tone ring mark (#2e76c9 and #c63f5d) and 'Name' in Inter 16px / 650, then seven JetBrains Mono 12px / 500 uppercase #5d646c anchors with 0.72px tracking. Below, two columns 1.12fr and .88fr with a 56px gap, vertically centred: on the left an Instrument Serif title at 54px / 1.04 with −0.81px tracking in #0f1216, one italic word in #a83a52 and one in #2c6aa8; 22px below, four Inter 13.5px / 500 #2d3238 tags with 16px line icons and dotted underlines; 26px below, authors in Inter 14.5px; then a JetBrains Mono 11.5px #5d646c note; 28px below, a 40px #0f1216 button with white Inter 14px / 550 text and radius 8px, and three white buttons with 1px #d8d7cf borders. Tint the top 560px with two 7% radial washes of #a83a52 at 12% 0% and #2c6aa8 at 92% 8%."
2. "Make a top-models card 503px wide: white, 1px #e7e6e0, radius 14px, shadow 0 1px 2px rgba(15, 18, 22, .04), 0 8px 24px rgba(15, 18, 22, .06). Header padding 14px 16px 12px with a JetBrains Mono 11.5px uppercase #5d646c label and a segmented control (#f1f0eb track, padding 3px, radius 8px, 28px Inter 12.5px / 550 buttons, the selected one white with radius 6px). Six rows on a grid of 26px, 26px, 1fr, 236px and 10px with padding 7px 16px: rank in Inter 12.5px #5d646c, a 26px round logo, name in Inter 14px / 600 over a 12px #5d646c meta line, a 6px #f1f0eb track with a #a83a52 fill and a 3×12 #b0652d reference tick, the score in Inter 14px / 600 tabular, a 3px #8b9299 latency bar with an 11.5px value, and a #737a81 '›'. Footer #f7f7f4 with a 1px #e7e6e0 top rule, Inter 12.5px #5d646c keys and a 600 #0f1216 'Full leaderboard →' link."
3. "Make a section head and a key-results row: a JetBrains Mono 11.5px / 500 uppercase #5d646c kicker '01 — AT A GLANCE' with 0.92px tracking, 14px above an Instrument Serif 48px #0f1216 heading, with a 16px Inter #2d3238 lead bottom-aligned at the right of a 1fr 1fr grid. For the results, four 300px tiles between 1px #e7e6e0 rules and dividers, padding 22px 22px 20px: a 40px Instrument Serif number with a 20px #5d646c suffix, an Inter 15px / 650 heading followed by ' →' in #737a81, two rows of 6px #f1f0eb tracks filled #a83a52 and #b0652d with Inter 12px labels, and an 11.5px #5d646c caption; on hover the tile turns #f7f7f4 and the heading #2c6aa8."

## Similar Pages

- In this gallery, `icml-2026-ssi-bench` and `iclr-2026-factuality-matters` also put a sortable leaderboard at the centre of a benchmark page, and `neurips-2026-m` pairs Instrument Serif with Inter and a card beside the title in a two-column hero.
- Benchmark sites built around a top-N results card and a row of headline numbers rather than a teaser figure; their styling was not checked here.

## Quick Start

```css
@import url("https://fonts.googleapis.com/css2?family=Instrument+Serif:ital@0;1&family=Inter:wght@400..700&family=JetBrains+Mono:wght@400..600&display=swap");
:root {
  --bg: #ffffff;
  --soft: #f7f7f4;
  --soft-2: #f1f0eb;
  --ink: #0f1216;
  --ink-2: #2d3238;
  --muted: #5d646c;
  --faint: #737a81;
  --line: #e7e6e0;
  --line-2: #d8d7cf;
  --cap: #a83a52;
  --rel: #2c6aa8;
  --s2: #b0652d;
  --lat: #8b9299;
  --good: #2f7d57;
  --api-mark: #d4a24e;
  --ring-blue: #2e76c9;
  --ring-red: #c63f5d;
  --highlighter: #ffe38a;
  --code-bg: #14171b;
  --code-ink: #e8e6df;
  --display: "Instrument Serif", "Iowan Old Style", Georgia, serif;
  --sans: "Inter", ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, Arial, sans-serif;
  --mono: "JetBrains Mono", ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
  --wrap: 1200px;
  --r: 12px;
  --r-sm: 8px;
  --title-size: clamp(34px, 3.75vw, 54px);
  --h2-size: clamp(34px, 3.6vw, 48px);
  --body: 15.5px;
  --shadow: 0 1px 2px rgba(15, 18, 22, .04), 0 8px 24px rgba(15, 18, 22, .06);
  --shadow-lg: 0 24px 60px rgba(15, 18, 22, .16);
  color-scheme: light;
}
body { margin: 0; background: var(--bg); color: var(--ink); font: 400 var(--body)/1.6 var(--sans); font-feature-settings: "cv11", "ss01", "ss03"; }
.wrap { width: min(var(--wrap), 100% - 48px); margin-inline: auto; }
.label { font: 500 11.5px/1.3 var(--mono); letter-spacing: .08em; text-transform: uppercase; color: var(--muted); }
```

## Provenance

- **URL:** https://lichenlillc.github.io/SO-Arena/
- **Paper:** SO-Arena: Benchmarking the Capability Spectrum and Reliability of System One Models, Lichen Li, Ziping Dong, Sicheng Feng, Qi Li, Xinchao Wang (Li and Dong equal contribution, Wang corresponding). Code github.com/holdrain/SO-Arena, dataset huggingface.co/SO-Arena.
- **Venue:** an arXiv preprint, 2611.15777, first posted 2026-11-11 (arXiv API `published` 2026-11-11T17:53:45Z; the page's BibTeX is `@misc` with `archivePrefix = {arXiv}`). It has not been accepted at a venue.
- **Selection reason:** added on the maintainer's suggestion (2026-11-20), outside the two-round design selection. As a preprint it falls outside the gallery's venue rules and was not judged in the design rounds.
- **Template credit:** none stated. A hand-written static page with no build step (README): one `site.css` built on custom properties ("the accent colours follow the paper's figures"), `app.js` rendering every section from `data.js`, self-hosted Instrument Serif, Inter and JetBrains Mono under the SIL Open Font License, and a wordmark drawn from Fraunces glyph outlines.
- **Evidence used:** `tools/computed_style.py` render at 1440×900 with screenshot color share; `tools/snap.py` captures at 1440×900 and 1440×2700; full-page captures at 1440, 768 and 375; DevTools probes of computed styles, layout boxes, widths 375, 768, 1024, 1280 and 1440, forced hover states, the opened wordmark, the "System One" popover, a chart tooltip, the model drawer, the element extending the page, and a `prefers-color-scheme: dark` render; `site.css`, `app.js`, `data.js` and `data/arena.json` via curl; README, font licence and `logo.svg` via the GitHub API; 2026-11-20.
