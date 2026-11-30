# WorldLeague Gold League Table — Style Reference

> A league table printed on old gold paper, with a black serif title whose O is a three-colour club badge and whose L holds a small robot, a five-row standings card pinned beside the headline, and the same match day replayed under floodlights when the house lights go down.

**Theme:** both

Values come from headless Chrome renders on 2026-11-30 at 1440×900 in both themes (`tools/computed_style.py` with `?theme=light-gold` and `?theme=black-gold`, computed styles, loaded fonts, first-viewport color share), the 1440×900 and 1440×2700 captures from `tools/snap.py`, full-page captures at 1440 (both themes), 1280, 1024, 768 and 375 (both themes at 375), DevTools probes of layout boxes and computed styles at each of those widths, forced pointer states (buttons, nav anchors, icon links, track tooltip, board name, leaderboard row, domain bar tooltip, scatter point readout, the "i" popover, the profile dialog, a domain-ranked table) and timed reads of the title animation. `index.html`, `site.css`, `site.js` and the five figure SVGs were fetched with curl, the repository tree, README and font licence through the GitHub API, and the arXiv record through the arXiv API. The page is a hand-written static site with no build step, adapted from the SO-Arena project page (the footer says so). One stylesheet built on custom properties sets both themes. A small inline script in `<head>` picks the theme before paint (`?theme=` first, then `localStorage` key `worldleague-theme`, then `prefers-color-scheme`), and `site.js` renders the board, the four finding plots, the leaderboard cells, the tooltips and the profile dialog. Instrument Serif, Inter and JetBrains Mono are self-hosted woff2 files (Latin subsets from Google Fonts). The wordmark is a set of SVG images (letter outlines and an embedded robot raster), so it is not text. Positions are document coordinates at 1440 unless stated, and the resting page state is the one after the title animation has played (about 1.5s after load).

## Overview

