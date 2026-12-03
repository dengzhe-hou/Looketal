# OneJev Pixel Desktop — Style Reference

> An old home computer booted on dot-grid paper, with a fat pixel wordmark casting a red-orange shadow, a watching pixel eye, and a peach desktop of little windows that keep ticking, dithering and counting while you read.

**Theme:** light

Values come from the stylesheet and script read against headless 1440×900 and 1440×2700 captures taken 2026-12-03 at 14:32 local time, with first-viewport color share computed by `color_share()` from `tools/computed_style.py` on the 1440×900 capture. The gallery's published images were later replaced with captures from a desktop Chrome window at 1536×780 after loading had finished (subtitle typed, news loaded), because headless Chrome stopped in the loading state. No live headless render was made: on 2026-12-03 the machine's available physical memory stayed at 2.28–2.45 GiB, under the 2.5 GiB stop line for browser automation, so `computed_style.py`, `font_fit.py` and the 375 and 768 probes were not run. Positions below are therefore computed from the CSS box model at 1440 and checked against pixel scans of the captures (they agree within 2px where checked: nav rule, eye, window edges, desktop top, section starts). Font fit was measured offline with fontTools advance widths on the page's own font files and Google Fonts candidates. `index.html`, `omni.css`, `omni.js`, `video.html`, `data/results.json`, `data/showcase.json` and the three font files were fetched with curl, and repository metadata, the `gh-pages` tree and the Pages source through the GitHub API. The page is a hand-written static site on the repository's `gh-pages` branch, no build step: one stylesheet on custom properties, and one script that fills every number, window and demo from the two JSON files. Positions are document coordinates at 1440.

## Overview

