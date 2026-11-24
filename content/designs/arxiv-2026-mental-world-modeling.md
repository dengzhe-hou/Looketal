# Mental World City Stage — Style Reference

> An observer's balcony over a model city, with one bold serif sentence floating in a cream sky, a looping terracotta-and-white miniature town lit by three amber beacons, and numbered chapters on ivory paper that each end in a gold italic phrase.

**Theme:** light

Values come from a headless Chrome render at 1440×900 (`tools/computed_style.py`, computed styles, loaded fonts, first-viewport color share), DevTools probes of every module at 1440 after forcing the scroll reveals, width probes at 1536×825, 1280, 1024×768, 768×1024 and 375×812, a full-page capture at 1440, a probe of the opened "Office Floor" event, a scroll simulation that records the empty band in the viewport, and a render test of the Fraunces axes. `index.html`, `assets/css/style.css`, `assets/js/main.js` and the modules it imports (`hero.js`, `mwm.js`, `taxonomy.js`, `pipeline.js`, `charts.js`, `scenes.js`, `audio.js`, `mathx.js`, `config.js`) were fetched with curl, and media sizes and the hero film's container header were read with HTTP range requests. Headless Chrome on this machine does not play the hero film (`assets/media/city.mp4` is HEVC, see Do's and Don'ts), so headless renders show an empty beige field with three floating beacons. The hero as it really looks is described from the maintainer's capture in the user's Chrome at a 1536×825 CSS viewport (device pixel ratio 1.25), stored as `content/shots/arxiv-2026-mental-world-modeling.webp`, `.card.webp` and `.tall.webp`. The page is hand-written HTML with one stylesheet built on CSS custom properties and ES modules that draw the framework strip, the taxonomy, the pipeline, every chart and the table. Fraunces, Inter, JetBrains Mono and Newsreader italic load from Google Fonts.

## Overview