A warm off-white page (#fdfcf9), 6,033px tall at 1440. The whole hero, 1,619.5px tall, sits on a 165° gradient from straw gold #ead6a2 at the top left to the page color at 94%, and the 60px sticky bar floats over it with no fill until the page scrolls. The bar carries a 30px ring-and-L logo with "WorldLeague" in Inter 700, six grey JetBrains Mono uppercase anchors, and three 44px round icon buttons on the right (GitHub, a Hugging Face emoji, a moon or sun theme switch in gold). Under it a 624px SVG wordmark is centred. When the page loads it shows a round emblem (a green, blue and red ring around a gold L with a robot), then unfolds in 0.84s into "W◯rld League" in a heavy near-black serif, the ring becoming the O with "Shape", "Seek" and "Shift" lettered in white on its three arcs and the gold L keeping the robot. Below it a two-column hero holds, on the left, a one-line Instrument Serif title at 54.72px ("Benchmarking *Physical Agency*", the phrase in gold italics), three coloured-dot track links, a 16.64px intro paragraph, authors, an affiliation line and four buttons (one gold, three white). On the right a flat white card with a 12.8px radius lists the five leading systems in a plain table with mono numbers. A 896px demo video with a poster frame follows, then a row of four finding tiles between gold-grey rules, each with a large gold serif number and a small plot. Five sections follow on the plain page, each opened by a 49.68px serif heading (all but the first with a gold mono eyebrow above it): a filterable leaderboard with family groups and mini bar profiles, three track cards with a large task figure and a scoring note, the WorldHarness text-and-diagram block, three light code panels, and a BibTeX panel. A ruled footer credits SO-Arena and the music. In the black-gold theme every token switches: the hero becomes a dark umber gradient, panels go #111214 on a #090a0b page, gold lightens to #e4c177, and the wordmark letters take a satin-gold gradient.

### Relation to SO-Arena

The footer reads "Project page adapted from SO-Arena", and the page is SO-Arena's structure re-dressed (SO-Arena is `arxiv-2026-so-arena` in this gallery, by the same lab).

- **Kept**: the self-hosted Instrument Serif, Inter and JetBrains Mono trio with the same licence file wording; a centred SVG wordmark above the hero whose O is a coloured ring; the hero split of 1.12 to .88 between a title column and a results card (SO-Arena's `minmax(0, 1.12fr) minmax(0, .88fr)` grid, here flex bases `1.12 1 28rem` and `.88 1 22rem`, giving 720.4px and 566px with a 57.6px gap); a card footer reading "Ranked by …" with a "Full leaderboard" link; a row of four finding tiles between rules with a serif number, a sans heading and a Georgia italic "i" info button; mono uppercase nav anchors and kickers; a leaderboard with pill family filters, a view switch, a search field, a domain column with a domain `<select>` and per-row detail; three run cards with Copy buttons; a BibTeX panel; the 8px button radius; the wordmark ink, #0f1216 in both pages.
- **Changed palette**: SO-Arena's white page with wine #a83a52 and blue #2c6aa8 accents and #0f1216 ink becomes a warm #fdfcf9 page with a single gold accent (#795a17 light, #e4c177 dark), #242525 ink, #deddd6 hairlines, and three track colours (#1669a5, #00856c, #b61739) for WorldSeek, WorldShape and WorldShift.
- **Changed wordmark**: SO-Arena's "S◯-Arena" sits collapsed and opens into "System One-Arena" when the pointer comes near; WorldLeague plays the other way, starting as a round emblem and unfolding once on load (load + 650ms, 0.84s), replaying on mouse enter or click. Its ring has three arcs instead of two and a gold L with a robot is added.
- **Changed hero**: SO-Arena's two 7% radial washes on white and three-line 54px title with two coloured italic words become a full-hero gold linear gradient and a one-line 54.72px title with one gold italic phrase and tighter tracking (−.028em against −.015em). SO-Arena's four icon tags with animated explainers become three dot links with a plain text tooltip, and an intro paragraph is added. The primary button turns from #0f1216 to gold. The demo video and the finding tiles both move inside the hero gradient.
- **Changed board**: SO-Arena's 503px shadowed card (radius 14px) with six rows, logos, score and latency bars and a segmented control becomes a 566px flat card (radius 12.8px, no shadow) with a five-row table, JetBrains Mono numbers and two sortable header buttons, and no bars or logos.
- **Changed leaderboard**: rows group under VLM, VLA and WAM sub-headers by default, ranks restart in each group with a gold inset bar on each group's first place, each row has a family icon, a gold score gauge, six mini columns in three track colours and a green success gauge, and a centred modal dialog replaces SO-Arena's side drawer. SO-Arena's numbered section kickers ("01 — AT A GLANCE") and right-aligned leads become unnumbered gold eyebrows with the lead under the heading, and section spacing tightens from 104px to 93.6px. Dark command blocks become light code panels.
- **Changed themes**: SO-Arena declares `color-scheme: light` and has no dark rules. WorldLeague adds a complete "black-gold" theme with its own gradient, panel, gold and chart colours, a header switch that saves the choice, and a `?theme=` URL parameter.

## First Viewport

Color share (1440×900 at rest, 8-color quantize, light theme): straw #edddb2 16.2%, near-white #fefefe 15.9% (board, white buttons), cream #f5e9cb 15.3%, #f0e0b8 13.7%, #f2e5c2 13.0% (the gradient bands), dark umber #322d1e 11.5% (the top 144px of the video poster with title, wordmark letters and text anti-aliased together), pale cream #f7f0dc 9.3%, khaki #cabe9b 5.1%. Sampled gradient pixels are #ebd8a6 at (5, 62), #f1e2bb at (1435, 62), #f0e0b8 at (5, 400), #faf3e2 at (5, 1200) and #fcf9f1 at (5, 1600). The gold accents are too small to form clusters. The `computed_style.py` run read the snap.py capture, taken while the emblem was still showing, and gave nearly the same shares (#edddb3 16.3%, #fefefe 15.9%, #f5e9cb 15.3%, #f0e0b8 14.5%).

Black-gold theme (1440×900 at rest): umber #2a2820 21.8%, #2e2c26 20.7%, #302e28 17.6% (the gradient), board #111214 12.7%, #2d2920 7.8%, #333027 7.1%, #6d6653 6.6% (text, gold letters and poster anti-aliased), #23221c 5.8%. Sampled gradient pixels are #312f29 at (5, 62), #2e2c25 at (5, 400), #211f18 at (5, 1200) and #161511 at (5, 1600), with the page #090a0b from y=1619.5.

Anatomy in DOM order. `.wrap` is `width: min(84rem, 100% - 2 * clamp(1rem, 3vw, 3rem))`, so the column is 1344px at x=48–1392.

1. **Nav bar** (`header.site-header`, sticky, top 0, z-index 5): 0–60, transparent over the hero until `scrollY > 1`, then #fffefa with a `0 1px #deddd6` line (dark #0c0d0e and #30302e). Row `.nav-line`, min-height 60px, gap 23.2px.
   - **Brand** (`a.brand`): x=48, y=15, 136.3×30. A 30px WebLogo (ring and gold L) and "WorldLeague" in Inter 16px / 700, letter-spacing −0.56px, #242525, 8px apart.
   - **Anchors** (`nav.section-nav`, gap 1.28px): six links x=207.5–640, y=13.9, 32.2px tall. JetBrains Mono 12.32px / 500 / 17.86px, letter-spacing 0.49px, uppercase, #5d5e59, padding 7.2px 9.28px, radius 5px.
   - **Icon buttons** (`div.nav-tools`, `margin-left: auto`, gap 3.2px): three 44px circles at x=1253.6, 1300.8 and 1348, y=8. A 23px GitHub mark in #242525, a 27×25 Hugging Face emoji image, and the theme switch, a 21px moon (sun in dark) stroked 1.7 in #795a17.
2. **Hero** (`section.hero`, margin-top −60px, padding-top 60 + clamp(1.8rem, 3.4vw, 3.2rem) = 108.96px, no bottom padding): 0–1619.5, gradient background (see Surfaces).
3. **Wordmark** (`div.wordmark-stage`, `width: min(39rem, 66%)`, margin 0 auto 43.2px): SVG 624×114.6 at x=408, y=109, viewBox 1230×226 (scale 0.507). At rest the W runs about x=414–524, the ring x=522–616 and y=116–210, "rld" x=619–731, the gold L x=746–812 and "eague" x=816–1026, with the baseline near y=199. During the first ~1s it shows the emblem instead, about 106px across, centred near x=720. Gap 43.2px.
4. **Hero grid** (`div.hero-grid`, flex, wrap, gap 57.6px, `align-items: center`): y=266.8–662.7, 395.9px tall (the board sets the height). The copy column is 323px tall, so it is centred at y=303.3–626.3.
   1. **Title** (`h1`): Instrument Serif 54.72px / 56.91px, letter-spacing −1.53px, #242525, one line at y=303.3, 720.4px box. "Physical Agency" (`em`) is italic #795a17 from x=314.8. Gap 11.2px.
   2. **Track links** (`div.tracks`, flex, gap 8.8px 18.4px): y=371.3, 22.3px tall. "WorldSeek", "WorldShape", "WorldShift" in Inter 13.92px / 550 #242525, each after a 10.4px dot in #1669a5, #00856c or #b61739, gap 6.7px. Gap 16.8px.
   3. **Intro** (`p.intro`): y=410.4, three lines, Inter 16.64px / 26.62px #464237. Gap 21.6px.
   4. **Authors** (`p.authors`): y=511.9, Inter 15.36px / 24.58px #242525, three names, "†" in a 12.8px #795a17 superscript. Gap 2.9px.
   5. **Affiliation** (`p.affiliation`, flex, column-gap 0.8em): y=542.4, Inter 13.6px / 21.08px #5d5e59, "xML Lab · National University of Singapore" and "† Corresponding author". Gap 21.6px.
   6. **Buttons** (`div.actions`, gap 8px): y=585.1, 41.1px tall. "LeaderBoard" 118.4px (gold), then "Code" 89.4px, "WorldHarness" 150.6px and "Benchmark" 133px (white, with 17px GitHub marks or a 19×18 emoji) at x=174.4, 271.8 and 430.4.
   7. **Board** (`aside.board.panel`, right column): x=826, y=266.8, 566×395.9. Heading 53.2px (y=267.8–321), table header 34.7px, five 52.9px rows (y=355.6–620), footer 42.3px (y=619.4–661.7).
5. **Video** (`section#trajectories`, `max-width: clamp(40rem, 70vw, 56rem)`, padding-top 93.6px): from y=662.7; the 896×504 player sits at x=272, y=756.3–1260.3. The viewport ends inside it at y=900.
6. **Findings** (`section.key-results`, margin-top 38.4px): y=1298.7–1619.5, below the fold.

## Tokens — Colors

Values are light / black-gold.

| Name | Value | Token | Applies to (rendered elements) |
|---|---|---|---|
| Page | #fdfcf9 / #090a0b | `--page` | body, end stop of the light hero gradient, everything below the hero |
| Header | #fffefa / #0c0d0e | `--header` | nav bar once scrolled; also the `theme-color` meta in dark |
| Theme meta | #faf6eb | inline script | `theme-color` meta in light |
| Surface | #ffffff / #111214 | `--surface` | board, white buttons, chips, search field, table box, track cards, code panels, Copy buttons, popovers, tooltips, dialog |
| Soft | #faf9f6 / #191a1b | `--soft` | code-panel header bars, scoring box; in dark also the board and table headers and family rows |
| Pale | #fbf5e6 / #322a19 | `--pale` | hover fill of nav anchors, icon buttons and white buttons, current nav anchor, pressed "Minutes"/"Tokens" toggle |
| Ink | #242525 / #f3f1e9 | `--ink` | body text, title, section headings, brand, names, numbers in the table, white-button text, popover text |
| Muted | #5d5e59 / #bdbbb2 | `--muted` | nav anchors, affiliation, board header and footer, section leads, plot labels and ticks, info glyph, table foot, code notes, footer text |
| Gold | #795a17 / #e4c177 | `--gold` | title italics, superscript, links, eyebrows, primary button and pressed chip fill, board sort header and scores, finding numbers, Fable marks, Pareto line, track-card counts, theme switch, focus ring, "Download results (JSON)" |
| On Accent | #ffffff / #1d170c | `--on-accent` | text on the gold button and pressed chip |
| Hover Ink | #674608 / #f2dbab | `--hover-ink` | link and button text on hover, white-button hover text, board name hover |
| Accent Hover | #6e4d0a / #edd198 | `--accent-hover` | gold button fill on hover |
| Bright | #b38a35 / #cba14f | `--bright` | score gauges, scoring-box left rule; dark first-place inset bar |
| Line | #deddd6 / #30302e | `--line` | panel, chip, search, Copy-button and popover borders, board rules, tile dividers, footer rule, scrolled nav line, plot rails |
| Button Border | #d7d0bf / #30302e | `.button` | white button border (dark uses `--line`) |
| Findings Rule | #d8d1bd / #594624 | `.key-results` | top and bottom rule of the finding row (`--gold-rule` in dark) |
| Intro Ink | #464237 / #d0cec7 | `.intro` | hero intro paragraph |
| Body Copy | #514d44 / #d0cec7 | `.track-card ul`, `.harness-grid p`, `.scoring p` | card lists, harness and scoring paragraphs |
| Board Head Fill | #faf9f5 / #191a1b | `.leaders thead th` | board table header |
| Gold Panel | #302514 | `--gold-panel` (dark) | dark board heading fill |
| Gold Rule | #594624 | `--gold-rule` (dark) | dark board heading rule, dark finding-row rules |
| Board Head Ink | #d7c8aa | dark `.board-heading` | dark board heading text colour |
| Board Title Dark | #efd6a0 | dark `.board-heading h2` | "Leading Embodied AI systems" in dark |
| Table Head Fill | #f8f8f5 / #191a1b | `#results thead` | leaderboard header row |
| Table Head Ink | #625a4a / #bdbbb2 | `#results thead th` | leaderboard header labels, domain select |
| Sorted Head | #694b07 / #e4c177 | `th[aria-sort] button` | sorted leaderboard column label |
| Sort Arrow | #715310 | `::after` | "↓" after the sorted label (light) |
| Unsorted Arrow | #a0947a | `::after` | "↕" after the unsorted label (light) |
| Row Rule | #ebeae5 / #30302e | `#results td, th` | leaderboard row rules |
| Family Row | #ede7d7 / #191a1b | `.family-heading th` | "VLM", "VLA", "WAM" sub-header fill |
| Family Row Ink | #63522d / #bdbbb2 | `.family-heading th` | sub-header text |
| First Place | #fcf9ef / #261e11 | `.first-place` | first row of each group |
| First Place Bar | #d5a02c | `.first-place .pos` | 3px inset bar left of the light first-place rank |
| First Place Rank | #76500b / #e4c177 | `.first-place .pos` | "01" in each group |
| Rank | #686052 / #bdbbb2 | `#results td.pos` | other ranks |
| Row Hover | #f7f4ea / #28251e | `tr:hover` | leaderboard row hover |
| Meta | #696356 / #bdbbb2 | `.model-meta` | "VLM · 60 tasks" lines in the board and table |
| Gauge Track | #f0ebdf / #2c2c2b | `.gauge` | score and success gauge tracks, QA gauges |
| Success | #567a68 / #80a28e | `.gauge.success i` | success gauges in the table and the QA plot |
| Mini Track | #f0ede5 / #2c2c2b | `.mini-column` | six mini-column tracks per row |
| Seek Bar | #487da3 / #6d9fc1 | `[data-track=seek]` | Navigation and Grounding mini columns and gauges |
| Shape Bar | #558671 / #79a38d | `[data-track=shape]` | Geometry and Physics mini columns and gauges |
| Shift Bar | #a85768 / #c0828c | `[data-track=shift]` | Memory and Constraints mini columns and gauges |
| WorldSeek | #1669a5 / #6d9fc1 | `.seek` | hero dot, track-card dot, table-foot key |
| WorldShape | #00856c / #79a38d | `.shape` | same, for WorldShape |
| WorldShift | #b61739 / #c0828c | `.shift` | same, for WorldShift |
| VLM Icon | #876214 on #faf1d6, ring #e0d3ae / #d5bb83 on #37332a, ring #514938 | `.family-icon.vlm` | eye icon disc in VLM rows |
| VLA Icon | #356c5e on #e8f3ed, ring #c8ded3 / #98bdad on #283531, ring #40544b | `.family-icon.vla` | gripper icon disc in VLA rows |
| WAM Icon | #4f6488 on #edf1f7, ring #cfd9e6 / #a3b9d1 on #2a303a, ring #444d5a | `.family-icon.wam` | cube icon disc in WAM rows |
| Sol | #20756f / #78c4b5 | `--sol` | Sol leader dots, Qwen accent point in the scatter |
| Astra | #8c64a1 / #c4a1d3 | `--astra` | Astra leader dot |
| Peer | #8b8980 / #918e85 | `--peer` | non-leader dots, QA score gauges, scatter axes and dots, "Missed" outline, runtime guide |
| Arrival | #54829c / #82a5b6 | `--arrival` | "Arrived only" squares |
| Switch On | #8a641b / #8e7138 | `.group-toggle input:checked` | "Grouped view" switch track |
| Switch Off | #dfd6c2 / #454746 | `.group-toggle input` | switch track when off |
| Switch Border | #b7a987 / #66665e | `.group-toggle input` | switch border |
| Search Glyph | #7c715c | `.search-box::before`, `::after` | magnifier drawn in CSS (dark uses `--muted`) |
| Target Border | #ba8a2d | `.track-card:target` | track card reached by a hero link |
| Video Fill | #151410 | `.demo-player` | player background behind the poster |
| Selection | #26200e on #f5dfa5 | `::selection` | selected text |
| Backdrop | rgba(32, 28, 20, .65) | `dialog::backdrop` | dimming behind the profile dialog (`#201c14a6`) |
| Wordmark Ink | #0f1216 | `FullTitle.svg` `.word-ink` | "W", "rld", "eague" in light |
| Ring Green | #008570 | logo SVGs | "Shape" arc of the wordmark ring, nav and footer logos |
| Ring Blue | #0057a6 | logo SVGs | "Seek" arc |
| Ring Red | #c20027 | logo SVGs | "Shift" arc |
| Logo Gold | #cda027 | logo SVGs | the L in the wordmark, emblem and logos, ring outline strokes |
| Satin Gold | #c8ac77 → #ecdcba → #baa071 | `#satin-gold` gradient | wordmark letters in dark (stops 0, .42, 1) |
| Hero Gold | #ead6a2 → #f3e6c5 → #fbf6e9 | `--hero-background` | light hero gradient stops at 0, 32%, 67% (page at 94%) |
| Hero Umber | #312f29 → #2b2922 → #222019 → #151410 | `--hero-background` (dark) | dark hero gradient stops at 0, 38%, 70%, 100% |

Declared but not visible: the `.group-toggle` font (`500 .82rem` Inter) loses to `.controls > label` (`500 .77rem` JetBrains Mono, higher specificity), so "Grouped view" renders in JetBrains Mono 12.32px. `figcaption` styles have no element to style. The light `.board-heading` declares no fill, so the white card shows through.

## Tokens — Typography

| Family | Declared | Rendered (`fonts_loaded`) | Substitute |
|---|---|---|---|
| Display serif (title, section headings, finding numbers, card and harness headings, dialog name) | `--display`: "Instrument Serif", Georgia, serif | Instrument Serif 400 roman and italic, self-hosted. A narrow, high-contrast display serif; 54.72px sets "Benchmarking Physical Agency" in about 554px | none needed (Instrument Serif on Google Fonts, `ital@0;1`) |
| Sans (body, controls, headings in tiles and cards) | `--sans`: Inter, system-ui, sans-serif; `body { font: 1rem/1.6 var(--sans) }` | Inter variable 400–700, self-hosted. Rendered weights 400, 500, 550, 600, 650, 700 | none needed (Inter on Google Fonts) |
| Mono (nav, eyebrows, table numbers and headers, ticks, code) | `--mono`: "JetBrains Mono", ui-monospace, monospace | JetBrains Mono variable 400–600, self-hosted. Rendered 400, 500, 550, 600; the render shows slashed zeros | none needed (JetBrains Mono on Google Fonts) |
| Wordmark (SVG paths and a raster robot, not text) | `FullTitle.svg`, `FormalLogo.svg` | a heavy, low-contrast bracketed serif with ball terminals on a and g and a wide W. Compared by eye with Fraunces 900 / opsz 144, Fraunces 800 / opsz 72, Playfair Display 900 and DM Serif Display, it is closest to Fraunces 800 at opsz 72 (inferred; the repository does not name it) | Fraunces on Google Fonts if the mark must be redrawn, otherwise reuse the SVGs |
| Info glyph | `.finding-info summary::before`: italic 600 .65rem Georgia, serif | Georgia (system) | Georgia |

`fonts_loaded`: Instrument Serif normal and italic, Inter 400–700, JetBrains Mono 400–600. Every rendered text family is on Google Fonts, so no `font_fit.py` comparison was needed.

| Role | Selector | Size / weight / line-height | Color |
|---|---|---|---|
| Title | `h1` | Instrument Serif `clamp(2.5rem, 3.8vw, 3.6rem)`, 54.72px / 400 / 56.91px at 1440, letter-spacing −1.53px (−.028em) | #242525; `em` italic #795a17 |
| Brand | `.brand` | Inter 16px / 700 / 25.6px, −0.56px | #242525 |
| Nav anchor | `.section-nav a` | JetBrains Mono 12.32px / 500 / 17.86px, 0.49px, uppercase | #5d5e59; #795a17 on #fbf5e6 when hovered or current |
| Track link | `.tracks a` | Inter 13.92px / 550 / 22.27px | #242525 |
| Intro | `.intro` | Inter 16.64px / 400 / 26.62px | #464237 |
| Authors | `.authors` | Inter 15.36px / 400 / 24.58px; `sup` 12.8px | #242525; #795a17 |
| Affiliation | `.affiliation` | Inter 13.6px / 400 / 21.08px | #5d5e59 |
| Button | `.button` | Inter 14.08px / 600 / 22.53px | #242525; white on gold |
| Board title | `.board-heading h2` | Inter 16.8px / 600 / 21.84px, −0.42px | #242525 |
| Board header | `.leaders thead th` | Inter 12.16px / 550 / 19.46px | #5d5e59; sorted #795a17 |
| Board name / meta | `.leader-name button`, `.model-meta` | Inter 14.56px / 600 / 19.36px; 12px / 400 / 16.2px | #242525; #696356 |
| Board rank / numbers | `.leaders tbody td:first-child`, `td.numeric` | JetBrains Mono 12.96px; 13.44px | #5d5e59; score #795a17, success #242525 |
| Board footer | `.board-foot` | Inter 12.8px / 400 / 20.48px; link 600, underlined | #5d5e59; #795a17 |
| Finding number | `.finding-value` | Instrument Serif `clamp(2.35rem, 3.3vw, 3.1rem)`, 47.52px / 1 at 1440 | #795a17 |
| Finding caption | `.finding-value small` | Inter 13.12px / 400 / 17.71px; second line muted | #242525; #5d5e59 |
| Finding heading | `.key-results h2` | Inter 16px / 600 / 21.6px, −0.4px | #242525 |
| Plot text | `.finding-plot` | Inter 12px / 16.2px | #5d5e59 |
| Plot values | `.qa-reading > span:last-child` | JetBrains Mono 10.56px | #242525 |
| Scatter tick / label | `.scatter-tick`, `.scatter-point span` | JetBrains Mono 9.92px / 1; Inter 10.88px / 550 | #5d5e59; #242525 |
| Axis toggle | `.efficiency-controls button` | Inter 11.04px / 14.9px | #5d5e59; pressed #795a17 on #fbf5e6 |
| Popover text | `.finding-info > div`, `.point-readout` | Inter 12.48px / 18.1px | #242525 |
| Eyebrow | `.eyebrow` | JetBrains Mono 12.32px / 500 / 17.86px, 0.49px, uppercase | #795a17 |
| Section heading | `.section-head h2` | Instrument Serif `clamp(2.25rem, 3.45vw, 3.25rem)`, 49.68px / 400 / 53.65px at 1440, −1.39px | #242525 |
| Section lead | `.section-head > p:last-child` | Inter 16px / 400 / 25.6px | #5d5e59 |
| Chip | `.family-chips span` | Inter 13.6px / 550 / 19.72px | #242525; pressed white |
| View switch label | `.controls > label` | JetBrains Mono 12.32px / 500, 0.49px | #242525 |
| Search | `.search-box input` | Inter 13.6px | #242525 |
| Table header | `#results thead th` | JetBrains Mono 11.52px / 550 / 16.13px, 0.63px, uppercase | #625a4a; sorted #694b07 |
| Family row | `.family-heading th` | JetBrains Mono 12px / 600 | #63522d |
| Table rank | `#results td.pos` | JetBrains Mono 13.6px | #686052; first #76500b |
| Table name / meta | `.model-name`, `.model-meta` | Inter 14.72px / 600 / 19.87px; 12px / 16.2px | #242525; #696356 |
| Table value | `.metric-value` | Inter 14.4px / 700 / 23.04px, tabular | #242525 |
| Table foot | `.table-foot` | Inter 12.8px / 20.48px | #5d5e59; download link #795a17 |
| Domain tooltip | `#domain-tip` | Inter 12.96px / 19.44px, tabular; current row 650 | #242525; current #795a17 |
| Track tooltip | `.track-preview` | Inter 13.6px / 19.72px; `strong` 600 | #5d5e59; #242525 |
| Card heading | `.track-card h3`, `.harness-grid h3` | Instrument Serif 26.4px / 31.68px | #242525 |
| Card list | `.track-card ul` | Inter 16px / 25.6px, `strong` 700 | #514d44 |
| Card count | `.track-card > small` | Inter 13.44px / 21.5px | #795a17 |
| Scoring heading | `.scoring h3` | Instrument Serif 29.6px, −0.83px | #242525 |
| Code panel title | `.code-panel h3` | Inter 15.52px / 700 / 24.83px | #242525 |
| Copy button | `.code-panel button` | Inter 13.28px / 500 | #242525 |
| Code | `code` | JetBrains Mono 13.12px / 20.99px | #242525 |
| Code note | `.code-panel p` | Inter 13.76px / 22.02px | #5d5e59 |
| Dialog name | `.dialog-head h2` | Instrument Serif 32px / 34.56px | #242525 |
| Footer | `.footer p` | Inter 13.44px / 21.5px | #5d5e59; links #795a17 |

## Tokens — Spacing & Shapes

| Element | Radius | Border | Shadow |
|---|---|---|---|
| Board, track card, code panel, task figure, harness figure, dialog | 12.8px (.8rem) | 1px #deddd6 | none |
| Leaderboard table box | 10.88px (.68rem) | 1px #deddd6 | none |
| Video | 9.6px (.6rem) | none | none |
| Button | 8px (.5rem) | 1px #d7d0bf; gold 1px #795a17 | none |
| Track tooltip | 8px | 1px #deddd6 | none |
| Search field | 7.2px | 1px #deddd6 | none |
| Domain tooltip | 7.2px | 1px #deddd6 | `0 3px 12px #0002` |
| "i" popover, scatter readout | 6.4px | 1px #deddd6 | `0 3px 14px #0002` |
| Copy and Close buttons | 5.6px | 1px #deddd6 | none |
| Nav anchor | 5px | none | none |
| Axis toggle group | 4.8px | 1px #deddd6 | none |
| Gauge | 4px (5px tall; 3.8px in the QA plot) | none | none |
| Mini column | 2px (23.7×26.4) | none | none |
| Episode square, key square | 1px; 2px for the table-foot keys | none | none |
| Chip, view switch | 999px; 16px | 1px #deddd6; switch 1px #b7a987 | none |
| Icon button, family icon, dots | 50% (44px; 28.8px; 10.4px track dots, 8px and 4px plot dots) | family icons 1px rings | none |
| Scoring box | 0 | left 3px #b38a35 | none |
| Finding row | 0 | top and bottom 1px #d8d1bd, 1px #deddd6 dividers | none |
| First-place rank cell | 0 | none | `inset 3px 0 #d5a02c` (dark `inset 2px 0 #cba14f`) |
| Scrolled nav | 0 | none | `0 1px #deddd6` |

## Layout Metrics

- **Container**: `.wrap { width: min(84rem, calc(100% - 2 * clamp(1rem, 3vw, 3rem))); margin-inline: auto }`. At 1440 3vw is 43.2px, but the 1344px cap wins, so the column is x=48–1392. The gutter is 38.4px at 1280, 30.7px at 1024, 23px at 768 and 16px at 375.
- **Hero**: margin-top −60px under the sticky bar, padding-top 60 + clamp(1.8rem, 3.4vw, 3.2rem) = 108.96px, no bottom padding. Wordmark 109–223.6, 43.2px (clamp(1.8rem, 3vw, 2.7rem)), grid 266.8–662.7, video section 662.7 (93.6px padding) → player 756.3–1260.3, 38.4px, findings 1298.7–1619.5, which is where the hero and its gradient end.
- **Hero grid**: flex with wrap, gap clamp(1.5rem, 4vw, 4rem) = 57.6px; copy `flex: 1.12 1 28rem` (720.4px), board `flex: .88 1 22rem` (566px). Copy stack: title 56.9, 11.2, tracks 22.3, 16.8, intro 79.9, 21.6, authors 27.7, 2.9, affiliation 21.1, 21.6, buttons 41.1 = 323px, centred on the 395.9px board.
- **Board**: heading padding 15.2px 19.2px with a 1px rule; cells padding 7.36px 10.4px (19.2px at the outer edges); columns at 1440 rank 58.6, model 345.3, score 67.8, success 92.3; footer padding 10.4px 19.2px with a 1px rule.
- **Video**: `#trajectories { max-width: clamp(40rem, 70vw, 56rem); margin-inline: auto }`, so 896px at 1440 and 1280, 716.8px at 1024, 640px at 768, 343px at 375; 16:9.
- **Findings**: `repeat(4, minmax(0, 1fr))` with `grid-row: span 3; grid-template-rows: subgrid` so numbers, headings and plots line up across tiles; tiles 336px, padding 17.6px 21.6px (clamp(.85rem, 1.5vw, 1.4rem) sides), gap 10.4px; number row 47.5px at y=1317.3, headings at 1375.2, plots 1428.7–1600.8 (172.1px). The "i" sits at 16px from the top and 13.6px from the right; its popover is 272px (17rem) wide, 23.2px below.
- **Sections**: `.section { padding-top: clamp(3.8rem, 6.5vw, 6.15rem) }`, 93.6px at 1440; no borders. Head margin-bottom 23.2px; eyebrow margin-bottom 8.8px; lead margin-top 10.4px. At 1440 the sections start at y=1619.5 (Leaderboard), 2824.1 (Tasks), 4320.1 (Harness), 4897.1 (Evaluate) and 5394.3 (Cite); the footer runs 5893.9–6033.1 after a 64px margin.
- **Leaderboard**: controls row padding 6.4px 0 12.8px, gap 11.2px 18.4px, search 192×34.4 pushed right; table box 1344×912.2 with a 36.7px header, three 27.2px family rows and thirteen 61px rows; columns rank 4.5%, name 26%, score 30%, domain 19%, success 21% (60.4, 348.9, 402.6, 255, 275.2px); cells padding 9.6px 14.4px; score gauge 299.4px with a 61.6px value; mini profile up to 160px (six 23.7px columns, 2px apart, 4px extra between tracks); table foot 32.5px.
- **Tasks**: three track cards `flex: 1 1 19rem`, gap 14.4px, 438.4×308.7 with 22.4px padding; task figure 19.2px below, padding 23.2px (clamp(.5rem, 1.8vw, 1.45rem)), image 1295.6×734.6; scoring box 19.2px below, padding 19.2px 24px, heading and paragraph side by side with a 32px gap.
- **Harness**: flex, gap 57.6px (clamp(1rem, 4vw, 4rem)), `align-items: center`; text `flex: 2 1 28rem` (984.4px), figure 302×380 with 8px padding and a 284×362 SVG.
- **Evaluate and Cite**: three code panels `flex: 1 1 19rem`, gap 14.4px, 438.4px wide; header bar 51px (padding 11.2px 16px), `pre` padding 16px; the BibTeX panel spans 1344px.
- **Footer**: grid `1fr auto`, gap 4px 16px, padding 27.2px 0, top rule 1px #deddd6; contact and credit left, brand with a 24px logo right, music credit across both columns.
- **Dialog**: `width: min(34rem, 100% - 2rem)`, 544px at 1440, padding 25.6px, centred by the browser's modal layout; rows padding 8.8px 3.2px.

| Breakpoint | Gutter | Body size | Title / h2 size | Grid change |
|---|---|---|---|---|
| ≥1101px (incl. 1440) | (viewport − 1344)/2 from about 1430px (48px at 1440); 3vw below | 16px | 54.72 / 49.68px at 1440; 48.64 / 44.16px at 1280 | two-column hero, four finding tiles, three cards and code panels in a row |
| 991–1100px | 3vw | 16px | 40 / 36px at 1024 | nav gap 10.4px, anchors 11.52px with 5.76px side padding; hero gap 24px (copy 525.6px, board 413px at 1024); the third track card and code panel wrap onto a full-width row once the column is under 940.8px (viewport about 1001px) |
| 721–990px | 3vw | 16px | 40 / 36px | findings 2×2; the hero stacks once the column is under 824px (448 + 352 + 24); the board then keeps `flex-grow: .88` and is 677.5px in a 721.9px column at 768; ≤900px tighter board cells; the table switches to its compact layout when its box is ≤48rem (it is 721.9px at 768) |
| 561–720px | 3vw (16px floor) | 16px | 40 / 36px | nav 54px, anchors hidden, wordmark `min(28rem, 87%)`, findings margin 27.2px, footer one column |
| ≤560px | 16px | 16px | 40 / 36px at 375 | findings one column without side padding; the switch and a flexible search field share a second controls row |
| ≤440px | 16px | 16px | 40 / 36px | buttons become a grid with the gold button full width (343px at 375) over three 74–135px cells; board padding 12.8px; the table hides its "Interactive"/"Physical" prefixes once its box is ≤25rem (about 432px viewport) |
| ≤410px | 16px | 16px | 40 / 36px | brand 14.4px with a 24px logo |

No width from 375 to 1440 scrolls sideways (scrollWidth equals the viewport in every probe). Rendered heights are 6,033px at 1440, 5,936 at 1280, 5,679 at 1024, 6,725 at 768 and 8,952 at 375, the same in both themes.

## Components

- **Buttons**: 41.1px tall, padding 8.32px 14.4px, radius 8px, Inter 14.08px / 600, 5.6px gap before a 17px GitHub mark or 19×18 emoji. The gold one is #795a17 with white text and a #795a17 border, #6e4d0a on hover (dark #e4c177 with #1d170c text, #edd198 on hover). The white ones are #ffffff with a 1px #d7d0bf border and #242525 text; on hover the fill turns #fbf5e6, the border #795a17 and the text #674608 (dark #111214 with a #30302e border, hover #322a19 and #f2dbab). Colours ease over .16s.
- **Leading-systems board**: white, 1px #deddd6, radius 12.8px, no shadow, overflow hidden. Heading row 53.2px with "Leading Embodied AI systems" in Inter 16.8px / 600 and a 1px #deddd6 rule (dark: #302514 fill, #594624 rule, #efd6a0 title). A #faf9f5 header row in Inter 12.16px / 550 #5d5e59 with "Score ↓" and "Success ↓" as buttons; the sorted one is #795a17 with a solid arrow, the other keeps a 0.4-opacity arrow. Five 52.9px rows with 1px #deddd6 rules: rank in JetBrains Mono 12.96px #5d5e59, the name as an Inter 14.56px / 600 button (underlined #674608 on hover, opens the dialog) over a 12px #696356 meta line, and two right-aligned JetBrains Mono 13.44px numbers, the score in #795a17. The board's `font-variant-numeric: tabular-nums` also widens the hyphens in names ("GPT-6.1-Sol" 92.8px against 83.1px without it). Re-sorting slides rows to their new places over 400ms (`cubic-bezier(.22, .75, .25, 1)`). Footer: "Ranked by Interactive Score" in Inter 12.8px #5d5e59 and an underlined 600 #795a17 "Full leaderboard" at the right.
- **Track links**: a 10.4px dot (#1669a5, #00856c, #b61739) and an Inter 13.92px / 550 label, underlined on hover. Hover or focus opens a tooltip 6.4px below: white, 1px #deddd6, radius 8px, padding 11.2px 13.6px, no shadow, Inter 13.6px / 19.72px #5d5e59, with the card's count line in 600 #242525 and the card's bullet list (493×126 for WorldSeek). It fades in over .15s from 3px lower; Escape dismisses it.
- **Finding tile**: a 336px column of a subgrid row. Line 1 is a 47.52px Instrument Serif number in #795a17 with Inter 13.12px captions before or after it; line 2 an Inter 16px / 600 heading; line 3 a 172px plot in Inter 12px #5d5e59. A 19.2px "i" (a 14px circle with a 1px border and an italic Georgia "i", #5d5e59) opens a 272px popover (white, 1px #deddd6, radius 6.4px, padding 9.6px 12px, Inter 12.48px / 18.1px #242525, shadow `0 3px 14px #0002`); only one opens at a time. The four plots are:
  - Leader strips: six rows (label column 6.3em) with a 1px #deddd6 rail, 4px #8b8980 peer dots and an 8px leader dot in #795a17 (Fable), #20756f (Sol) or #8c64a1 (Astra); tied leaders sit at 26% and 74% of the row height.
  - QA table: eight rows 18.2px tall, each with a 3.8px #567a68 success gauge and a #8b8980 QA gauge on #f0ebdf tracks and JetBrains Mono 10.56px values.
  - Episode squares: rows of 18.2×10.4 squares with 3px gaps in a 12-column grid, #54829c for "Arrived only", #795a17 for "Arrangement held", and an outlined #8b8980 square for "Missed".
  - Scatter: a 253.4×125.2 plot with 1px #8b8980 left and bottom axes, JetBrains Mono 9.92px ticks, 5px #8b8980 dots (#795a17 on the frontier), 8px accent dots for Fable (#795a17) and Qwen (#20756f), a 1.5px #795a17 Pareto polyline, a dashed #8b8980 "≈51 min" guide, Inter 10.88px / 550 labels, and a "Minutes / Tokens (M)" toggle (1px #deddd6 group, radius 4.8px, Inter 11.04px, pressed #795a17 on #fbf5e6). Pointing at a dot shows its full reading in a readout above the plot styled like the popover.
- **Leaderboard controls**: pill chips 32.9px tall (padding 5.6px 13.6px, 1px #deddd6, white, Inter 13.6px / 550), the checked one #795a17 with white text; a 29.6×16.8 switch (#8a641b when on, #dfd6c2 off, 1px #b7a987 border, 12px white knob sliding 12.3px over .18s) labelled "Grouped view" in JetBrains Mono 12.32px; a 192×34.4 search field (1px #deddd6, radius 7.2px, 28.8px left padding for a CSS magnifier in #7c715c).
- **Leaderboard table**: white box, 1px #deddd6, radius 10.88px. Header row #f8f8f5 in JetBrains Mono 11.52px / 550 uppercase #625a4a; "Interactive Score ↓" (#694b07, arrow #715310) and "Physical success ↕" (arrow #a0947a) are sort buttons; the domain column header is a borderless `<select>` reading "By domain". Grouped view inserts 27.2px family rows (#ede7d7, JetBrains Mono 12px / 600 #63522d). Rows are 61px with 1px #ebeae5 rules: a two-digit rank in JetBrains Mono 13.6px #686052, a 28.8px family icon disc (eye, gripper or cube stroked 1.7 in the family colours above), name and meta, a flexible 5px #f0ebdf gauge with a #b38a35 fill and a bold 14.4px value, six mini columns (#f0ede5 tracks, fills #487da3, #558671, #a85768 by track), and a #567a68 success gauge with its value. Each group's first row is #fcf9ef with a #76500b rank and a 3px #d5a02c inset bar. Hover fills #f7f4ea; clicking a row opens the dialog. Hovering a mini column outlines it 1px in its colour and opens a tooltip below (white, 1px #deddd6, radius 7.2px, padding 10.4px 12.8px, shadow `0 3px 12px #0002`, Inter 12.96px) listing all six domains with value and rank, the current one in 650 #795a17. Clicking a column ranks the table by that domain and swaps the six columns for one 152px gauge in that track's colour. Bars grow from zero over 400ms when the table scrolls into view. Below the box, a key with 8px squares in the track colours and an underlined #795a17 "Download results (JSON)" button.
- **Track card**: white, 1px #deddd6, radius 12.8px, padding 22.4px; a 26.4px Instrument Serif heading after a 10.4px dot, a bulleted Inter 16px #514d44 list with bold keywords and a nested list, and a 13.44px #795a17 count line pinned to the bottom. A card reached through a hero link takes a #ba8a2d border.
- **Scoring box**: #faf9f6 band with a 3px #b38a35 left rule and no radius, padding 19.2px 24px; a 29.6px Instrument Serif heading beside a 16px #514d44 paragraph with bold terms.
- **Code panel**: white, 1px #deddd6, radius 12.8px; a 51px #faf9f6 header bar with a 1px #deddd6 rule, an Inter 15.52px / 700 title and a Copy button (1px #deddd6, white, radius 5.6px, padding 4.8px 10.4px, Inter 13.28px / 500) that reads "Copied" for 1.8s; `pre` padding 16px with `white-space: pre-wrap; overflow-wrap: anywhere` in JetBrains Mono 13.12px / 20.99px #242525; an optional 13.76px #5d5e59 note with gold links. The BibTeX panel uses the same recipe at full width.
- **Profile dialog**: a 544px modal (white, 1px #deddd6, radius 12.8px, padding 25.6px, no shadow) over a rgba(32, 28, 20, .65) backdrop, rising 9px over .16s. A gold mono eyebrow "PHYSICAL AGENCY PROFILE", the model name in Instrument Serif 32px, a Close button styled like Copy, a meta line, and a seven-row table (Capability, Score, Success) with 8.8px 3.2px cell padding and 1px #deddd6 rules.
- **Theme switch**: a 44px circle with a 21px moon (light) or sun (dark) in #795a17 / #e4c177, hover fill #fbf5e6 / #322a19. It writes `worldleague-theme` to `localStorage`, rewrites `?theme=` when present, and swaps the wordmark images between `#light-…` and `#dark-…` views.
- **Wordmark**: an inline SVG that references `FullTitle.svg` (letters #0f1216, ring #008570, #0057a6 and #c20027 with white "Shape", "Seek", "Shift", L #cda027, a raster robot) and `FormalLogo.svg` (the emblem). At load `data-expanded="false"` shows the emblem; 650ms after the load event it unfolds over .84s (`cubic-bezier(.4, 0, .2, 1)`): the ring moves left into the O, clip rectangles reveal "W", "rld" and "eague" with staggered fades, and the L morphs its outline through a CSS `d: path()` transition. An invisible button over the mark replays it on mouse enter or click (collapse 1.1s, hold 500ms, expand 1.35s). Reduced motion shows the full title at once. In dark the letters take the `#satin-gold` gradient and the robot an ink-recolouring filter.
- **Arrival animation**: the hero copy, the board (80ms later) and the findings (150ms later) rise 9px from 0.2 opacity over .45s; section heads, cards, figures and code panels do the same over .4s when 8% visible.

## Page Modules

| Module | Present | How it is styled |
|---|---|---|
| Navbar | Yes | transparent sticky bar over the hero, ring logo, six mono uppercase anchors that light up for the current section, three round icon buttons including the theme switch |
| Wordmark | Present but non-standard | centred SVG that unfolds from an emblem into "W◯rld League" on load |
| Title / authors | Yes | one-line 54.72px serif title with a gold italic phrase, three dot links, an intro paragraph, one line of authors |
| Affiliations | Yes | one 13.6px muted line with the lab link and the corresponding-author note |
| Venue badge | No (absent from the source) | the paper is an arXiv preprint; the BibTeX is `@misc` with only a GitHub URL |
| Link buttons | Yes | one gold "LeaderBoard" and three white ("Code", "WorldHarness", "Benchmark") with icons |
| Highlights | Present but non-standard | three track links with coloured dots and a text tooltip |
| Teaser | Present but non-standard | the five-row leading-systems card in place of a figure |
| Video | Yes | 896px 16:9 player with a poster, radius 9.6px, inside the hero gradient |
| Key results | Yes | four finding tiles with gold serif numbers, info popovers and four different mini plots |
| Abstract | Present but non-standard | the two-sentence hero intro only |
| Leaderboard | Yes | grouped, filterable, searchable, sortable table with mini domain profiles, tooltips and a profile dialog |
| Benchmark overview | Yes | three track cards, a large task figure in a panel, a scoring note with a gold rule |
| Method figure | Yes | WorldHarness text beside a 302px diagram panel |
| Usage / code | Yes | three light code panels with Copy buttons |
| BibTeX | Yes | full-width code panel |
| Footer | Yes | correspondence link, template credit, logo and lab line, music credit |

## Adapting to Other Content

- **More authors**: keep the single Inter 15.36px line in the 720.4px copy column; each wrapped line adds 24.6px. The copy column is 72.9px shorter than the 395.9px board, so two extra lines fit before the hero grid grows; beyond that the grid grows by the excess and pushes the video down.
- **More affiliations**: add items to the flex `.affiliation` line (13.6px / 21.08px #5d5e59, 0.8em apart); each wrapped line adds 21.1px.
- **A results table**: use the leaderboard recipe in the 1344px column: a white box with 1px #deddd6 and a 10.88px radius, a #f8f8f5 header in JetBrains Mono 11.52px uppercase #625a4a, 61px rows with 1px #ebeae5 rules, a 5px #f0ebdf gauge with a #b38a35 fill and a 14.4px bold value for the main metric.
- **Long publication or news lists**: use the track-card list style (Inter 16px #514d44 bullets, a 26.4px serif heading) inside one 12.8px-radius card, with dates as a 13.44px #795a17 line like the task counts, newest first.
- **No video**: drop `#trajectories`; the findings then start 38.4px under the board, at y=701.1 instead of 1298.7, and the hero ends at y=1021.9.
- **No leaderboard card**: keep the 566px right column and put a teaser image in the same frame (white, 1px #deddd6, radius 12.8px, no shadow). A 16:10 image inside the 1px border makes the card about 566×354.5px, so the grid shrinks by about 41px and the copy stays centred.
- **No wordmark**: drop `.wordmark-stage`; the hero grid then starts at y=109 instead of 266.8, and the 30px ring logo in the bar carries the identity.
- **No key results**: drop `.key-results`; the hero and its gradient end under the video at y=1260.3 and the Leaderboard heading lands at y=1353.9.
- **No track structure**: drop `.tracks`; the intro moves up 33.5px (the 22.3px row plus its 11.2px margin) to sit 16.8px under the title.
- **No dark theme wanted**: keep the light tokens and drop `:root[data-theme="black-gold"]`, the inline theme script and the switch; nothing else depends on them.

## Do's and Don'ts

- Do keep one accent. Every link, current anchor, sorted column, pressed control, leader and headline number is #795a17 (#e4c177 in dark); the three track colours appear only where WorldSeek, WorldShape and WorldShift are meant.
- Do keep boxes flat with a 1px #deddd6 hairline and a 12.8px radius; only the popovers and tooltips carry a soft `#0002` shadow.
- Do give every colour a black-gold value, including chart fills and icon discs, rather than inverting images; the wordmark switches by SVG view, not by filter on the whole mark.
- Don't end the dark hero gradient on #151410 above a #090a0b page: at 1440 the hero stops at y=1619.5 and the screenshot shows a visible step (#161511 at y=1600, #090a0b at y=1640). The light gradient reaches the page colour at 94%, so it has no seam.
- Don't leave a wrapped card with `flex-grow` below 1: once the hero stacks, the board keeps `.88` and stops 44.4px short of the 721.9px column at 768.
- Don't break URLs anywhere in code: `overflow-wrap: anywhere` splits "…/WorldLeag" and "ue benchmark" across lines in the first code panel at 1440.
- Don't apply tabular figures to names: the board's `tabular-nums` widens "GPT-6.1-Sol" from 83.1px to 92.8px and visibly spaces its hyphens.
- Don't set chart text much below 11px: scatter ticks are 9.92px and QA values 10.56px at 1440.
- Don't expect the leaderboard to keep one-line names on phones: at 375 the name column is 85.3px, names wrap to two or three lines and rows grow from 61px to 71–88.8px.

## Surfaces

The page is #fdfcf9. The hero, including the wordmark, the board, the video and the findings, is painted with `linear-gradient(165deg, #ead6a2 0%, #f3e6c5 32%, #fbf6e9 67%, var(--page) 94%)` over 1440×1619.5, so it reads #ebd8a6 at (5, 62), #f1e2bb at (1435, 62), #f0e0b8 at (5, 400) and #fcf9f1 at (5, 1600). The sticky bar is transparent over it and turns #fffefa with a `0 1px #deddd6` line once scrolled. White (#ffffff) panels with 1px #deddd6 hairlines carry the board, table, cards, figures and code; #faf9f6 marks secondary bars (code-panel headers, scoring box); #fbf5e6 is the hover and pressed fill; the video sits on #151410. The task figure and harness panels set `background: transparent`, so the page shows through any transparent part of their SVGs. In black-gold the hero is `linear-gradient(180deg, #312f29 0%, #2b2922 38%, #222019 70%, #151410 100%)` (#312f29 at y=62, #211f18 at y=1200), the page #090a0b, panels #111214 with #30302e hairlines, secondary bars #191a1b, the scrolled bar #0c0d0e, hover and pressed fills #322a19, the board heading #302514 with a #594624 rule, and the finding rules #594624. The task figure has no dark variant, so its pale panels stay light on the dark page and the transparent area behind its centre robot turns dark.

## Imagery

No photographs of people. The signature graphic is the wordmark and its emblem: a three-arc ring in #008570, #0057a6 and #c20027 with white serif lettering, a gold #cda027 L, and a small line-drawn robot with a pink brain (a raster inside the SVG). The same ring and L, without the robot, are the 30px nav logo, the 24px footer logo and the favicon. The demo video shows simulator scenes; its poster is a dark tiled mosaic with the satin-gold wordmark. `IntroFig.svg` (1686×956) groups simulator photographs into six rounded, pastel-tinted panels around the emblem (green for WorldShape, blue for WorldSeek, pink for WorldShift) with dashed photo frames, red target circles and a rounded hand-lettered sans; `WorldHarness.svg` (284×362) is a small boxed diagram whose external labels have dark-mode colours declared in its own `prefers-color-scheme` block. Icons are 23px GitHub marks, a Hugging Face emoji image, 21px stroked moon and sun, and 17px stroked family glyphs (eye, gripper, cube) in tinted discs. All charts are HTML and CSS dots, bars and squares drawn by `site.js`, plus one SVG polyline.

## Layout

A 1344px column at 1440. The gold hero holds a centred wordmark, a two-column row (title block left, leading-systems card right), a centred 896px video and a four-tile findings row between rules. Five sections follow on the plain page, each with a gold mono eyebrow (absent on Leaderboard), a 49.68px serif heading and a muted lead beneath: the full-width leaderboard, three track cards over a full-width task figure and a scoring band, the WorldHarness text beside a small diagram, three code panels, and the BibTeX panel. A ruled two-column footer ends the page at 6,033px at 1440.

## Agent Prompt Guide

Quick colors: page #fdfcf9 (dark #090a0b), surface #ffffff (#111214), soft #faf9f6 (#191a1b), pale #fbf5e6 (#322a19), ink #242525 (#f3f1e9), muted #5d5e59 (#bdbbb2), body copy #514d44, intro #464237, hairline #deddd6 (#30302e), button border #d7d0bf, gold #795a17 (#e4c177), bright gold #b38a35 (#cba14f), success #567a68 (#80a28e), tracks #1669a5, #00856c, #b61739, hero gradient #ead6a2 → #f3e6c5 → #fbf6e9 (dark #312f29 → #151410).

1. "Build a hero in a 1344px column (`min(84rem, 100% - 2 * clamp(1rem, 3vw, 3rem))`) on #fdfcf9 with `linear-gradient(165deg, #ead6a2 0%, #f3e6c5 32%, #fbf6e9 67%, #fdfcf9 94%)` behind everything down to the findings row. A transparent 60px sticky bar with a 30px logo and 'Name' in Inter 16px / 700 with −0.56px tracking, six JetBrains Mono 12.32px / 500 uppercase #5d5e59 anchors (padding 7.2px 9.28px, radius 5px, #fbf5e6 fill and #795a17 text when current), and three 44px round icon buttons; once scrolled it turns #fffefa with a 0 1px #deddd6 line. Below a centred 624px wordmark and 43.2px of space, a flex row with a 57.6px gap: the left column (flex 1.12 1 28rem) has an Instrument Serif 54.72px / 1.04 title in #242525 with −.028em tracking and one italic phrase in #795a17, then 11.2px below three Inter 13.92px / 550 links each after a 10.4px dot in #1669a5, #00856c and #b61739, a 16.64px #464237 intro, authors in Inter 15.36px, a 13.6px #5d5e59 affiliation line, and buttons 41px tall with radius 8px in Inter 14.08px / 600, the first #795a17 with white text, the rest #ffffff with a 1px #d7d0bf border."
2. "Make a leading-systems card (flex .88 1 22rem, 566px at 1440): #ffffff, 1px #deddd6, radius 12.8px, no shadow. A heading row with padding 15.2px 19.2px, Inter 16.8px / 600 title and a 1px #deddd6 rule; a #faf9f5 header in Inter 12.16px / 550 #5d5e59 where the sorted 'Score ↓' is #795a17; five 53px rows with 1px #deddd6 rules, cells padding 7.36px 10.4px (19.2px at the edges), a JetBrains Mono 12.96px #5d5e59 rank, an Inter 14.56px / 600 name over a 12px #696356 meta line, and right-aligned JetBrains Mono 13.44px numbers, the score in #795a17. Footer padding 10.4px 19.2px with a 1px #deddd6 top rule, Inter 12.8px #5d5e59 text and an underlined 600 #795a17 'Full leaderboard'. Give it a dark variant with #111214, #30302e, a #302514 heading and #e4c177 gold."
3. "Make a findings row and a section head: four equal tiles between 1px #d8d1bd rules, divided by 1px #deddd6, padding 17.6px 21.6px, aligned with `grid-template-rows: subgrid`. Each tile has a 47.52px Instrument Serif number in #795a17 with an Inter 13.12px #242525 caption beside it, an Inter 16px / 600 heading, and a 172px mini plot in Inter 12px #5d5e59 using 4px #8b8980 dots, 8px #795a17 leader dots, 3.8px #567a68 gauges on #f0ebdf, or 1px #8b8980 axes with a 1.5px #795a17 frontier line. A 14px italic Georgia 'i' at the top right opens a 272px white popover with 1px #deddd6, radius 6.4px and `0 3px 14px #0002`. For sections, 93.6px top padding, a JetBrains Mono 12.32px / 500 uppercase #795a17 eyebrow 8.8px above an Instrument Serif 49.68px #242525 heading with −.028em tracking, and a 16px #5d5e59 lead 10.4px below."

## Similar Pages

- In this gallery, `arxiv-2026-so-arena` is the page this one adapts (same lab; see Relation to SO-Arena above for what was kept and changed). `icml-2026-ssi-bench` and `iclr-2026-factuality-matters` also centre a benchmark page on a sortable leaderboard.
- Benchmark sites that put a top-N results card beside the title and a row of headline numbers under a demo video; their styling was not checked here.

## Quick Start

```css
@import url("https://fonts.googleapis.com/css2?family=Instrument+Serif:ital@0;1&family=Inter:wght@400..700&family=JetBrains+Mono:wght@400..600&display=swap");
:root {
  color-scheme: light;
  --page: #fdfcf9;
  --header: #fffefa;
  --surface: #ffffff;
  --soft: #faf9f6;
  --pale: #fbf5e6;
  --ink: #242525;
  --muted: #5d5e59;
  --body-copy: #514d44;
  --line: #deddd6;
  --button-line: #d7d0bf;
  --gold: #795a17;
  --bright: #b38a35;
  --hover-ink: #674608;
  --accent-hover: #6e4d0a;
  --on-accent: #ffffff;
  --success: #567a68;
  --seek: #1669a5;
  --shape: #00856c;
  --shift: #b61739;
  --hero-background: linear-gradient(165deg, #ead6a2 0%, #f3e6c5 32%, #fbf6e9 67%, var(--page) 94%);
  --display: "Instrument Serif", Georgia, serif;
  --sans: Inter, system-ui, sans-serif;
  --mono: "JetBrains Mono", ui-monospace, monospace;
  --radius: .8rem;
  --nav-height: 60px;
}
:root[data-theme="black-gold"] {
  color-scheme: dark;
  --page: #090a0b;
  --header: #0c0d0e;
  --surface: #111214;
  --soft: #191a1b;
  --pale: #322a19;
  --ink: #f3f1e9;
  --muted: #bdbbb2;
  --body-copy: #d0cec7;
  --line: #30302e;
  --button-line: #30302e;
  --gold: #e4c177;
  --bright: #cba14f;
  --hover-ink: #f2dbab;
  --accent-hover: #edd198;
  --on-accent: #1d170c;
  --success: #80a28e;
  --seek: #6d9fc1;
  --shape: #79a38d;
  --shift: #c0828c;
  --hero-background: linear-gradient(180deg, #312f29 0%, #2b2922 38%, #222019 70%, #151410 100%);
}
body { margin: 0; color: var(--ink); background: var(--page); font: 1rem/1.6 var(--sans); -webkit-font-smoothing: antialiased; }
.wrap { width: min(84rem, calc(100% - 2 * clamp(1rem, 3vw, 3rem))); margin-inline: auto; }
.hero { margin-top: calc(0px - var(--nav-height)); padding-top: calc(var(--nav-height) + clamp(1.8rem, 3.4vw, 3.2rem)); background: var(--hero-background); }
h1 { font: 400 clamp(2.5rem, 3.8vw, 3.6rem)/1.04 var(--display); letter-spacing: -.028em; margin: 0; }
h1 em { color: var(--gold); }
.eyebrow { font: 500 .77rem/1.45 var(--mono); letter-spacing: .04em; text-transform: uppercase; color: var(--gold); }
.panel { background: var(--surface); border: 1px solid var(--line); border-radius: var(--radius); }
```

## Provenance

- **URL:** https://xyangzhou.github.io/WorldLeague/
- **Paper:** WorldLeague: Benchmarking Physical Agency, Xinyang Zhou, Qi Li, Xinchao Wang (Wang corresponding), xML Lab, National University of Singapore. Code github.com/xyangzhou/WorldLeague, interface github.com/xyangzhou/WorldHarness, dataset huggingface.co/datasets/xyangzhou/WorldLeague.
- **Venue:** an arXiv preprint, 2611.30989, posted 2026-11-23 (arXiv API `published` 2026-11-23T16:44:19Z, primary category cs.RO; the page's BibTeX is `@misc`). It has not been accepted at a venue.
- **Selection reason:** added on the maintainer's suggestion on 2026-11-30, outside the two-round design selection. As a preprint it falls outside the gallery's venue rules and was not judged in the design rounds.
- **Template credit:** adapted from the SO-Arena project page (lichenlillc.github.io/SO-Arena, same lab), as the footer states ("Project page adapted from SO-Arena"). Like SO-Arena it is hand-written with no build step: `index.html`, one `assets/site/site.css` on custom properties with a second "black-gold" token set, `assets/site/site.js`, self-hosted Instrument Serif, Inter and JetBrains Mono under the SIL Open Font License (`assets/site/fonts/LICENSE.txt`), and SVG wordmark and emblem files. The repository is MIT-licensed; the music in the video is credited to "Tears in Rain" by Scott Buckley under CC BY 4.0.
- **Evidence used:** `tools/computed_style.py` renders at 1440×900 in both themes with screenshot color share; `tools/snap.py` captures at 1440×900 and 1440×2700 in both themes; resting-state viewport captures and full-page captures at 1440 (both themes), 1280, 1024, 768 and 375 (both themes); DevTools probes of computed styles and layout boxes at 375, 768, 1024, 1280 and 1440, forced pointer and click states (buttons, anchors, icon buttons, track tooltip, board name, row hover, domain tooltip and domain ranking, scatter readout, "i" popover, profile dialog), timed reads of the title state after load, a tabular-figure width test, and a by-eye comparison of the wordmark with four Google Fonts serifs; `index.html`, `site.css`, `site.js`, `FullTitle.svg`, `FormalLogo.svg`, `WebLogo.svg`, `IntroFig.svg` and `WorldHarness.svg` via curl; repository metadata, tree, README, font licence and commit list via the GitHub API; arXiv API record; the SO-Arena entry in this gallery for the comparison; 2026-11-30.