A near-white page (#fefefe) covered in a 12px grid of 2px light grey dots, with every surface drawn as a hard-edged box: 2px #1e1e1e borders, no radius anywhere, and a solid 4px 4px #1e1e1e drop shadow. A 48px black bar is fixed at the top, with a 3px red-orange rule under it, a small pixel eye and "OneJev" in Press Start 2P on the left, six centred Departure Mono links, and on the right "Demo", "GitHub", "Hugging Face", a red-orange "Weights" button and a framed "中文" language toggle. The banner puts a 224×168 pixel-art eye (a black monitor frame around a red-orange eye whose pupil follows the pointer and blinks) beside a 104px Press Start 2P "OneJev" with an 8px red-orange shadow, a Departure Mono subtitle that types itself out with a red-orange block cursor, and two lines of facts ("screens, photos, video, text > calibrated answers", "0.8B / 4B / 9B / 27B one forward pass Apache-2.0"). Under it sit two windows styled as old desktop windows with red-orange title bars, "readme.txt" (a pixel headline, a paragraph and two buttons) and "news.txt" (filled from `results.json` with four square-bulleted news lines and a "Read the results" button). Next comes the signature module, "onejev.os", an 820px peach desktop with a dithered red-orange landscape at the bottom and nine draggable windows and icons: a scoreboard that cycles its highlighted metric, a phone screenshot re-dithered every 170ms, a model-size bar chart, a live clock with the visitor's date and time, a decisions counter fed by the live demos, a dithered cooking video, a large eye, three desktop icons and a version note. Below, the page runs as a long manual: headings in Press Start 2P prefixed with a red-orange "> ", three captioned cards, three "live decision" windows that cycle through test rows and stamp each verdict, a two-terminal speed race, five tabbed demo desks, a calibration chart, results panels and tables, black code windows, and a black footer. Everything outside the photos is pixel type on paper, black and one red-orange, with peach as the only soft color.

## First Viewport

Color share (1440×900 capture, 8-color median-cut quantize): near-white #fefefe 29.0%, #fcfdfd 25.3% (page and dot grid anti-aliased together), peach #f4e6d8 16.7% (the top of the "onejev.os" desktop with its pink dots), a mixed brown #8e5f4e 15.7% (nav bar, wordmark, eye, window borders, title bars and text, black and red-orange averaged together), white #ffffff 11.0%, then three near-whites under 1.5%. Sampled pixels are #1e1e1e at (30, 20) in the nav bar, #f83507 at (180, 180) in the eye, #fefefe at (700, 600) and #eccaaa at (300, 800) on the desktop. The black and the red-orange are too intertwined in the pixel art and type to form clusters of their own.

The headless capture is one frozen moment, taken before the data and the subtitle had finished: the subtitle line is still empty (only its reserved 41.6px height shows) and "news.txt" still reads "Loading results.json" with a block cursor. The 1440×2700 capture, a moment later, shows the subtitle half typed ("a Multimodal") and the news loaded. The anatomy below gives both where they differ.

Anatomy in DOM order. `.wrap` is `max-width: 1240px; margin: 0 auto; padding: 0 32px` (16px under 900px), so the content column is 1176px at x=132–1308.

1. **Nav bar** (`header.top`, fixed, z-index 60): 0–48 including a 3px #f83800 bottom border at y=45–48, #1e1e1e fill, flex with gap 18px and padding 0 32px.
   - **Brand** (`a.brand`, padding 6px 4px, gap 10px): x=36, a 32×24 pixel eye SVG and "OneJev" in Press Start 2P 14px / 14px, #fefefe, `text-shadow: 2px 2px 0 #f83800`.
   - **Section links** (`nav.mid`, `margin: 0 auto`, gap 4px): "Live", "Demos", "Results", "Quick Start", "How It Works", "Video", centred between brand and end group, Departure Mono 17px / 17px #fefefe, padding 8px 9px 7px (32px tall). Hover fills #f83800.
   - **End links** (`nav.end`, gap 4px): "Demo", "GitHub", "Hugging Face" in the same recipe, then "Weights" (#f83800 fill, `box-shadow: 2px 2px 0 #fefefe`, hover #f87858 with #1e1e1e text), then the script-added "中文" toggle (2px #fefefe border, padding 6px 8px 5px, margin-left 10px) ending at x=1408.
2. **Banner** (`div.wrap.banner`, padding 96px 32px 30px): grid `auto minmax(0, 1fr)`, gap 44px, `align-items: center`, y=96–342.8 (the text column sets the height).
   1. **Eye** (`#logo-eye .eye-svg`): 224×168 at x=132, y=135.4, a 16×12 pixel grid scaled 14×: #1e1e1e frame and stand, #f83800 ring, #f87858 pupil with one #fefefe glint, white inside.
   2. **Title** (`h1`): x=400, y=96, Press Start 2P `clamp(40px, 7.4vw, 104px)`, 104px / 109.2px at 1440, #1e1e1e, `text-shadow: .08em .08em 0 #f83800` (8.32px), "OneJev" 624px wide. Gap 22px.
   3. **Subtitle** (`p.sub#banner-sub`): y=227.2, Departure Mono `clamp(19px, 2.4vw, 32px)`, 32px / 41.6px, #1e1e1e, `min-height: 1.3em`. Typed one character every 38ms from 250ms after load ("a Multimodal System One Decision Model", 38 characters, done at about 1.7s), followed by a 17.6×28.8 #f83800 block cursor that stays. Gap 12px.
   4. **Facts** (`p.meta`): y=280.8–342.8, Departure Mono `clamp(15px, 1.6vw, 20px)`, 20px / 31px, two lines, each phrase `white-space: nowrap`; the ">" between input and output is #f83800.
3. **Hero windows** (`div.wrap.hero`, padding 12px 32px 70px): grid of two 575px columns with a 26px gap, `align-items: start`, from y=384.8.
   1. **readme.txt** (`.win`): x=132–707, y=384.8–636.3. 30px title bar (y=386.8–416.8), then a body with padding 14px 16px: a Press Start 2P 15px / 22.5px headline in #1e1e1e with a 2px 2px 0 #f0d0b0 shadow ("Show it a screen. Ask it anything typed.", two lines, y=430.8), 10px, a 17px / 25.5px paragraph (three lines), 16px, two 42px buttons ("Run it locally" red-orange, "Watch it decide" white) 10px apart.
   2. **news.txt**: x=733–1308 from y=384.8. Loading state 87.5px tall (one 17px line with a cursor). Loaded state about 305px tall (to y≈690 in the tall capture): four news lines with 8px #f83800 square bullets, 6px apart, and a white "Read the results" button 14px below.
4. **Desktop band** (`section.band-grey`, a 56px spacer above and below): the hero ends at y=706.3 in the loading state (so "onejev.os" starts at y=762.3, as in the 1440×900 capture) and near y=760 once the news is loaded (desktop from about y=816; the tall capture shows y=820). The desktop is 1176×820; the 1440×900 viewport ends about 138px into it, showing only its peach top edge and the black "onejev.os" tag.

## Tokens — Colors

| Name | Value | Token | Applies to (rendered elements) |
|---|---|---|---|
| Ink | #1e1e1e | `--ink` | nav bar, all text, every 2px border, every hard shadow, the black tags, table header rows, `pre.code` and `.term` backgrounds, photo and video stages, pinned window title bars, footer band, eye frame and pupil outline |
| Paper | #fefefe | `--paper`, `--win` | page under the dots, window bodies, nav text, title-bar text and the 10px title-bar square, white buttons, cards, the eye's inner white and glint, code text, "Weights" offset shadow, language-toggle border |
| Dot | #dcdcdc | `--dot`, `--dots` | the 2px dot every 12px on the page and on the demo desks |
| Muted | #6b6b6b | `--muted` | "n/a" table cells, step action lines, the 1.5px inset of hollow comparison blocks, the outline of baseline markers and baseline columns |
| Accent | #f83800 | `--accent` | nav underline, window title bars, primary buttons, "Weights", nav hover, title and heading shadows, the "> " prompts, cursors, news bullets, model markers on tracks, probability bars and blocks, best table cells, the "OneJev-27B" name chip, the deep band of the desktop landscape, the eye ring, decisions counter, verdict stamps, "◀truth" marks |
| Accent 2 | #f87858 | `--accent2` | button and "Weights" hover, the eye's pupil, the light band of the desktop landscape, code comments, `.term` keywords, light bars, the 3px outline on the true answer in gauges and score columns, wrong-verdict text on ink |
| Peach | #f0d0b0 | `--second` | "onejev.os" desktop, inline `code` chips, highlighted words (`b`), thumbnail and history strips, video control bars, runner-up table cells, desk-tab and pager hover, the 2px shadow of the readme headline, placeholders while images dither |
| Rule Grey | #c4c4c4 | `--other` | 1px dashed table and list rules, 2px dotted tracks, the dither fill of comparison bars, `.term` dim text |
| Pink Dot | #f4a484 | `--pinkdot`, `--dots-pink` | the 2px dot every 12px on the desktop |
| Ink Dot | #444444 | `--dots-ink` | the 2px dot every 12px on the black footer |

Declared but not visible: `.band-mint`, `.band-bone`, `.band-sage` and `.band-grey` all paint the same #fefefe and dots as `.band-paper`, so the page has no alternating bands despite the class names. `.corners > .c3, .c4` are hidden and none render; `.display.center` and `.eye` are unused. The scoreboard sets an inline `color:#f83800` on best values, the same value as `--accent`.

## Tokens — Typography

| Family | Declared | Rendered | Substitute |
|---|---|---|---|
| Pixel display (wordmark, brand, headings, headline lines, stamps, clock, counters) | `--arc`: "Press Start 2P", "Departure Mono", "Fusion Pixel", monospace | Press Start 2P 400, self-hosted TTF. A square 8×8 arcade bitmap face, every glyph 1em wide, capitals as tall as the em; 104px sets "OneJev" at 624px | none needed (Press Start 2P on Google Fonts) |
| Pixel mono (body, nav, title bars, buttons, tables, code) | `--mono`: "Departure Mono", "Fusion Pixel", ui-monospace, Menlo, monospace; `body { font: 400 17px/1.5 var(--mono) }` | Departure Mono 400, self-hosted OTF. A monospaced pixel face on an 11-unit grid, advance 0.636em, x-height 0.545, cap height 0.727; looks crisp at 17px and above | Space Mono 400 (Google Fonts). On the 32px subtitle it keeps 0.96 of the width (744 against 774px); JetBrains Mono gives 0.94 and the pixel-styled DotGothic16 only 0.79. Space Mono loses the pixel steps, so self-host Departure Mono (SIL OFL) when the look matters |
| CJK pixel (Chinese text, the "中文" toggle) | "Fusion Pixel", `unicode-range` U+2E80–2FDF, U+3000–303F, U+3400–4DBF, U+4E00–9FFF, U+FF00–FFEF | Fusion Pixel 12px zh, self-hosted subset WOFF2 (15.8KB), loaded only when CJK characters appear; in English that is just the toggle | DotGothic16 (Google Fonts), a pixel gothic with kanji coverage |

Rendered weights are 400 only; every `font-weight` on the page is 400, and bold `b` is restyled as a #f0d0b0 highlight or a red-orange chip instead. Loaded fonts are taken from the `@font-face` rules and preloads, not from a `fonts_loaded` read (no live render, see the measurement note).

| Role | Selector | Size / line-height | Color |
|---|---|---|---|
| Wordmark | `.banner h1` | Press Start 2P `clamp(40px, 7.4vw, 104px)`, 104px / 109.2px at 1440, shadow .08em | #1e1e1e, shadow #f83800 |
| Subtitle | `.banner .sub` | Departure Mono `clamp(19px, 2.4vw, 32px)`, 32px / 41.6px | #1e1e1e, cursor #f83800 |
| Facts | `.banner .meta` | Departure Mono `clamp(15px, 1.6vw, 20px)`, 20px / 31px | #1e1e1e, ">" #f83800 |
| Brand | `.top .brand` | Press Start 2P 14px / 14px, shadow 2px 2px 0 | #fefefe, shadow #f83800 |
| Nav link | `.top nav a` | Departure Mono 17px / 17px | #fefefe |
| Big heading | `h2.display.mid` | Press Start 2P `clamp(20px, 2.9vw, 38px)`, 38px / 53.2px at 1440, shadow .1em (3.8px), `text-wrap: balance`, "> " prefix | #1e1e1e, shadow and prefix #f83800 |
| Section heading | `.sec-head h2` | Press Start 2P `clamp(20px, 2.6vw, 32px)`, 32px / 43.2px at 1440, shadow .1em (3.2px), "> " prefix | #1e1e1e, shadow and prefix #f83800 |
| Window title | `.win-t` | Departure Mono 17px / 17px | #fefefe on #f83800 |
| Readme headline | `.hero .hi` | Press Start 2P 15px / 22.5px (20px in Chinese), shadow 2px 2px 0 | #1e1e1e, shadow #f0d0b0 |
| Body | `body`, `.body`, `.cols p` | Departure Mono 17px / 25.5px (`.body` 26.35px), max 860px | #1e1e1e |
| Lead | `.lead` | 18px / 27.9px, max 920px | #1e1e1e |
| Note under heading | `.foot-note` | 17px / 24.65px, max 980px | #1e1e1e |
| Button, tag | `.btn`, `.tag` | Departure Mono 17px / 17px | #fefefe on #f83800 or #1e1e1e; #1e1e1e on white |
| Card label | `.cols .px` | 17px / 17px | #fefefe on #f83800 |
| Live question | `.st-q` | 19px / 25.65px, three-line clamp | #1e1e1e |
| Option label / value | `.so-l`, `.so-v` | 17px / 21.25px; 15px / 15px | #1e1e1e; on a hit #fefefe on #f83800 |
| Verdict stamp | `.st-stamp` | Press Start 2P 18px, rotated −4° | #fefefe on #f83800 |
| Big answer | `.st-big`, `.st-big .p` | Press Start 2P 40px; Departure Mono 44px | #1e1e1e; selected #fefefe on #f83800 |
| Clock time / counter | inline styles in `omni.js` | Press Start 2P 28px; 30px / 36px | #1e1e1e; #f83800 |
| Results table | `table.ptable` | 16px / 16px, headers 16px / 20px, tabular figures | header #fefefe on #1e1e1e; best #fefefe on #f83800; runner-up on #f0d0b0 |
| Small tables | `table.res`, `table.plain` | 15px; 15.5px | same |
| Code | `pre.code` | 14.5px / 23.2px | #fefefe on #1e1e1e, comments #f87858 |
| Terminal | `.term` | 14px / 21.7px | #fefefe on #1e1e1e |
| Chart text | `.chart text` | 16px | #1e1e1e |

## Tokens — Spacing & Shapes

| Element | Radius | Border | Shadow |
|---|---|---|---|
| Window (`.win`), desk, card (`.cols > div`), desktop (`.os`) | 0 | 2px #1e1e1e | `4px 4px 0 #1e1e1e` (`--shadow`) |
| Window title bar | 0 | bottom 2px #1e1e1e | none; its 10px #fefefe square has `box-shadow: 0 0 0 2px #1e1e1e` |
| Button | 0 | 2px #1e1e1e | `3px 3px 0 #1e1e1e`; `:active` moves 2px and drops to `1px 1px 0` |
| "Weights" nav button | 0 | none | `2px 2px 0 #fefefe` |
| Verdict stamp | 0 | 3px #1e1e1e (bad: #fefefe) | `3px 3px 0 #1e1e1e` |
| Desk tab, pager button | 0 | 2px #1e1e1e (pager none) | none |
| Probability bar | 0 | 2px #1e1e1e, 16px tall | none |
| Track marker | 0 | 2px #1e1e1e (12px square) | none |
| Click mark | 0, baseline mark 50% | 4px #f83800 (baseline 4px dashed #1e1e1e) | `0 0 0 2px #fefefe` |
| Tables | 0 | 1px dashed #c4c4c4 rows; 2px #1e1e1e rule between groups | none |

There is no radius on the page apart from the baseline click mark. Spacers set the vertical rhythm: `.spacer-l` 100px, `.spacer-m` 56px, `.spacer-s` 28px (60px and 36px for l and m at ≤700px). Grid gaps are 26px (hero, docs, results), 24px (live windows), 22px (cards), 20px (demo grids, photos), 10px between buttons and 4px between tabs and nav links.

## Layout Metrics

- **Container**: `.wrap { max-width: 1240px; margin: 0 auto; padding: 0 var(--gut) }`, `--gut` 32px from 900px and 16px below. At 1440 the content is 1176px at x=132–1308. The live-decisions block uses `.wrap.wide` (max 1640px), which at 1440 fills the window, so its windows run x=32–1408 (1376px).
- **Banner**: padding-top 96px (76px at ≤760px), padding-bottom 30px. Nav 48 + 48 = 96 → grid 96–342.8 (title 109.2 + 22 + subtitle 41.6 + 12 + facts 62); eye 168px centred at 135.4–303.4; 30px → 372.8.
- **Hero windows**: padding 12px 0 70px, two `minmax(0, 1fr)` columns, gap 26px (575px each). Window = 2px border + 30px title bar (17 + 6 + 5 + 2) + body (padding 14px 16px) + 2px. readme.txt 384.8–636.3.
- **Desktop**: 56px spacer, then `.os` 1176×820, 56px spacer. Its windows are placed by `omni.js` in percentages of the 1172px inner width and pixels from the top: screen.pict 1.5% / 60 / 230px, scoreboard 23% / 60 / 520px, sizes 71% / 60 / 300px, clock 71% / 300 / 300px, decisions 23% / 420 / 270px, egg.mov 48.5% / 420 / 330px, onejev.txt 1.5% / 692 / 230px, icons at 24%, 31% and 38% / 640 (48px glyphs), big eye 77% / 548 / 230px. At 1440 that puts the scoreboard at x=403.6 and the clock at x=966. Body padding inside desktop windows is 10px 12px.
- **Section rhythm**: each section is `spacer-l` (100) + heading block + `spacer-m` (56) or `spacer-s` (28) + content + `spacer-l`. Big headings sit in `.corners` (padding 8px 0) with a 16px gap to the note; `.sec-head` has margin-bottom 18px. In the tall capture the desktop ends at y=1640, the first big heading starts at y=1804, its three cards at y=1974 and the live windows at y=2480.
- **Cards**: three `minmax(0, 1fr)` columns, gap 22px (377.3px each); label bar padding 7px 12px 6px with a 12px gap; text padding 0 14px, card padding-bottom 14px.
- **Live windows**: three columns, gap 24px (442.7px each at 1440); stage 4:3; text padding 14px 16px 8px; options block min-height 318px; history strip 66px.
- **Desks**: padding 0 18px 22px, head pulled to the edges with margin 0 −18px 18px; tabs padding 4px 4px 0, gap 4px, right-aligned.
- **Demo grids**: monitor 1.05fr / 1fr, click 1.35fr / 1fr, recipe and clip 1fr / 1fr, all gap 20px; photos four columns, gap 20px; race two terminals, gap 30px, min-height 330px.
- **Results**: rows of 26px gap; `.res-2` 1.2fr / 1fr; result panels two columns, gap 22px, rows `200px minmax(0, 1fr)` with block bars of 28 cells (`.bb.mini`) or 34 cells.
- **Docs**: two columns, gap 26px; `.full` windows span both.
- **Footer**: `band-ink`, padding 44px 32px 64px, flex with gap 26px around a 96×72 eye and a window at most 420px wide.

| Breakpoint | Gutter | Body size | Wordmark / big heading / section heading | Grid change |
|---|---|---|---|---|
| ≥1341px (incl. 1440) | 32px | 17px | 104 / 38 / 32px | full nav; three cards, three live windows, four photos, two-column desks and docs |
| 1121–1340px | 32px | 17px | 104 / 38 / 32px at 1280 | "GitHub" and "Hugging Face" leave the nav |
| 961–1120px | 32px | 17px | 75.8 / 29.7 / 26.6px at 1024 | section links leave the nav (≤1120); live windows stack at ≤1180 (max 720px, centred); photos two columns at ≤1080 |
| 900–960px | 32px | 17px | 7.4vw / 2.9vw / 2.6vw | results panels, docs and `.res-2` stack |
| 761–899px | 16px | 17px | 56.8 / 22.3 / 20px at 768 | desktop windows stack in a grid (padding 44px 10px 14px, icons and big eye hidden, dragging off); demo grids stack; hero and cards stack at ≤860; race stacks at ≤800 |
| ≤760px | 16px | 17px | 40 / 20 / 20px at 375 | banner stacks, eye 128×96, banner padding-top 76px |
| ≤700px | 16px | 17px | same | spacers 60 / 36px, desk padding 0 8px 14px, live question 17px |
| ≤560px, ≤520px, ≤360px | 16px | 17px | same; brand 11px at ≤360 | nav gap 8px and tighter links; small table text; photos one column at ≤520 |

The 768 and 375 values come from the clamp formulas and media queries, not from a render.

## Components

- **Window** (`.win`): #fefefe body, 2px #1e1e1e border, `4px 4px 0 #1e1e1e`. Title bar: #f83800 fill, Departure Mono 17px #fefefe, padding 6px 8px 5px, a 10px #fefefe square ringed 2px #1e1e1e on the left (gap 10px), 2px #1e1e1e rule below, titles written as file names ("readme.txt", "news.txt", "confidence.chart", "results.panel", "terminal", "example.py"). Body padding 14px 16px (`flush` 0 for code). Inside the desktop, title bars show a grab cursor and dragging lifts the window above the others (z-index 20).
- **Button** (`.btn`): Departure Mono 17px / 1, padding 11px 14px 10px (42px tall), 2px #1e1e1e border, `3px 3px 0 #1e1e1e`. Primary #f83800 with #fefefe text, `.light` #fefefe with #1e1e1e text; hover for both #f87858 with #1e1e1e text; `:active` translates 2px 2px and the shadow shrinks to 1px.
- **Pixel eye**: a 16×12 SVG grid (`shape-rendering: crispEdges`) with a #1e1e1e frame and stand, a #f83800 ring, a 3-row #f87858 pupil with a #fefefe glint. It appears at 32×24 in the nav, 224×168 in the banner, 230px wide on the desktop and 96×72 in the footer. Every eye aims its pupil at the pointer (up to 2 cells sideways, 1 vertically) and all blink together for 150ms every 4.2–8s (a #f83800 lid line replaces ring and pupil).
- **Heading with prompt**: Press Start 2P with a "> " prefix in #f83800 (no shadow on the prefix) and the words carrying a .1em #f83800 offset shadow; big headings are 38px and balanced over two lines, section headings 32px.
- **Feature card** (`.cols > div`): white, 2px #1e1e1e, hard shadow; a full-width #f83800 label bar ("it looks", "one pass", "same api", Departure Mono 17px #fefefe, padding 7px 12px 6px, 2px rule) and 17px / 25.5px text with padding 0 14px.
- **onejev.os desktop**: 820px tall, 2px #1e1e1e border, hard shadow, #f0d0b0 with #f4a484 dots; a canvas paints three hills of Bayer-dithered 4px pixels in #f87858 over #f83800 along the bottom third; a black "onejev.os" tag at the top left. Windows inside use the window recipe with 10px 12px body padding:
  - **scoreboard 1.0**: rows on `1.25fr repeat(3, .7fr)`, Departure Mono 15px, 1px dashed #c4c4c4 rules; "OneJev-27B" on a #f83800 chip; best values in #f83800; the active column inverted #fefefe on #1e1e1e; under each row a 2px dotted #c4c4c4 track with a 12px #f83800 square marker (2px #1e1e1e border) that hops in 5 steps. The active metric cycles DB medium, DB hard, TypeSafe every 1.3s while the desktop is in view.
  - **screen.pict** and **egg.mov**: Atkinson-dithered images in #1e1e1e on #f0d0b0, re-dithered every 170ms (phone screen) or stepped every 260ms (video frames), with a Departure Mono 14px caption ("will it finish? no 0.91", "now: Pour oil into the pan. 0.96").
  - **sizes**: rows of 48px label, 28 #f83800 blocks (1px gap, 14px tall) and a right-aligned value, appearing block by block (26ms apart) when seen.
  - **clock 1.0**: the visitor's local date (`toLocaleDateString`, "Thursday, Dec 3, 2026" in English, Chinese format in Chinese) in 16px over the time in Press Start 2P 28px (`en-GB`, 24-hour), updated every second.
  - **decisions 1.0**: a Press Start 2P 30px #f83800 counter that bumps (scale 1.25 → 1 in 2 steps) at each verdict from the live windows, and the last decision in 15px.
  - **Icons**: 48px pixel glyphs (#1e1e1e with #f83800) over a 15px label boxed in 2px #1e1e1e on #fefefe; hover turns the label #f83800 with #fefefe text.
- **Live decision window** (`.stream`): a window with a counter ("1/45") in the title bar; a 4:3 #1e1e1e stage showing the test image or video frames, briefly flashed as a dithered version on #f0d0b0, with a black source label at the bottom left; the 19px question; options as 17px labels over 2px dotted #c4c4c4 tracks with a 12px #f83800 OneJev marker and a hollow #6b6b6b-outlined baseline marker; the chosen option's row turns #f83800 with #fefefe text; a 2px dashed #1e1e1e rule above a 15.5px verdict; a Press Start 2P 18px stamp rotated −4° (#f83800 "✓ right", #1e1e1e with #f87858 text and a #fefefe border for wrong, white for near) that pops in at scale 1.3 → 1 over .24s; and a #f0d0b0 history strip of 50px thumbnails with result badges. Hovering holds the window, clicking the picture pins it (title bar turns #1e1e1e). All motion uses `steps()` timing, never smooth easing.
- **Desk** (`.desk`): the dot-grid paper inside a 2px #1e1e1e frame with the hard shadow; a black tag at the top left ("agent monitor", "next click", "recipe watch", "clip namer", "photo desk") and right-aligned tabs (2px #1e1e1e, Departure Mono 16px, padding 4px 8px 3px; pressed #f83800 with #fefefe text; hover #f0d0b0) that advance by themselves until the visitor clicks one.
- **Probability bar** (`.bar`): 16px tall, 2px #1e1e1e border on white, filled with `repeating-linear-gradient(90deg, var(--accent) 0 8px, transparent 8px 10px)`, so values read as 8px blocks with 2px gaps; comparison bars use #c4c4c4 (`.dither`) or #f87858 (`.light`); widths grow in 12 steps over .5s.
- **Results table** (`table.ptable`): min-width 860px in a scrolling wrapper, #1e1e1e header row with #fefefe 16px text (OneJev columns #f0d0b0), cells padding 7px 10px with 1px dashed #c4c4c4 rules, tabular figures, sub-rows indented 30px, a 2px #1e1e1e rule between groups. Best cells fill #f83800 with #fefefe text and runner-ups #f0d0b0; the fills wipe in from the left in 6 steps (.45s) when the table comes into view.
- **Code window**: a window whose body is `pre.code`, #1e1e1e with #fefefe Departure Mono 14.5px / 23.2px, padding 14px 16px, comments #f87858.
- **Inline code and highlights**: `code` and `b` in text get #f0d0b0 behind them with padding 1px 4px (code) or 0 3px (b).
- **Footer**: #1e1e1e with #444444 dots, the 96×72 eye beside an "onejev.txt" window ("OneJev, version 1.0", "Apache-2.0, like the Qwen bases", repository and video links) in 17px / 25.5px.
- **Language toggle**: "中文" in English, "EN" in Chinese, appended by the script after "Weights". It saves `onejev-lang` in `localStorage` and reloads with `?lang=zh` or `?lang=en`; with nothing saved, a browser language starting with "zh" opens the page in Chinese. Chinese swaps every `data-zh` text and `data-zh-html` block, sets `lang="zh-CN"`, renders the Chinese in Fusion Pixel inside the same boxes and enlarges the readme headline to 20px.

## Page Modules

| Module | Present | How it is styled |
|---|---|---|
| Navbar | Yes | 48px fixed black bar with a 3px #f83800 rule, pixel brand, centred mono links, a red-orange "Weights" button and a framed language toggle |
| Wordmark / title | Yes | 104px Press Start 2P "OneJev" with an 8px #f83800 shadow beside a 224px pixel eye |
| Subtitle | Present but non-standard | typed out by the script with a block cursor |
| Authors / affiliations | No (absent from the source) | a model release; the only owner shown is the OmniJev organization in links |
| Venue badge | No (absent from the source) | no paper and no venue; facts line gives sizes and licence instead |
| Link buttons | Yes | "Run it locally" and "Watch it decide" in the readme window, plus nav links to the demo, GitHub, Hugging Face and weights |
| News | Present but non-standard | "news.txt" window filled from `results.json` with square bullets |
| Teaser | Present but non-standard | the "onejev.os" desktop of live widgets instead of a figure |
| Abstract | Present but non-standard | three captioned cards ("it looks", "one pass", "same api") |
| Interactive demos | Yes | three live decision windows, a speed race and five tabbed desks (agent monitor, next click, recipe, clips, photos) |
| Results charts and tables | Yes | calibration chart with a pager, block-bar panels, a results table with best and runner-up fills, two tables |
| Usage / code | Yes | black code windows titled "terminal", "llama.cpp", "example.py", with notes |
| Method / API docs | Yes | text beside an ASCII diagram window and a media table |
| Video | Present but non-standard | a separate `video.html` page with the promo video, linked from the nav and footer |
| BibTeX | No (absent from the source) | no paper to cite |
| Footer | Yes | black dotted band with an eye and a version window |

## Adapting to Other Content

- **Authors and affiliations**: put them in an "authors.txt" window in the hero grid or as an extra line under the facts in Departure Mono 20px / 31px; each wrapped line adds 31px to the banner text column, and nothing moves until the column exceeds the 246.8px it already takes.
- **A paper and venue**: add a black tag (`.tag`, Departure Mono 17px #fefefe on #1e1e1e, padding 5px 8px 4px, 27px tall) above the wordmark, and a "cite.bib" window with a `pre.code` body (14.5px / 23.2px on #1e1e1e) at the end, spanning the 1176px column.
- **A results table**: use `table.ptable` inside a window body: #1e1e1e header row, 16px tabular cells with 1px dashed #c4c4c4 rules, best cells #f83800 with #fefefe text and runner-ups #f0d0b0. Rows are 30px (16 + 14) at 1440.
- **Long publication or news lists**: use the "news.txt" recipe, 8px #f83800 square bullets 18px from the text, items 6px apart in 17px / 25.5px, inside a 575px window.
- **No live widgets** (a static paper): keep the "onejev.os" frame (1176px, #f0d0b0 with #f4a484 dots, 2px #1e1e1e, hard shadow) and place two or three ordinary windows in it holding a teaser figure, a key-number list and a version note. Keep it 820px tall, or drop it and the hero windows lead straight into the first section at y=706 + 100.
- **No eye mascot**: drop the eye column; the banner grid becomes one 1176px column with the 104px wordmark at x=132, and the nav brand keeps only the word. Replace the eye with any 16×12 pixel glyph drawn the same way if an emblem is wanted.
- **No images in demos**: use the desk frame with `.term` blocks (#1e1e1e, 14px / 21.7px, padding 12px 14px) in place of the stages.

## Do's and Don'ts

- Do keep every box square with a 2px #1e1e1e border and a solid 4px 4px #1e1e1e shadow (3px for buttons and stamps); no blur, no radius.
- Do keep the palette to ink, paper, #f83800 and its light #f87858, and peach #f0d0b0, with #c4c4c4 only for dotted and dashed rules.
- Do set all body copy in Departure Mono at 17px or larger and use Press Start 2P only for display lines, never for paragraphs.
- Do animate in `steps()` (bars in 12 steps, markers in 4 to 5, table fills in 6), so motion jumps like a sprite.
- Don't put 17px #fefefe text on #f83800 and expect it to be easy to read: it reaches 3.75:1, under the 4.5:1 for normal text, and the page does this on every window title bar, the primary buttons, "Weights", card labels, best table cells and option hits. #f83800 text on white (best scoreboard values, "◀truth") is also 3.75:1.
- Don't describe the best-cell color as magenta: the results note says "The best cell in each row is magenta, the runner-up pale pink", but the cells render #f83800 (red-orange) and #f0d0b0 (peach).
- Don't rely on a capture to show the page as read: the subtitle types for about 1.7s after load, the news and every number arrive from JSON, the clock shows the capture machine's date and time, the scoreboard, dithered pictures, live windows and decision counter keep changing, and the eyes follow the pointer. A capture freezes one of these moments; the gallery's 1440×900 capture caught the empty subtitle and "Loading results.json".

## Surfaces

The page is #fefefe under `url("data:image/svg+xml,…<rect x='8' y='8' width='2' height='2' fill='%23dcdcdc'/>…")` tiled at 12×12, the same on every band (the band classes differ only in name). The desktop is #f0d0b0 with the same tile in #f4a484, plus a pixelated canvas landscape (`image-rendering: pixelated`, 4px cells, Bayer 8×8 ordered dithering, deep cells #f83800 and upper cells #f87858, three hills at 18%, 62% and 95% of the width). Window bodies, cards and tables are plain #fefefe without dots; the demo desks show the dotted paper through. The nav, code blocks, terminals, photo stages and footer are #1e1e1e, the footer with #444444 dots. No gradients other than the dot tiles and the striped bar fills, and no dark theme: the stylesheet has no `prefers-color-scheme` rule and declares no `color-scheme`.

## Imagery

All decoration is pixel art drawn in SVG or canvas: the eye mascot (also the favicon), three desktop icons, the dithered landscape, and the block bars. Content images are real test-set material (phone and desktop screenshots, cooking video frames, photos, a satellite tile, a map), shown on #1e1e1e stages with `object-fit: contain`, or dithered with an Atkinson filter into two-tone #1e1e1e on #f0d0b0 pixels for the desktop windows and the flash between stream items. There are no photographs of people as decoration, no gradients and no icons outside the pixel set.

## Layout

A 1176px column on dotted paper. A fixed black nav sits over a banner of eye and wordmark, two desktop windows side by side, then the full-width peach desktop. Below it the page alternates big Press Start 2P headings with framed blocks: three cards, three live windows on a wider 1376px row, the speed race, five demo desks, the calibration pair, the results stack, code windows in a two-column grid, docs beside diagram windows, and a black footer. Everything is left-aligned except the centred nav links.

## Agent Prompt Guide

Quick colors: paper #fefefe with #dcdcdc dots, ink #1e1e1e, accent #f83800, light accent #f87858, peach #f0d0b0 with #f4a484 dots, rules #c4c4c4, muted #6b6b6b, footer dots #444444.

1. "Build a pixel banner on #fefefe with a 2px #dcdcdc dot every 12px: a fixed 48px #1e1e1e nav with a 3px #f83800 bottom border, 'OneJev' in Press Start 2P 14px #fefefe with a 2px 2px 0 #f83800 shadow on the left, centred Departure Mono 17px #fefefe links (padding 8px 9px 7px, #f83800 on hover), and a #f83800 'Weights' button with a 2px 2px 0 #fefefe shadow on the right. Below, in a 1176px column with 96px top padding, a 224×168 pixel eye left of a 104px Press Start 2P wordmark in #1e1e1e with a .08em #f83800 shadow, then 22px below a 32px Departure Mono subtitle that types itself with a #f83800 block cursor, and 12px below two 20px / 31px fact lines with a #f83800 '>'."
2. "Make a retro window: #fefefe body, 2px #1e1e1e border, 4px 4px 0 #1e1e1e shadow, no radius. Title bar #f83800 with a file-name title in Departure Mono 17px #fefefe, padding 6px 8px 5px, a 10px #fefefe square ringed 2px #1e1e1e on the left, and a 2px #1e1e1e rule under it. Body padding 14px 16px, a Press Start 2P 15px headline with a 2px 2px 0 #f0d0b0 shadow, 17px / 25.5px text, and 42px buttons: #f83800 with #fefefe text or #fefefe with #1e1e1e text, 2px #1e1e1e border, 3px 3px 0 #1e1e1e shadow, #f87858 on hover, pressed 2px down-right."
3. "Make a desktop panel 820px tall: #f0d0b0 with a 2px #f4a484 dot every 12px, 2px #1e1e1e border and 4px 4px 0 #1e1e1e shadow, a black tag 'onejev.os' at the top left, a Bayer-dithered landscape in #f83800 and #f87858 4px pixels along the bottom third, and draggable windows: a scoreboard with Departure Mono 15px rows on 1px dashed #c4c4c4 rules and 12px #f83800 square markers on 2px dotted #c4c4c4 tracks, a clock with the date in 16px over the time in Press Start 2P 28px, and a counter in Press Start 2P 30px #f83800. Animate only in steps()."

## Similar Pages

- In this gallery, `emnlp-2025-flashadventure` also dresses a project page as a game, with one tomato-red title over a light ground, but it uses a cartoon cutscene and cartridge thumbnails rather than pixel type and desktop windows.
- Pages built as a mock operating-system desktop with draggable windows and pixel fonts; their styling was not checked here.

## Quick Start

```css
@import url("https://fonts.googleapis.com/css2?family=Press+Start+2P&family=Space+Mono:wght@400&family=DotGothic16&display=swap");
:root {
  --ink: #1e1e1e;
  --paper: #fefefe;
  --dot: #dcdcdc;
  --muted: #6b6b6b;
  --accent: #f83800;
  --accent2: #f87858;
  --second: #f0d0b0;
  --other: #c4c4c4;
  --pinkdot: #f4a484;
  --win: #fefefe;
  --mono: "Departure Mono", "Space Mono", "Fusion Pixel", "DotGothic16", ui-monospace, Menlo, monospace;
  --arc: "Press Start 2P", "Departure Mono", "Space Mono", "Fusion Pixel", "DotGothic16", monospace;
  --dots: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12'%3E%3Crect x='8' y='8' width='2' height='2' fill='%23dcdcdc'/%3E%3C/svg%3E");
  --dots-pink: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12'%3E%3Crect x='8' y='8' width='2' height='2' fill='%23f4a484'/%3E%3C/svg%3E");
  --dots-ink: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12'%3E%3Crect x='8' y='8' width='2' height='2' fill='%23444444'/%3E%3C/svg%3E");
  --gut: 16px;
  --max: 1240px;
  --shadow: 4px 4px 0 var(--ink);
}
@media (min-width: 900px) { :root { --gut: 32px; } }
* { box-sizing: border-box; }
body { margin: 0; background: var(--paper) var(--dots); color: var(--ink); font: 400 17px/1.5 var(--mono); -webkit-font-smoothing: antialiased; }
.wrap { max-width: var(--max); margin: 0 auto; padding: 0 var(--gut); }
.win { background: var(--win); border: 2px solid var(--ink); box-shadow: var(--shadow); }
.win-t { display: flex; align-items: center; gap: 10px; background: var(--accent); color: var(--paper); font: 400 17px/1 var(--mono); padding: 6px 8px 5px; border-bottom: 2px solid var(--ink); }
.win-t::before { content: ""; width: 10px; height: 10px; background: var(--paper); box-shadow: 0 0 0 2px var(--ink); }
.win-b { padding: 14px 16px; }
.btn { display: inline-block; background: var(--accent); color: var(--paper); font: 400 17px/1 var(--mono); padding: 11px 14px 10px; border: 2px solid var(--ink); box-shadow: 3px 3px 0 var(--ink); text-decoration: none; }
.btn.light { background: var(--paper); color: var(--ink); }
.btn:hover { background: var(--accent2); color: var(--ink); }
.sec-head h2 { font: 400 clamp(20px, 2.6vw, 32px)/1.35 var(--arc); text-shadow: .1em .1em 0 var(--accent); }
.sec-head h2::before { content: "> "; color: var(--accent); text-shadow: none; }
```

## Provenance

- **URL:** https://omnijev.github.io/OneJev/
- **Project:** OneJev, a multimodal System One decision model that returns calibrated probabilities for typed questions about screens, photos, video and text in one forward pass, in four sizes (0.8B, 4B, 9B, 27B, fine-tuned from Qwen3.5 and Qwen3.8 bases) under Apache-2.0. Code github.com/OmniJev/OneJev, weights huggingface.co/collections/OmniJev/onejev, demo huggingface.co/spaces/BradNLP/OneJev.
- **Venue:** a model release by the OmniJev organization, first public on GitHub on 2026-09-27 (repository `created_at` 2026-09-27T14:27:14Z); the page shows version 1.0 ("OneJev, version 1.0" in the desktop and footer windows). There is no paper, no arXiv record and no venue.
- **Selection reason:** added on the maintainer's suggestion on 2026-12-03, outside the two-round design selection. As a model release with no venue it falls outside the gallery's venue rules and was not judged in the design rounds.
- **Template credit:** none stated. A hand-written static site served from the `gh-pages` branch (legacy Pages build, `.nojekyll`): `index.html`, one `omni.css` on custom properties, `omni.js` drawing all windows, demos and numbers from `data/results.json` and `data/showcase.json`, a separate `video.html` for the promo video, and self-hosted Departure Mono, Press Start 2P and Fusion Pixel with their SIL Open Font License files in `fonts/`.
- **Evidence used:** the gallery's 1440×900 and 1440×2700 captures (2026-12-03, 14:32) looked at directly and pixel-scanned for positions; `color_share()` from `tools/computed_style.py` run on the 1440×900 capture; `index.html`, `omni.css`, `omni.js`, `video.html`, `data/results.json`, `data/showcase.json` and the three font files via curl; fontTools advance-width comparison of Departure Mono and Press Start 2P against Space Mono, JetBrains Mono, DotGothic16, Share Tech Mono, VT323, Silkscreen and Pixelify Sans; contrast ratios computed from the token values; repository metadata, Pages source and `gh-pages` tree via the GitHub API. No headless render, `font_fit.py` run, width probe at 375 or 768, or toggle render was made, because available memory stayed under the browser-automation stop line; breakpoint values are computed from the stylesheet and the Chinese mode is described from the script and markup. 2026-12-03.