A warm ivory page (#FBF8F2 under a multiply paper grain), 12,350px tall at 1440 and 12,639px at 1536. The first screen is a stage. A cream sky band 156px deep holds one sentence, "A world model needs two states.", in Fraunces 600 at 37px, a grey sub-line and a gold uppercase cue, "Open an event in the city". Below it a full-bleed 16:9 film of an isometric miniature city loops: terracotta-orange and white towers, olive trees, grey roads and a teal pool, with cream cloud banks and orange birds behind the skyline and the film's own sky painted to match the band, so the sentence seems to float in one continuous sky. Three amber beacons with white rings sit on the film at fixed points of the city. A bank of cream clouds hangs in the top left corner, and the only chrome is a gold Fraunces wordmark with an armillary-sphere mark over two mono links ("PAPER", "CODE") in the top right. Clicking a beacon raises a silver bust with a gold halo out of the clouds and opens a small glass "terminal" with the event's clip and, later, a two-pane "World state" panel. Below the stage, seven numbered sections ("01 the premise" to "07 cite this work") each open with a mono kicker in a small disc, a 56px Fraunces heading that usually carries one gold italic phrase, and an 18px Inter lede. In order they hold a narrated sketch film in a rounded frame, an auto-playing strip that redraws the paper's Figure 1, two taxonomy columns and a gradient-tagged property box, a six-step pipeline rail beside an artifact panel, three gold-number finding cards, three interactive chart blocks and a ladder table, condition chips and four application cards, and a BibTeX box. The authors and the Oxford and NUS logos appear only in that last section. Physical blue and mental violet run through every chart and symbol, and a faint lattice of dots behind each section leans toward the cursor.

## First Viewport

Color share (headless 1440×900, 8-color quantize, which excludes the video because it does not play there): cream #e8ddcf 41.5% and #e7dccf 40.6% (the #EDE2D4 sky and stage under the grain); sand #decbb4 5.7% (cloud shading and beacon glow); creams #e6dcce 4.4%, #e7dcce 4.0%, #f1e6d4 2.6% (cloud highlights), #e9dcce 0.9% and #e7dcd0 0.4%. In that render the beacons and text are too small to form clusters, so 98% of the screen is one cream.

The real first viewport is different. The same quantize run on the maintainer's capture (the 1200×750 webp of a 16:10 crop of the 1536×825 viewport) gives cream sky and clouds #e9ddcd 25.0%, #f1e6d5 10.1%, #e1d6c6 9.3% and #e8d9c7 8.9% (about 53% together), and the city 47%: umber #856744 14.3% (roofs and shaded facades), dark olive #4a4939 11.3% (trees and shadows), khaki grey #a0947b 11.0% (roads and pale facades) and terracotta tan #d3ac85 10.2%. By eye the sky band and cloud banks take the top quarter, the skyline rises from about 26% of the height, and dense blocks fill the bottom 60%.

Anatomy in DOM order at 1440×900. The page has no centred column in the hero; positions are absolute or full-bleed.

1. **Paper grain** (`div.grain`, fixed, inset −50%, z-index 9999): a 180px SVG fractal-noise tile (`baseFrequency .85`, 3 octaves, rect opacity .42) at opacity .4 with `mix-blend-mode: multiply` over everything.
2. **Top bar** (`header.topbar`, fixed, transparent at rest): 0–105.6, padding 14px 44px (`clamp(18px, 3.4vw, 44px)`), one lockup pushed right (`.tstack`, `margin-left: auto`, column, `align-items: flex-end`, gap 5px) at x=1119.1–1396, y=14–91.6.
   - **Mark** (`img.brand-mark`): 38×38 at (1119.1, 14), a gold armillary sphere with `drop-shadow(0 1px 2px rgba(120, 88, 26, .22))`. Gap 13px.
   - **Wordmark** (`h1.brand-text`): x=1170.1, y=20.7, 225.9×24.5. Fraunces 22.32px / 400 / 24.55px, letter-spacing −0.625px, #8A6414. Gap 5px.
   - **Links** (`nav.tlinks`): y=57–91.6, a 1px rgba(160, 124, 52, .34) rule on top, padding-top 5px, gap 31.7px. "PAPER" at x=1280.6 and "CODE" at x=1358.6, y=63, 28.6px tall, JetBrains Mono 11.5px / 500, letter-spacing 1.955px, uppercase, #3A4152.
3. **Hero** (`section.hero`): 0–966, background #EDE2D4, padding-top 156px (the script's `--say-floor`, the statement's bottom plus 14px, wins over the 135px `--hero-gap`).
   1. **Observer** (`div.wm`, absolute): x=10.1, y=45, 367.2×264.4. Back cloud 367.2×192 at (41.8, 32.8), front cloud 367.2×175.3 at (59.5, 139.3); the bust between them is at opacity 0 until a beacon opens. Only clouds show at rest.
   2. **Statement** (`div.hero-say`, absolute, x=487.9, y=37.6, 527.5 wide, centred in the band between the clouds and the lockup).
      - Line (`p.hs-line`): y=37.6–78.3, Fraunces 37px / 600 / 40.7px, letter-spacing −0.962px, #191C24, left-aligned, no wrap. Gap 11.7px.
      - Sub-line (`p.hs-sub`): y=90–110.1, Inter 13.39px / 400 / 20.09px, #6B7386, 455.3 wide. Gap 13.5px.
      - Cue (`p.hs-cue`): y=123.6–141.3, Inter 10.94px / 600, letter-spacing 1.86px, uppercase, #8A6414, after a 6px #C0912F dot (8px gap) that pings a 9px ring every 2.6s.
   3. **Stage** (`div.hero-stage`): y=156–966, 1440×810 (`aspect-ratio: 3840 / 2160`). The film fills it with `object-fit: cover; object-position: 50% 0%`. A 23.4px seam band of sky color fades over the film's top edge.
   4. **Beacons** (`button.fp`, three): 52px, centred at (320, 828) "Roadwork Site", (1003, 726) "Neighborhood Park" and (921, 540) "Office Floor"; their positions are fractions of the film frame (u, v), so they stay on the same buildings at every width.
   5. **Fade** (`.hero::after`): the last 81px (885–966) blend into the paper.
   The viewport ends at 900, so it shows the film down to 744 of its 810px, with the fade just starting.

In the 1536×825 capture the statement sits at x=539.3, y=33.5 and the film starts at y=152 (1536×864). The film's sky and cloud banks continue the cream band, the tallest towers rise to about 90px under the cue, two beacons (Office Floor on a white tower at mid-right, Neighborhood Park beside the pool) are on screen, and Roadwork Site (y=869) is below the fold.

## Tokens — Colors

| Name | Value | Token | Applies to (rendered elements) |
|---|---|---|---|
| Paper | #FBF8F2 | `--paper` | page body, section backdrops, Mentis artifact cards (`.art`), legend chips, option rows, sticky bar tint at .82 |
| Paper 2 | #F6F1E7 | `--paper-2` | framework stage (`.mwm-wrap`), header bands of chart blocks, pipeline panel and BibTeX box, read-out asides, end of finding-card gradient, kicker-disc gradient end, table row hover, section gradient midpoints, tooltip text |
| Paper 3 | #EFE7D8 | `--paper-3` | premise film frame, step numerals at rest, oracle bar tracks, option letter tiles, segmented-switch track, foot of the cite gradient |
| White | #FFFDF9 | `--white` | chart and table blocks, taxonomy columns, property box, pipeline panel, application cards, BibTeX box, active step, round control buttons, kicker-disc gradient start, property-tag text |
| Hero Sky | #EDE2D4 | `--hero-sky` | hero background and film background until the script samples the film's top row and writes a gradient; seam band |
| Ink | #191C24 | `--ink` | body text, hero line, section titles, panel headings, average line in the ladder chart, best table row, application icons (`currentColor`), tooltip fill at .95 |
| Ink 2 | #3A4152 | `--ink-2` | top-bar links, ledes, premise caption, finding text, read-out text, application text, BibTeX code, cite line, letter-badge gradient start, control icons |
| Ink 3 | #6B7386 | `--ink-3` | hero sub-line, kickers, panel subtitles, table headers, step descriptions, affiliations, footer tagline |
| Ink 4 | #98A0B0 | `--ink-4` | finding labels, branch counts, application tags, table index column, chart ticks, footer line, terminal buttons at rest |
| Gold | #C0912F | `--gold` | cue dot, link hover rule, premise progress fill, finding top bar, human-reference dashed line, S6 bar, best oracle bar, read-out claim rule, "+" of the figure fold |
| Gold 2 | #E3BB63 | `--gold-2` | cite-link underlines, active step numeral gradient start, pipeline note rule, control hover border |
| Gold 3 | #8A6414 | `--gold-3` | wordmark, cue line, kicker numerals, italic title phrases, finding numbers, stage kicker, read-out kickers, condition titles, human row in the table, "(Correspondence)", email, copy button |
| Gold Glow | #F5DFA6 | `--gold-glow` | highlighted rung band (.42), selected table row gradient, active oracle track (.55) |
| Physical | #2F6DAE | `--phy` | physical dot, A2 bar, gpt-5.5 line, the blue accent dots of the dot field |
| Physical Dark | #1E4374 | `--phy-dk` | "mental world model" in the 02 lede, physical symbol, property-tag gradient start, gpt-5.6-sol line, S6 bars in the scene chart |
| Physical Wash | #F3F8FE | `--phy-lt2` | top of the physical taxonomy column, Mentis backdrop wash |
| Mental | #6F4BB7 | `--ment` | mental dot, A1 bar, S5 modality bar |
| Mental Dark | #4A2E85 | `--ment-dk` | premise caption italics, mental symbol, property-tag gradient end, claude-fable-5 line, combined oracle bars, S6 modality bars, mental pane caption |
| Mental Wash | #F8F5FE | `--ment-lt2` | top of the mental taxonomy column, Mentis backdrop wash |
| Teal | #1F8A86 | `--teal` | observation dot, A3 bar, safety score chip |
| Coral | #C2543D | `--coral` | "target" in the 02 lede, action dot |
| Green | #2E8B57 | `--green` | selected option tile, table deltas |
| Red | #B03030 | `--red` | key claims (`.key`) in ledes, findings and read-outs, veto values |
| Line | #E2D9C6 | `--line` | card and block borders, internal rules, table row rules, footer rule |
| Line 2 | #D6CAB1 | `--line-2` | kicker-disc border, dashed condition borders, table header rule, authors rule, BibTeX box border, branch toggles |
| Beacon | #FF8A12 | `--c: 255,138,18` | beacon glow, core rim, ring glow, tag border, terminal border and link line |
| Beacon Core | #FFC24A | `.fp-core` | middle stop of the core gradient |
| Core Shadow | rgba(60, 30, 4, .4) | `.fp-core` | 1px drop shadow under the core |
| Strip Arrows | #D9EDEA → #3E9A8F; #F9DEDD → #DF817D; #CFDFF7 → #1F63C4 | `.cn-arw` | Ω, π and Γ arrows between strip panels |
| Beacon Ring | rgba(255, 247, 230, .98) | `.fp-ring` | 2.5px ring border |
| Beacon Tag | #7A3A00 on rgba(255, 252, 246, .92) | `.fp-tag` | place-name pill |
| Terminal Ink | #8A4406 | `.ev-btn`, `.aw-k` | pressed terminal button, "World state" label |
| Screen | #14110D | `.ev-screen` | event clip background |
| Nav Rule | rgba(160, 124, 52, .34) | `.tlinks` | rule between wordmark and links |
| Mark Shadow | rgba(120, 88, 26, .22) | `.brand-mark` | drop shadow of the mark |
| Cloud Shadow | rgba(150, 116, 62, .13) | `.wm-cloud` | cloud drop shadow |
| Halo | rgba(255, 246, 224, .85) to rgba(250, 226, 170, .38) | `.wm-halo` | glow behind the bust |
| Warm Shadow | rgba(60, 44, 20, …) | `--sh-1`, `--sh-2`, `--sh-3` | every card shadow |
| Film Plate | rgba(24, 18, 9, .44) | `.pf-ctl` | premise control pill; play cue at .42 |
| Subtitle Plate | rgba(20, 15, 7, .5) | `.pf-sub span` | film subtitles; event subtitles use rgba(18, 13, 5, .56) |
| Average Column | rgba(240, 232, 216, .4) | `.rtable td.avg` | AVG column of the ladder table |
| Strip Blue | #0754B4 | `--wm-ban` | Mental World Model banner and box border |
| Strip Cell Line | #8DACDF | `--wm-line` | state cells and tick pills |
| Strip Cell Fill | #EFF7FE | `--wm-fill` | state cells |
| Strip Ink | #0B4FA8 | `--wm-ink` | cell titles, operator names |
| Observation Line / Fill / Ink | #3B8D93 / #E8F1F2 / #1C6E71 | `--ob-*` | observation cells |
| Target Banner / Line / Fill / Ink | #D77A79 / #DE8F8F / #F9F0EF / #C0504E | `--tg-*` | Target banner, action cells |
| Operator Ω / π / Γ | #3E9A8F / #E8827F / #1F63C4 | `.fxg-sym` | operator discs under the strip |
| Operator Step Ω / π | #2E8B84 / #D9756F | `.fxg-step` | "STEP 1", "STEP 2" labels (Γ uses #1F63C4) |
| OpenAI ramp | #1E4374, #2F6DAE, #4E8FCC, #79ADDC, #A3C6E7 | `MODELS` in `charts.js` | gpt-5.6-sol to gpt-4.1 lines and legend |
| Anthropic ramp | #4A2E85, #7A55C4, #A98BE8 | `MODELS` | claude-fable-5, claude-opus-4-8, claude-haiku-4-5 |
| Rung ramp | #C9BFA8, #9FB6CE, #5C8CBE, #1E4374 | `charts.js` | S1, S2, S3, S6 bars in the scene chart; #5C8CBE also single oracle bars |
| Modality ramp | #C9BFA8, #9C86CE, #6F4BB7, #4A2E85 | `charts.js` | S1, S3, S5, S6 bars in the modality chart |
| Dot Field | rgba(160, 140, 96, .157); rgba(47, 109, 174, .18); rgba(122, 85, 196, .17) | `main.js` | resting lattice dots (sand, every 17th diagonal blue, some violet) |
| Tooltip Accent | #F3D68F; #A9B0C0 | `.tip b`, `.tip .t-k` | bold values and kicker in the dark tooltip |
| Selected Option | #EAF7EF | `.opt.is-sel` | start of the chosen option's gradient |
| Film Terracotta | #e08040 to #d07030 | film pixels | orange facades in `city.mp4` (sampled from the capture) |
| Film Pale Towers | #f0e8d8 | film pixels | white and pale grey towers |
| Film Sky | #e6dacd | film pixels | film sky beside the statement in the capture |

Declared but not visible: `--paper-4` #E6DCC8, `--phy-lt` #E7F1FC, `--ment-lt` #F1ECFD, `--teal-lt` #E4F4F2, `--coral-lt` #FCEDE8 and `--r-s` 10px are never used. The page declares no dark scheme.

## Tokens — Typography

| Family | Declared | Rendered (`fonts_loaded`) | Substitute |
|---|---|---|---|
| Display serif (wordmark, hero line, section titles, panel and card headings, finding numbers, cite title) | `--ff-d`: "Fraunces", "Iowan Old Style", Georgia, serif | Fraunces variable, roman 300–800 and italic 300–700, opsz 9–144. At opsz 90 it is a high-contrast display serif with hairline serifs and a tight, slightly condensed set; the italic is cursive with curled entries | none needed (Fraunces on Google Fonts) |
| Sans (body, ledes, statement sub-line and cue, card text, authors) | `--ff-b`: "Inter", "Helvetica Neue", Arial, sans-serif; `body { font-size: 17px; line-height: 1.62; letter-spacing: -.005em }` | Inter variable 300–800 | none needed (Inter on Google Fonts) |
| Mono (kickers, nav links, labels, table, ticks, code, tags) | `--ff-m`: "JetBrains Mono", ui-monospace, SFMono-Regular, Menlo, monospace | JetBrains Mono 400, 500, 600 | none needed (JetBrains Mono on Google Fonts) |
| Math italic (symbols such as s<sub>t</sub><sup>phy</sup>, Ω, π, Γ) | `--ff-x`: "Newsreader", Georgia, "Times New Roman", serif, always italic 400 | Newsreader italic 300–600, opsz 6–72 | none needed (Newsreader on Google Fonts) |
| Framework strip (inside `.mwm`) | "Trebuchet MS", "Segoe UI", system-ui; speech bubbles `--ff-c`: "Comic Sans MS", "Chalkboard SE", "Comic Neue", "Trebuchet MS" | system Trebuchet MS and Comic Sans MS on Windows | Trebuchet MS (system); Comic Neue on Google Fonts where Comic Sans is missing |

`fonts_loaded`: Fraunces 300–800 and 300–700 italic, Inter 300–800, JetBrains Mono 400, 500, 600, Newsreader 300–600 italic. Every web family is on Google Fonts, so no `font_fit.py` comparison was needed. The stylesheet also sets `"SOFT"` and `"WONK"` in `font-variation-settings`, but the Google Fonts request asks only for the `ital`, `opsz` and `wght` axes; a render of the same line with SOFT 0 and 100 and with WONK 0 and 1 is pixel-identical, while changing opsz from 90 to 9 widens the line from 720 to 884px. Only opsz and weight matter.

| Role | Selector | Size / weight / line-height | Color |
|---|---|---|---|
| Wordmark | `.brand-text` | Fraunces `clamp(19px, 1.55vw, 25px)`, 22.32px / 400 / 24.55px at 1440, −0.028em, opsz 40 | #8A6414 |
| Top-bar link | `.tlinks a` | JetBrains Mono 11.5px / 500 / 18.63px, 0.17em, uppercase | #3A4152; #191C24 on hover |
| Hero line | `.hs-line` | Fraunces `min(37px, band / 14.75)`, 37px / 600 / 40.7px, −0.026em, no wrap | #191C24 |
| Hero sub-line | `.hs-sub` | Inter `clamp(12.4px, .93vw, 14.6px)`, 13.39px / 400 / 20.09px, max 34em | #6B7386 |
| Hero cue | `.hs-cue` | Inter `clamp(9.6px, .76vw, 11.4px)`, 10.94px / 600, 0.17em, uppercase | #8A6414 |
| Beacon tag | `.fp-tag` | JetBrains Mono 10px / 500, 0.15em, uppercase | #7A3A00 |
| Kicker | `.kicker` | JetBrains Mono 11px / 400 / 17.82px, 0.26em, uppercase; numeral 10.5px | #6B7386; numeral #8A6414 |
| Section title | `.sec-title` | Fraunces `clamp(2.05rem, 4.4vw, 3.5rem)`, 56px / 400 / 59.36px at 1440, −0.032em, opsz 90, no wrap (the script shrinks it to fit, floor 21px) | #191C24 |
| Title italic | `.sec-title em` | same, italic | #8A6414 |
| Lede | `.lede` | Inter `clamp(15.5px, 1.35vw, 18px)`, 18px / 400 / 29.16px; `b` 600 | #3A4152; key claim #B03030 at 650 |
| Premise caption | `.pf-cap` | Fraunces 18.72px / 300 / 27.14px, −0.014em; `em` italic | #3A4152; italic #4A2E85 |
| Film subtitle | `.pf-sub span` | Inter `clamp(15px, 1.35vw, 21px)`, 19.44px / 400 / 26.05px | #ffffff |
| Strip banner / cell title | `.mp-ban`, `.cl-t` | Trebuchet MS 20.26px / 700; 15.35px / 700 (scaled from a 10.66px base) | #ffffff; #0B4FA8 |
| Operator label / name / gloss | `.fxg-step`, `.fxg-n`, `.fxg-d` | JetBrains Mono 10.37px / 600, 0.14em; Trebuchet MS 14.4px / 700; Inter 12.38px / 18.58px | operator color; #0B4FA8; #6B7386 |
| Taxonomy head / symbol / row | `.tax-h b`, `.tx-sym`, `.tnode-h` | Fraunces 19px / 500; Newsreader italic 23px; Inter 14.8px | #191C24; #1E4374 or #4A2E85; #191C24 |
| Property tag / body / math | `.pb-tag`, `.pb-body p`, `.pb-math` | JetBrains Mono 10.5px, 0.18em uppercase; Inter 15px / 24.3px; Newsreader italic 17px | #FFFDF9; #3A4152; #191C24 |
| Step title / description | `.ps-t`, `.ps-d` | Inter 14.6px / 500; 12.4px | #191C24; #6B7386 |
| Stage kicker / heading / text | `.pp-k`, `.pp-h`, `.pp-sub` | JetBrains Mono 10px, 0.2em uppercase; Fraunces 22px / 500 / 35.64px; Inter 14px / 22.68px | #8A6414; #191C24; #6B7386 |
| Artifact header / keys / text | `.art-h`, `.kv dt`, `.art-b` | JetBrains Mono 10px, 0.14em uppercase; JetBrains Mono 11px; Inter 13.4px / 1.56 | #6B7386; #98A0B0; #3A4152 |
| Finding label / number / text | `.fnd-n`, `.fnd-big`, `.fnd p` | JetBrains Mono 10px, 0.2em; Fraunces `clamp(2rem, 3.4vw, 2.9rem)`, 46.4px / 400 / 1, −0.04em, suffix 0.44em; Inter 13.8px / 20.98px | #98A0B0; #8A6414, suffix #6B7386; #3A4152 |
| Panel heading | `.cb-head h3` | Fraunces `clamp(1.25rem, 2vw, 1.6rem)`, 25.6px / 500 / 41.47px, −0.028em | #191C24 |
| Letter badge | `.cb-n` | JetBrains Mono 12px / 600 in a 26px tile | #ffffff |
| Panel subtitle | `.cb-head p` | Inter 14px / 22.68px; `b` 600 #3A4152 | #6B7386 |
| Read-out | `.cb-read`, `.cr-k`, `h4` | Inter 13.6px / 21.76px; JetBrains Mono 9.5px, 0.18em; Inter 15.5px / 600 | #3A4152; #8A6414; #191C24 |
| Chart text | `.ax-t`, `.ax-lab`, `.vlab`, `.hum-t` | JetBrains Mono 10px; Inter 11px; JetBrains Mono 11px / 600; JetBrains Mono 10px | #98A0B0; #6B7386; #191C24; #8A6414 |
| Legend chip | `.lg` | JetBrains Mono 10.5px | #6B7386 |
| Table | `.rtable`, `th`, column 2 | JetBrains Mono 12.4px; header 10.5px / 500, 0.08em uppercase; Inter 13px | #191C24; #6B7386 (index #98A0B0); #191C24 |
| Condition | `.cond b`, `.cond span` | Inter 14.5px / 700; 13px / 1.5 | #8A6414; #6B7386 |
| Application card | `.app h3`, `.app p`, `.app-tag` | Fraunces 19px / 500 / 30.78px, −0.024em; Inter 14px / 22.12px; JetBrains Mono 9.5px, 0.14em uppercase | #191C24; #3A4152; #98A0B0 |
| Cite line / links | `.cite-line`, `.cite-links a` | Fraunces 19.84px / 300 / 29.76px; Inter 14.5px | #3A4152; #191C24 |
| BibTeX | `.cite-box-h`, `#bibtex` | JetBrains Mono 10.5px, 0.16em uppercase; 12.2px / 19.76px | #6B7386; #3A4152 |
| Author | `.au b`, `.au span`, `.au a` | Inter 16px / 700, −0.015em; 13px; JetBrains Mono 12px | #191C24; #6B7386; #8A6414 |
| Footer | `.foot`, `.foot-r` | JetBrains Mono 10.5px, 0.1em uppercase; Inter 12px italic | #98A0B0; #6B7386 |
| Event title | `.ev-title` | Fraunces 16px / 600 | #191C24 |
| World-state bar / pane head | `.aw-bar`, `.aw-h` | JetBrains Mono 9.5px, 0.15em uppercase; Inter 11.5px / 700, 0.09em uppercase | #8A4406 label; #3A4152 |
| Tooltip | `.tip` | Inter 12.4px / 1.45 | #F6F1E7 |

## Tokens — Spacing & Shapes

| Element | Radius | Border | Shadow |
|---|---|---|---|
| Framework stage, chart and table blocks | 34px (`--r-xl`) | 1px #E2D9C6 | stage `0 30px 80px -40px rgba(60,44,20,.45)` (`--sh-3`); blocks `--sh-1` |
| Premise frame, pipeline panel, taxonomy columns, property box, finding cards, application cards | 24px (`--r-l`) | 1px #E2D9C6 | `0 1px 2px rgba(60,44,20,.05), 0 6px 18px -8px rgba(60,44,20,.14)` (`--sh-1`); premise frame and pipeline panel `0 2px 6px rgba(60,44,20,.06), 0 22px 50px -22px rgba(60,44,20,.28)` (`--sh-2`) |
| Condition chips, figure fold, BibTeX box | 16px (`--r-m`) | chips 1px dashed #D6CAB1; fold 1px #E2D9C6; BibTeX 1px #D6CAB1 | BibTeX `--sh-1` |
| Event terminal | 15px | 1px rgba(255, 138, 18, .34) | `0 0 0 1px rgba(255,255,255,.6) inset, 0 2px 8px rgba(70,44,12,.1), 0 34px 70px -34px rgba(60,38,10,.62), 0 0 44px -12px rgba(255,138,18,.34)` |
| World-state panel | 14px | 1px rgba(210, 190, 152, .62) | `0 0 0 1px rgba(255,255,255,.55) inset, 0 26px 60px -32px rgba(60,38,10,.55), -14px 0 40px -26px rgba(150,104,10,.65)` |
| Pipeline step, artifact card | 14px | active step 1px #E2D9C6; artifact 1px #E2D9C6 | active step `--sh-1` |
| Option row, pipeline note, read-out claim | 12px; 12px; 10px | 1px #E2D9C6; left 2.5px #E3BB63; left 2.5px #C0912F | claim `--sh-1` |
| Tooltip | 10px | none | `--sh-2` |
| Film subtitle plate | 8px | 1px rgba(255, 255, 255, .13) | none |
| Letter badge, option tile | 8px | none | none |
| Beacon, kicker disc, round controls, step numerals, cue dot | 50% | kicker disc 1px #D6CAB1; controls 1px #E2D9C6; numerals 1px #E2D9C6 | controls `--sh-1`; active numeral `0 4px 12px -4px rgba(192,145,47,.7)` |
| Pills (beacon tag, film controls, chart switch, legend chips) | 999px / 100px / 20px | tag 1px rgba(255, 138, 18, .4); switch and chips 1px #E2D9C6 | tag `0 8px 22px -12px rgba(70,38,8,.6)` |

## Layout Metrics

- **Containers**: `.wrap` is `min(1180px, 100% - clamp(28px, 6vw, 80px))`, 1180px at x=130–1310 at 1440 (sections 03, 06, 07). `.wrap-wide` is `min(1420px, 100% - clamp(24px, 5vw, 64px))`, 1376px at x=32–1408 (02, 04, 05). The premise uses `.pf-wrap`, `min(1360px, 78%)`, 1123.2px at x=158.4, and the framework strip `.mwm`, `min(1420px, 75%)`, 1080px at x=180. Four content widths on one page.
- **Hero**: Padding-top is `max(--hero-gap, --say-floor)`, where `--hero-gap` is `clamp(118px, 15vh, 198px)` (135px at 900 tall) and the script sets `--say-floor` to the statement's bottom plus 14px (141.3 + 14, rounded up to 156px). The stage is `aspect-ratio: 3840 / 2160` with `min-height: calc(100svh - sky-pad)`, so 1440×810 at y=156 and the hero is 966px. The observer box is `min(clamp(232px, 25.5vw, 388px), sky / .72)` wide at `left: clamp(4px, .7vw, 14px)`, `top: clamp(38px, 5vh, 70px)`. The statement's band starts 51.84px (`clamp(34px, 3.6vw, 60px)`) right of the observer and ends 365.9px from the right edge, a 645px band in which the 527.5px block is centred by auto margins.
- **Sections**: `.sec { padding: clamp(84px, 10vw, 150px) 0 }`, 144px at 1440; 02 ends with 115.2px (`clamp(70px, 8vw, 120px)`), and 07 with 44px. Heads stack kicker (26px), 16px, title (59.4px), 20px, lede, then `margin-bottom: clamp(44px, 5vw, 72px)`, 72px (20px in the premise). At 1440 the sections start at y=966 (01), 2056.3 (02), 3564.3 (03), 4661.2 (04), 6058.1 (05), 10415.7 (06) and 11648.7 (07); the page ends at 12,350.
- **01 Premise**: Head 1110–1211.4, caption 1231.4 (22px below it the frame), frame 1123.2×631.8 at y=1280.5 (16:9). 1280.5 + 631.8 + 144 = 2056.3.
- **02 Framework**: Head 2200.3–2380, 72px, stage 1080×927.1 at y=2452 with 21.6px padding (`clamp(14px, 1.5vw, 24px)`), a 34px control row and 14px gap, a 625.1px strip window (only two parties visible: a 650.9px Mental World Model panel and a 319.9px Target panel, 64px apart), 20px, then three 344.9px operator cells 188.8px tall. Margin-bottom 70px.
- **03 State**: Head 3708.3, tax grid at 3962.9, two 575px columns with a 30px gap, padding 26px; property box 44px below (4322.1–4517.2).
- **04 Mentis**: Head 4805.2, pipeline at 5056.9: `300px 1fr` with a 34px gap, so a 300px sticky rail (`top: 86px`, six 75px steps 6px apart) beside a 1042×785.4 panel at x=366; fold 26px below (5868.3–5914.1).
- **05 Evidence**: Head 6202.1 (208.8 tall), 72px, findings 6483–6698.8 (three 449.3px cards, gap 14px), 56px, chart A 6754.8 (1054.1 tall), B 7848.8 (726.7), C 8615.5 (793.3), table 9448.8 (782.9), each 40px apart. Chart bodies are `1fr 300px`, so a 1074px chart beside a 300px read-out; C is two 687px charts over a full-width read-out.
- **06 Reach**: Head 10559.7, conditions 10811.4 (three 385.3px chips, gap 12px), 40px, application grid 10966.9 (two 583px columns, gap 14px, 537.8 tall).
- **07 Cite**: Grid `1fr 1fr`, gap 43.2px (`clamp(22px, 3vw, 50px)`), two 568.4px columns at 11792.7; authors 57.6px below (12106.5, 1px #D6CAB1 rule, padding-top 26px, 124.5 tall); footer 34px below (12265, 1px #E2D9C6 rule, padding-top 18px); 44px bottom padding ends the page at 12,350.
- **Gaps between content**: With every block revealed, the empty stretch between one section's last block and the next kicker is 288px (144 + 144), and 328 to 329px where a 40px or 70px margin adds to it (02 to 03, 05 to 06).

| Breakpoint | Gutter | Body size | Hero line / section title | Grid change |
|---|---|---|---|---|
| 1536×825 | wrap (1536 − 1180)/2 = 178px; wide 58px | 17px | 37 / 56px | sections 150px padding; hero 1016px (152 + 864); page 12,639px |
| 1440×900 | 130px; wide 32px | 17px | 37 / 56px | as measured above; page 12,350px |
| 1280×800 | 50px; wide 32px | 17px | 37 / 56px | sections 128px; hero 865px; page 11,629px |
| ≤1080px (1024×768) | 30.7px (`100% - 6vw`); wide 25.6px | 17px | 27.7 / 45.06px | findings, pipeline (rail becomes a horizontal scroller of 210px steps), taxonomy, conditions, applications and cite stack to one column; read-outs move under the charts; sections 102.4px; page 13,931px |
| aspect ≤1:1 (768×1024) | 23px; wide 19.2px | 16px (≤860px) | 32 / 33.79px | hero gap `clamp(214px, 30vh, 296px)`, the statement centres under the clouds (y=281.5), the film becomes `contain` (768×432 at y=413), beacons 44px; ≤900px swaps the strip for the flat Figure 1 image (576px); C charts stack; sections 84px; page 12,946px |
| ≤560px (375×812) | 14px; wide 12px | 16px | 22.06 / 22.9 to 32.8px | sub-line hidden, beacons 30px, film 375×210.9 at y=255; titles shrink to fit until 21px and otherwise wrap (four of seven wrap to two 35px lines at 32.8px); ≤620px hides the footer tagline; page 14,101px |

No width from 375 to 1536 scrolls sideways (`scrollWidth` equals the viewport).

## Components

- **Top-bar lockup**: Right-aligned column with no background at rest: a 38px gold armillary mark, 13px gap, the Fraunces 22.32px #8A6414 wordmark, then a full-width 1px rgba(160, 124, 52, .34) rule and two JetBrains Mono 11.5px / 500 uppercase #3A4152 links 31.7px apart with padding 5px 1px. Hover turns a link #191C24 and draws a 1px #C0912F underline from the left over .4s `cubic-bezier(.2, .8, .2, 1)`. Past 72% of the viewport height (648px at 900) the bar gets `background: rgba(251,248,242,.82); backdrop-filter: blur(14px) saturate(1.3); box-shadow: 0 1px 0 rgba(214,202,177,.7), 0 10px 30px -22px rgba(60,44,20,.5)` and 10px vertical padding.
- **Sky statement**: Three lines in one column on the sky: Fraunces 37px / 600 #191C24, 11.7px, Inter 13.39px #6B7386, 13.5px, the cue (Inter 10.94px / 600, 0.17em, uppercase, #8A6414) with a 6px #C0912F dot whose `box-shadow` grows from `0 0 0 0 rgba(192,145,47,.5)` to `0 0 0 9px rgba(192,145,47,0)` every 2.6s. When a beacon opens, the block fades and moves `translate3d(-6px, -14px, 0)` over .3s.
- **Beacon** (`button.fp`, 52px). Layers, centred: a 176.8px glow `radial-gradient(circle, rgba(255,138,18,.46) 0%, rgba(255,138,18,.26) 30%, rgba(255,138,18,.10) 52%, rgba(255,138,18,0) 72%)` at scale .78 breathing between .62 and .9 opacity over 3.6s; a 13px core `radial-gradient(circle at 36% 32%, #fff 0 34%, #FFC24A 60%, rgb(255,138,18) 100%)` with `box-shadow: 0 0 0 2.4px rgba(255,255,255,.85), 0 0 14px 4px rgba(255,138,18,.95), 0 0 34px 12px rgba(255,138,18,.55), 0 1px 4px rgba(60,30,4,.4)`; two 17.7px rings (2.5px rgba(255, 247, 230, .98) border, orange glow) that pulse from scale .5 to 3.6, 1.8s apart. Hover or focus scales the glow to 1 and the core to 1.28, fades in a 40px corner-bracket reticle, and shows the pill tag with its bottom 28.6px above the beacon's centre (JetBrains Mono 10px / 500, 0.15em, #7A3A00 on rgba(255, 252, 246, .92), 1px rgba(255, 138, 18, .4), radius 999px, padding 5px 11px 4px, `blur(7px)`). The office beacon adds a lit skewed window (`skewY(11deg)`, 66.6×44.7px, warm white gradient).
- **Observer and event**: Opening a beacon parts the two cloud banks (back −4%/−6%, front +4%/+5%), raises the bust (`god-v2.webp`, a silver figure) through them over 1.6s `cubic-bezier(.19, .9, .22, 1)` with a 220×153px halo `radial-gradient(circle, rgba(255,246,224,.85) 0%, rgba(250,226,170,.38) 38%, rgba(250,226,170,0) 70%)`, and opens a terminal `clamp(292px, 31vw, 476px)` wide (446px at 1440, at (327, 358) for the office): a 16:9 #14110D screen with four 15px corner brackets, a subtitle plate (Inter 12.38px white on rgba(18, 13, 5, .56), radius 6px, speaker name in mono gold), a 2px orange seek line and a caption row (padding 7px 8px 7px 14px, Fraunces 16px / 600 title, two 26px icon buttons radius 7px, pressed #8A4406 on a 16% orange tint). A 1.6px orange line with a white dot draws from the terminal to the beacon over .62s. After the clip, a "World state" panel (`clamp(452px, 44vw, 690px)`, 633.6px at 1440) opens beside the bust with a 2.5px gold left edge, a JetBrains Mono 9.5px bar, and two screens 13px apart, the physical one ringed 1px rgba(47, 109, 174, .34) and the mental one ringed 1px rgba(111, 75, 183, .34), each with radius 9px; a fan of gold rays links the bust to it.
- **Kicker and section head**: A 26px disc (1px #D6CAB1, `linear-gradient(160deg, #FFFDF9, #F6F1E7)`, JetBrains Mono 10.5px #8A6414 numeral), 12px gap, the label in JetBrains Mono 11px with 0.26em tracking, uppercase #6B7386; 16px below, the Fraunces 56px title with one italic #8A6414 phrase; 20px below, the 18px Inter #3A4152 lede, with at most one sentence in #B03030 600 to 650.
- **Premise film frame**: 1123.2×631.8 (16:9), #EFE7D8, 1px #E2D9C6, radius 24px, `--sh-2`. The muted film starts when 35% is visible and stops when it leaves. A centred play cue (77.8px circle, rgba(24, 18, 9, .42), 1px rgba(255, 255, 255, .2), `blur(10px)`) shows when paused; subtitles in Inter 19.44px white on rgba(20, 15, 7, .5), radius 8px, padding 6.6px 13.2px; a pill of two 33.1px buttons (sound with a gold dot when muted, loop) on rgba(24, 18, 9, .44) about 42px from the right edge and 20px from the bottom; a 2px rgba(255, 255, 255, .14) progress line filled #C0912F.
- **Framework strip**: On a #F6F1E7 stage (radius 34px, `--sh-3`), white panels with 2px #0754B4 (or #DE8F8F) borders and 18.1px radius hang under arrow-shaped banners (#0754B4 or #D77A79, Trebuchet MS 20.26px / 700 white, a hexagon portrait on the left, a tick pill on the right). Inside, 2px-bordered cells (#8DACDF on #EFF7FE; #3B8D93 on #E8F1F2; #DE8F8F on #F9F0EF) hold photos, clips and Comic Sans speech bubbles, dimmed to .12 opacity until their step plays. Gradient arrows (`linear-gradient(90deg, #D9EDEA, #3E9A8F)`, `#F9DEDD → #DF817D`, `#CFDFF7 → #1F63C4`) sit between panels. The strip slides one party per step (.9s `cubic-bezier(.66, 0, .2, 1)`); below it three operator cells (padding 15px 17px; 34.8px discs #3E9A8F, #E8827F, #1F63C4 with Newsreader italic white symbols) sit at .34 opacity and turn opaque on #FFFDF9 when their step runs. Two 34px round controls (#FFFDF9, 1px #E2D9C6, `--sh-1`, 17px #3A4152 icons; hover border #E3BB63 and 1px lift) pause or advance it.
- **Taxonomy column**: 575px, padding 26px, radius 24px, 1px #E2D9C6, `--sh-1`, background `linear-gradient(170deg, #F3F8FE, #FFFDF9 55%)` (violet #F8F5FE for the mental side). Head row: a Newsreader italic 23px symbol and a Fraunces 19px / 500 label over a 1px #E2D9C6 rule. Rows are 48px buttons (padding 12px 4px, Inter 14.8px) with a 16px toggle (radius 5px, 1px #D6CAB1, "+" that turns 45° and #E3BB63) and a JetBrains Mono 10px #98A0B0 count; opened leaves are 9px 12px cards on rgba(255, 255, 255, .75), radius 10px.
- **Property box**: #FFFDF9, radius 24px, 1px #E2D9C6, `--sh-1`; a 39px tag strip (padding 11px 22px, JetBrains Mono 10.5px, 0.18em, #FFFDF9 on `linear-gradient(90deg, #1E4374, #4A2E85)`), then Inter 15px #3A4152 text around a centred Newsreader italic 17px inequality (padding 20px 22px 22px).
- **Pipeline rail and panel**: Steps are 300px buttons (padding 13px 14px, radius 14px, transparent border) with a 29px numeral disc (#EFE7D8, 1px #E2D9C6, JetBrains Mono 12px / 600 #6B7386) joined by a 1px fading #D6CAB1 line; the active step is #FFFDF9 with a 1px #E2D9C6 border and `--sh-1`, its disc `linear-gradient(150deg, #E3BB63, #C0912F)` with white text. The panel is #FFFDF9, radius 24px, `--sh-2`, min-height 520px: a header band (`linear-gradient(120deg, #F6F1E7, #FFFDF9)`, padding 18px 22px 14px) with a gold mono kicker, a Fraunces 22px heading and Inter 14px #6B7386 text; then artifact cards (#FBF8F2, 1px #E2D9C6, radius 14px; a #F6F1E7 mono header with a 7px channel dot in #2F6DAE, #6F4BB7, #1F8A86 or #C2543D; key-value rows `118px 1fr`), and a note with a 2.5px #E3BB63 left rule on #F6F1E7.
- **Finding card**: 449.3px, padding 20px 20px 22px, radius 24px, 1px #E2D9C6, `linear-gradient(165deg, #FFFDF9, #F6F1E7)`, `--sh-1`, a 3px top bar `linear-gradient(90deg, #C0912F, #E3BB63, transparent)`. Mono label, then a 46.4px Fraunces #8A6414 number ("+56.6", "−12.1", "+3.5") with a 20.4px #6B7386 suffix, then Inter 13.8px text with bold numbers and a #B03030 claim.
- **Chart block**: #FFFDF9, radius 34px, 1px #E2D9C6, `--sh-1`. Header band padding 22px 30px 16px on `linear-gradient(120deg, #F6F1E7, #FFFDF9)` with a 26px letter badge (radius 8px, `linear-gradient(150deg, #3A4152, #191C24)`) and a Fraunces 25.6px heading. Charts are inline SVG: dashed #E2D9C6 gridlines (`2 5`), JetBrains Mono 10px #98A0B0 ticks, a 1.6px dashed (`7 5`) #C0912F "human 98.5" line, model lines at 1.7px and .82 opacity with a 3px #191C24 average, rounded bars (radius 4px) with white per-model dots, and a #F5DFA6 band on the selected rung. Legend chips are JetBrains Mono 10.5px pills (padding 4px 10px, 1px #E2D9C6 on #FBF8F2). The 300px read-out (padding 20px, left rule #E2D9C6, `linear-gradient(180deg, #F6F1E7, #FFFDF9)`) changes when a rung or bar is clicked; its claim box has a 2.5px #C0912F or #B03030 left rule.
- **Ladder table**: JetBrains Mono 12.4px, cells padding 8px 9px, right-aligned, 1px #E2D9C6 row rules, 1px #D6CAB1 under the header, family group headers; AVG column 600 on rgba(240, 232, 216, .4); the S6 row bold with a #F5DFA6 gradient when selected; ablation rows #6B7386; the human row italic #8A6414. Rows highlight #F6F1E7 on hover.
- **Condition chip and application card**: Chips are 385.3px, padding 16px 18px, radius 16px, 1px dashed #D6CAB1 on rgba(255, 253, 249, .7). Cards are 583px, padding 22px 24px 24px, radius 24px, 1px #E2D9C6, #FFFDF9, `--sh-1`, a 34px line icon (stroke 1.5, #191C24 at .9), a Fraunces 19px heading, 14px text and a 9.5px mono tag 18px from the top right; hover lifts 3px and switches to `--sh-2`.
- **BibTeX box and links**: Box radius 16px, 1px #D6CAB1, `--sh-1`; a 40px #F6F1E7 header with "BIBTEX" and a gold "COPY" (copied state "copied" for 1.8s); code padding 16px. Links "Paper", "Code", "Homepage" sit 20px apart with a 1.5px #E3BB63 underline (renders 1px at 1×) and 3px padding; hover #8A6414.
- **Authors row**: Flex row with a 1px #D6CAB1 top rule: Inter 16px / 700 names (Hao Fei linked with a 1px #D6CAB1 underline), italic #8A6414 "(Correspondence)", 13px #6B7386 affiliations, a JetBrains Mono 12px #8A6414 email, and the Oxford and NUS logos 44px tall at .9 opacity with `mix-blend-mode: multiply`, pushed right.
- **Dot field**: Behind each section a viewport-fixed canvas, clipped to the section's band, draws a 19px lattice of 1px dots in rgba(160, 140, 96, .157) with rgba(47, 109, 174, .18) and rgba(122, 85, 196, .17) accents that bob 0.9px. Within 340px of the pointer, dots fall up to 52px toward it, grow to 3.3px and darken, over a faint gold-to-violet radial glow.
- **Scroll reveal**: Heads, the film, taxonomy, property box, pipeline, fold, finding cards, chart and table blocks, conditions, application cards, cite grid and authors start at opacity 0 and 22px down, and ease in over .9s `cubic-bezier(.16, 1, .3, 1)` once their top passes 88% of the viewport (`rootMargin: 0px 0px -12% 0px`), 70ms apart. Reduced motion shows everything at once.
- **Tooltip**: Fixed, max 280px, padding 9px 12px, radius 10px, rgba(25, 28, 36, .95), Inter 12.4px #F6F1E7, bold #F3D68F, mono kicker #A9B0C0, `--sh-2`.

## Page Modules

| Module | Present | How it is styled |
|---|---|---|
| Navbar | Present but non-standard | only a right-aligned wordmark lockup with two mono links; transparent until 648px of scroll |
| Title | Present but non-standard | the paper title appears only as the 22px wordmark; the 37px hero line is a claim, not the title |
| Authors | Yes, at the bottom only | names, affiliations, email and logos in section 07 at y=12,106 |
| Affiliations | Yes, at the bottom only | Oxford and NUS text and logos in the same row |
| Venue badge | No (absent from the source) | the BibTeX is `@article` with `eprint = {2607.27201}`; no venue line anywhere |
| Link buttons | Present but non-standard | two mono text links in the top bar and three underlined text links in section 07; no buttons |
| Teaser | Present but non-standard | a full-bleed looping city film with clickable event beacons instead of a figure |
| Abstract | No (absent from the source) | the ledes carry the argument section by section |
| Video | Yes | hero loop, a narrated premise film, event clips, and clips inside the framework strip |
| Method figure | Present but non-standard | Figure 1 redrawn as an animated strip (static image under 900px); the pipeline as an interactive rail and panel; the paper's pipeline figure inside a closed fold |
| Key results | Yes | three gold-number finding cards |
| Results charts | Yes | three interactive chart blocks with read-out asides |
| Results table | Yes | the ladder table with clickable rows |
| Applications | Yes | three condition chips and four application cards |
| BibTeX | Yes | header-banded box with a copy button |
| Footer | Yes | mark, mono line and an italic tagline |

## Adapting to Other Content

- **More authors**: Put a byline in the statement, 13.5px under the cue, in Inter 13.39px #6B7386 (the sub-line style), and keep the section-07 row for full affiliations. The first line adds 33.6px to the statement and each wrapped line 20.1px more; because the script keeps 14px of sky below it, one line moves the film down to y=189 and makes the hero 999px tall at 1440. In section 07, more names extend the flex row with 57.6px gaps (`clamp(24px, 4vw, 60px)`) and wrap as 97.5px blocks.
- **More affiliations**: Add logos to `.au-logos` at 44px height with 22px gaps; each 44×44 logo widens the group by 66px, and the row wraps when the names and logos pass 1180px.
- **A results table**: Use the ladder-table recipe inside a table block: 1376px wide at 1440 with 24px side padding, JetBrains Mono 12.4px cells, 38px rows, a shaded AVG column and a #F5DFA6 selected row.
- **Long publication or news lists**: Use taxonomy rows: 48px rows of Inter 14.8px with JetBrains Mono 10px #98A0B0 dates on the right, 1px rgba(226, 217, 198, .6) separators, inside a 24px-radius #FFFDF9 card with 26px padding, in the 1180px column.
- **No city film**: Put a 16:9 still of the scene in `.hero-stage` with `object-fit: cover; object-position: 50% 0`. It renders 1440×810 at y=156, the hero stays 966px, and the beacons can stay because they are placed by frame fractions. Paint `--hero-sky` with the still's top-row color.
- **No scene artwork at all**: Drop the stage and `min-height`; the hero becomes the 156px sky band with the statement, the fade and the cloud corner, and the 01 kicker lands at y=300 (156 + 144).
- **No observer or beacons**: Remove `.wm` and `.fp-layer` but keep `--wm-left` and `--wm-w`, so the statement stays at x=487.9; drop the cue line and the statement ends at 110.1, so the 135px `--hero-gap` takes over and the film moves up to y=135 (hero 945px).
- **No premise film**: Show a figure in the same frame (1123.2px wide, radius 24px, 1px #E2D9C6, `--sh-2`), at its own aspect ratio; a 16:9 figure keeps the 631.8px height.
- **No interactive charts**: Put static figures in chart blocks: a 1374px inner width at 1440, or 1074px beside a 300px text read-out.

## Do's and Don'ts

- Do keep gold for meaning that belongs to the page itself: #8A6414 for the wordmark, kicker numerals, cue and one italic phrase per section title, #C0912F for dots, rules and the human reference.
- Do keep physical blue (#2F6DAE, #1E4374) and mental violet (#6F4BB7, #4A2E85) on every chart, symbol and pane, with teal #1F8A86 for observation and coral #C2543D for the target.
- Do paint the hero sky with the film's own top-row color and keep the film at `opacity: .999` under the multiply grain; the CSS notes that without it the seam returns.
- Don't ship the hero film as it is. `city.mp4` is 34.3 MiB (35,975,118 bytes) of HEVC (`hvc1`) at 3840×2160 for a 10.08s loop, with `preload="auto"`, no `poster`, no second `<source>`, and its `moov` index after the 35.9 MB `mdat`, so playback cannot start until the end of the file is fetched. Headless Chrome on this machine never shows it: the first screen is 98% #EDE2D4 with three beacons on nothing. Offer an H.264 or AV1 source at 1920 wide, a poster frame, and a fast-start file.
- Don't add the rest without counting it: `motivation.mp4` 11.6 MiB (metadata preload), nine event clips 12.1 MiB in total on click, the two cloud PNGs 2.3 MiB loaded at once, `fig1-teaser.jpg` 4.4 MiB shown only under 900px (the narrowest screens get the heaviest still), and `mentis-pipeline.jpg` 3.0 MiB behind a closed fold.
- Don't leave the authors at the foot of the page. The names and the Oxford and NUS logos first appear at y=12,106 of 12,350 at 1440 (98% down) and at y=12,396 of 12,639 at 1536; the first viewport has no author, affiliation or venue line.
- Don't combine 144px section padding with late reveals. In a scroll simulation at 1,000px/s (100px every 100ms) at 1440×900 the largest empty band reached 568px of the 900px viewport, and 27 of 115 positions had an empty band of at least 300px; with all blocks revealed the largest band is 329px and 13 positions reach 300px.
- Don't use #98A0B0 for the 9.5–10.5px labels (finding labels, application tags, branch counts, footer); it reaches 2.48:1 on #FBF8F2. The hero sub-line #6B7386 reaches 3.72:1 on #EDE2D4 and about 3.45:1 on the sampled film sky #e6dacd.
- Don't rely on Fraunces SOFT or WONK; the font request does not include those axes and they render nothing.

## Surfaces

The page is #FBF8F2 under a fixed multiply grain at opacity .4. The hero is #EDE2D4 (or the sampled band gradient) above a full-bleed film, closed by an 81px `linear-gradient(180deg, rgba(251,248,242,0) 0%, rgba(251,248,242,.5) 52%, #FBF8F2 100%)`. Each section has a `::before` backdrop masked to transparent over its first and last 158.4px (`clamp(80px, 11vw, 190px)`): 01 `linear-gradient(180deg, #FBF8F2 0%, #F6F1E7 46%, #FBF8F2 100%)`; 02 `radial-gradient(120% 62% at 50% 12%, #F6F1E7, transparent 62%)`; 03 `linear-gradient(180deg, #FBF8F2, #F6F1E7 50%, #FBF8F2)`; 04 `radial-gradient(90% 52% at 12% 12%, #F3F8FE, transparent 62%), radial-gradient(80% 50% at 90% 34%, #F8F5FE, transparent 62%), #FBF8F2`; 05 flat #FBF8F2; 06 `linear-gradient(180deg, #FBF8F2, #F6F1E7)` with the bottom unmasked; 07 `linear-gradient(180deg, #F6F1E7, #EFE7D8)` unmasked. Content sits on #FFFDF9 cards with 1px #E2D9C6 borders and warm brown shadows; #F6F1E7 marks header bands and read-outs. Glass surfaces (the terminal, the world-state panel, film controls) use translucent warm whites or dark plates with `backdrop-filter: blur(10px–18px)`. There is no dark theme.

## Imagery

The signature image is the hero film: an isometric, illustration-like miniature city (terracotta #e08040 and white towers, olive trees, grey roads, a teal pool and a glass stadium), cream cloud banks and orange birds behind the skyline, looping every 10.08s. Over it, three CSS beacons. The observer is a silver bust with a gold halo (`god-v2.webp`, 85 KB) between two painted cream cloud PNGs. The premise film is a hand-drawn blue-ink sketch on grid paper (a robot with a magnifier, a woman, a cupboard) with handwritten captions and red and green marks. Event clips and strip clips are photoreal scenes of people in offices, kitchens and parks; the strip adds round portrait photos and comic speech bubbles. The mark is a gold armillary sphere. Application icons are 34px line drawings. University logos are full-color PNGs multiplied into the paper.

## Layout

A full-bleed stage (sky band, statement, film with beacons, cloud corner) is followed by seven numbered sections on ivory, each with a left-aligned head and a lede, in four widths: the 1123px premise film, the 1080px framework strip, 1180px columns for state, reach and cite, and 1376px wide columns for the pipeline and results. The results section is the longest (4,358px at 1440), with three finding cards, three chart blocks with right-hand read-outs and the full table. Authors, logos and the footer close the page at 12,350px.

## Agent Prompt Guide

Quick colors: page #FBF8F2, cards #FFFDF9, band #F6F1E7, frame #EFE7D8, hero sky #EDE2D4, text #191C24, secondary #3A4152, muted #6B7386, faint #98A0B0, rule #E2D9C6, strong rule #D6CAB1, gold #C0912F, light gold #E3BB63, gold ink #8A6414, glow #F5DFA6, physical #2F6DAE and #1E4374, mental #6F4BB7 and #4A2E85, teal #1F8A86, coral #C2543D, key red #B03030, beacon #FF8A12.

1. "Build a hero 966px tall at 1440 on #EDE2D4: a 156px sky band, then a full-bleed 16:9 looping film (1440×810, `object-fit: cover; object-position: 50% 0`) whose sky matches the band. Centre a 527px block in the sky at y=37.6: 'A world model needs two states.' in Fraunces 37px / 600 #191C24 with −0.026em tracking, 11.7px below an Inter 13.39px #6B7386 line, 13.5px below an Inter 10.94px / 600 uppercase #8A6414 cue with 0.17em tracking after a 6px #C0912F pinging dot. Put a gold mark and a Fraunces 22.32px #8A6414 wordmark top right over a 1px rgba(160,124,52,.34) rule and two JetBrains Mono 11.5px / 500 uppercase #3A4152 links. Add three 52px beacons on the film: an orange radial glow (rgba(255,138,18,.46) to 0 at 72%), a 13px white-to-#FFC24A-to-#FF8A12 core with a white rim, and pulsing white rings."
2. "Make a section head and a finding card on #FBF8F2: a 26px disc with a 1px #D6CAB1 border and a #8A6414 JetBrains Mono 10.5px numeral, 12px from an uppercase JetBrains Mono 11px #6B7386 label with 0.26em tracking; 16px below, a Fraunces 56px / 400 title in #191C24 with −0.032em tracking and one italic phrase in #8A6414; 20px below, an Inter 18px #3A4152 lede. The card is 449px, padding 20px 20px 22px, radius 24px, 1px #E2D9C6, `linear-gradient(165deg, #FFFDF9, #F6F1E7)`, shadow `0 1px 2px rgba(60,44,20,.05), 0 6px 18px -8px rgba(60,44,20,.14)`, a 3px top bar from #C0912F through #E3BB63 to transparent, a JetBrains Mono 10px #98A0B0 label, a Fraunces 46.4px #8A6414 number with a 20px #6B7386 suffix, and Inter 13.8px #3A4152 text with one #B03030 claim."
3. "Make a chart block 1376px wide: #FFFDF9, radius 34px, 1px #E2D9C6, the same soft shadow. Header band padding 22px 30px 16px on `linear-gradient(120deg, #F6F1E7, #FFFDF9)` with a 26px badge (radius 8px, `linear-gradient(150deg, #3A4152, #191C24)`, white JetBrains Mono 12px / 600) and a Fraunces 25.6px / 500 heading, then an Inter 14px #6B7386 line. Body `1fr 300px`: an SVG line chart with dashed #E2D9C6 gridlines, JetBrains Mono 10px #98A0B0 ticks, a 1.6px dashed #C0912F human line, blues #1E4374 to #A3C6E7 and violets #4A2E85 to #A98BE8 at 1.7px with a 3px #191C24 average; and a read-out aside with padding 20px, a 1px #E2D9C6 left rule, `linear-gradient(180deg, #F6F1E7, #FFFDF9)`, a 9.5px #8A6414 mono kicker, a 15.5px / 600 heading and a claim box with a 2.5px #B03030 left rule."

## Similar Pages

- In this gallery, `eccv-2026-octworld` and `cvpr-2025-category` also build the first screen around footage behind the headline; `iclr-2026-pa3ff` and `eccv-2026-guide` set Fraunces headlines on warm paper with one accent color and step cards; `arxiv-2026-so-arena` shares the numbered mono kickers, serif section titles with colored italics and fade-in reveals.
- Explorable-explanation pages that put a clickable scene in the hero and reveal the argument chapter by chapter; their styling was not checked here.

## Quick Start

```css
@import url("https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,300..800;1,9..144,300..700&family=Inter:wght@300..800&family=JetBrains+Mono:wght@400;500;600&family=Newsreader:ital,opsz,wght@1,6..72,300..600&display=swap");
:root {
  --paper: #FBF8F2;
  --paper-2: #F6F1E7;
  --paper-3: #EFE7D8;
  --white: #FFFDF9;
  --hero-sky: #EDE2D4;
  --ink: #191C24;
  --ink-2: #3A4152;
  --ink-3: #6B7386;
  --ink-4: #98A0B0;
  --gold: #C0912F;
  --gold-2: #E3BB63;
  --gold-3: #8A6414;
  --gold-glow: #F5DFA6;
  --phy: #2F6DAE;
  --phy-dk: #1E4374;
  --phy-lt2: #F3F8FE;
  --ment: #6F4BB7;
  --ment-dk: #4A2E85;
  --ment-lt2: #F8F5FE;
  --teal: #1F8A86;
  --coral: #C2543D;
  --green: #2E8B57;
  --red: #B03030;
  --line: #E2D9C6;
  --line-2: #D6CAB1;
  --beacon: 255, 138, 18;
  --r-m: 16px;
  --r-l: 24px;
  --r-xl: 34px;
  --sh-1: 0 1px 2px rgba(60,44,20,.05), 0 6px 18px -8px rgba(60,44,20,.14);
  --sh-2: 0 2px 6px rgba(60,44,20,.06), 0 22px 50px -22px rgba(60,44,20,.28);
  --sh-3: 0 30px 80px -40px rgba(60,44,20,.45);
  --ff-d: "Fraunces", "Iowan Old Style", Georgia, serif;
  --ff-b: "Inter", "Helvetica Neue", Arial, sans-serif;
  --ff-m: "JetBrains Mono", ui-monospace, SFMono-Regular, Menlo, monospace;
  --ff-x: "Newsreader", Georgia, "Times New Roman", serif;
  --wrap: 1180px;
  --wrap-w: 1420px;
}
body { margin: 0; background: var(--paper); color: var(--ink); font: 400 17px/1.62 var(--ff-b); letter-spacing: -.005em; }
.wrap { width: min(var(--wrap), calc(100% - clamp(28px, 6vw, 80px))); margin-inline: auto; }
.sec { padding: clamp(84px, 10vw, 150px) 0; }
.kicker { display: flex; align-items: center; gap: 12px; margin: 0 0 16px; font: 400 11px var(--ff-m); letter-spacing: .26em; text-transform: uppercase; color: var(--ink-3); }
.sec-title { margin: 0; font: 400 clamp(2.05rem, 4.4vw, 3.5rem)/1.06 var(--ff-d); letter-spacing: -.032em; font-variation-settings: "opsz" 90; }
.sec-title em { font-style: italic; color: var(--gold-3); }
```

## Provenance

- **URL:** https://mental-world.github.io/
- **Paper:** Mental World Modeling, Hao Fei (University of Oxford, corresponding) and Yiran Zhao (National University of Singapore). Code github.com/mental-world/Mentis.
- **Venue:** arXiv preprint 2607.27201 (July 2026; arXiv API `published` 2026-07-29T17:59:39Z, primary category cs.CL, no journal reference), not yet accepted at a venue. The page's BibTeX is `@article` with `eprint = {2607.27201}` and `archiveprefix = {arXiv}`.
- **Selection reason:** Added on the maintainer's suggestion on 2026-11-25, outside the two-round design selection. As a preprint it falls outside the gallery's venue rules and was not judged in the rounds.
- **Template credit:** None stated. Hand-written HTML ("project page v2" in the stylesheet header) with one `style.css` built on custom properties and ES modules for the hero stage, framework strip, taxonomy, pipeline and charts; the chart numbers are transcribed from the paper (`charts.js` header).
- **Evidence used:** `tools/computed_style.py` render at 1440×900 with screenshot color share (`tools/snap.py`); DevTools probes of computed styles and boxes at 1440 with reveals forced, at 1536×825, 1280×800, 1024×768, 768×1024 and 375×812; a full-page capture at 1440; a probe of the opened Office Floor event; a scroll simulation of empty viewport bands with and without reveals; a pixel comparison of Fraunces SOFT, WONK and opsz settings; `index.html`, `style.css`, `main.js` and the imported modules via curl; media sizes and the `city.mp4` box headers via HTTP range requests; arXiv API metadata; the maintainer's capture in the user's Chrome at 1536×825 (device pixel ratio 1.25) for the playing hero; 2026-11-25.
