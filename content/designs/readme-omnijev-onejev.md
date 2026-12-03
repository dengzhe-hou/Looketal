# OneJev — README Reference

> A model's arcade cabinet, with a pixel-art marquee in black and signal red, a seven-language switch and two rows of square brand tags, then a run of dotted-grid scoreboards that do the boasting before the commands take over.

**Theme:** both

Read from `README.md` on the default branch `main` of github.com/OmniJev/OneJev (last commit touching the file e11f9ab "news 1.7g", 2026-12-01, read 2026-12-03). Evidence is the raw Markdown (209 lines, 11,393 bytes), the HTML that GitHub's API returns for it, a first-screen capture at a 968×605 window, a 968×1815 tall capture and a full-length 968×6086 capture (the README column is 920px wide, 856px content width), element boxes measured in that render, the shields.io SVGs for the ten badge URLs, the eleven SVG files fetched from `assets/` and the star-history SVG. The render includes the Primer `width-fit` and `d-block` classes, which matter only for attached videos, and this README has none. y values below are in the 968px-wide frame at scale 1, where the README box starts at y≈24 with its "README.md" file bar and the content at y≈94. GitHub sets the type (its system stack, Segoe UI in the Windows captures), the 16px body size and the heading rules. The README adds no text title, and its only heading emoji is the 🔥 of News.

## Overview

The page opens like the marquee of an arcade machine. A full-width banner (856×201) draws a pixel-art monitor with a red eye, a chunky pixel wordmark "OneJev" with a drop shadow, a red "1.6" chip and three monospace lines (the subtitle, "screens, photos, video, text > calibrated answers" and "0.8B / 4B / 9B / 27B one forward pass Apache-2.0") on a faint dot grid. Under it come a centred line of seven language names with English in bold, two centred rows of 20px `flat-square` badges in brand colors, each with a logo, and a two-line plain paragraph that says what the model does. There is no h1. From there the README is ten plain h2 sections. The first four are a dated News list and three sections of full-width chart plates (a progress chart, four leaderboards, benchmark bars and a latency chart) drawn in the banner's black, grey and red on the same dot grid, each switched to a dark version with `<picture>`. The second half is practical, with four h3 options and seven `bash` blocks under Quick start and Training, then Friendly Links, a one-link License, a pair of half-width xkcd-style growth charts and a `bibtex` block. The README is about 6,040px tall, and the eight images fill about 2,420px of it (40%).

## Header Block

The header has no wrapping div. Each part is its own `<p align="center">`, and the intro paragraph that ends it is left-aligned.

1. **Banner** at y≈94–295 is `<p align="center">` holding `<picture>`, `<source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">` and `<img alt="OneJev, a Multimodal System One Decision Model" src="assets/banner.svg" width="100%">`. The SVG is 921.6×216pt (1229×288px), so `width="100%"` renders it 856×201. GitHub wraps it in `<themed-picture>` and does not link it to the file. The name exists only in this image and its alt text.
2. **Language line** at y≈317–341 is `<p align="center"><b>English</b> · <a href="assets/README_zh.md">简体中文</a> · <a href="assets/README_zh-Hant.md">繁體中文</a> · <a href="assets/README_ja.md">日本語</a> · <a href="assets/README_ko.md">한국어</a> · <a href="assets/README_th.md">ภาษาไทย</a> · <a href="assets/README_tr.md">Türkçe</a></p>`, one line of 16px text. The current language is bold and unlinked, the other six are link blue, and each name is written in its own script.
3. **Badge row 1** at y≈357–377 is `<p align="center">` with five `<a href="..."><img alt="..." src="https://img.shields.io/badge/...?style=flat-square&logo=...&logoColor=..."></a>` lines, which GitHub joins with single spaces (4px). They render 171, 161, 99, 167 and 121px wide, so the row spans 736px (x≈116–852). This row is where to get or try the model (Hugging Face, ModelScope, Demo, GitHub, Website).
4. **Badge row 2** at y≈399–419 is a second `<p align="center">` with five more badges, 135, 141, 99, 107 and 125px wide, spanning 624px (x≈172–796). This row is the data, license and stack (Data, License, Engine, PyTorch, Transformers). Details in Badges.
5. **Intro** at y≈441–489 is a plain left-aligned paragraph, `OneJev is a multimodal System One decision model based on [Qwen](https://huggingface.co/Qwen). It returns calibrated probabilities for typed questions about screenshots, photos, videos and text in a single forward pass. Available in 0.8B, 4B, 9B and 27B.`, two lines at 16px. `## 🔥 News` follows at y≈513.

The first screen (605px tall) ends inside the first News item, so it shows the whole banner, the language line, both badge rows, the intro and the 🔥 News heading. There is no venue line, no paper and no author line. The project is named as a team only in the BibTeX (`author = {{OmniJev Team}}`).

## Badges

All ten badges use `style=flat-square`, so each is 20px tall with square corners, no gradient and 11px Verdana text. Labels sit on shields.io's default #555555 and the text is white (#ffffff), except the Hugging Face and Transformers messages, which shields.io sets in #333333 because #ffd21e is light. Every badge has a logo, white on the label except the two Hugging Face logos, which are `logoColor=black`. The message colors are hex values written in the URL path (`Demo-Try_it-F83800`) and are the brands' own colors, apart from the two that belong to OmniJev. The Demo badge's #f83800 is the banner red, and the Engine badge carries a custom logo, a pixel mark (a blue block meeting a red, orange and green chevron) passed as base64 SVG data (`logo=data:image/svg%2bxml;base64,...`).

| Label | Message | Color (hex) | Style | Links to |
|---|---|---|---|---|
| Hugging Face (Hugging Face logo, black) | OneJev1.6 | #ffd21e, message text #333333 (label #555555) | flat-square, 171×20, `logo=huggingface&logoColor=black` | huggingface.co/collections/OmniJev/onejev16 |
| ModelScope (ModelScope logo) | OneJev1.6 | #624aff (label #555555) | flat-square, 161×20, `logo=modelscope` | modelscope.ai/organization/OmniJev |
| Demo (Gradio logo) | Try it | #f83800 (label #555555) | flat-square, 99×20, `logo=gradio` | huggingface.co/spaces/BradNLP/OneJev |
| GitHub (GitHub logo) | OmniJev/OneJev | #181717 (label #555555) | flat-square, 167×20, `logo=github` | the repository itself |
| Website (Chrome logo) | OneJev | #0a84ff (label #555555) | flat-square, 121×20, `logo=googlechrome` | omnijev.github.io/OneJev/ |
| Data (Hugging Face logo, white) | OneJev-Data | #ff9d00 (label #555555) | flat-square, 135×20, `logo=huggingface` | huggingface.co/datasets/OmniJev/OneJev-Data |
| License (Apache feather) | Apache 2.0 | #d22128 (label #555555) | flat-square, 141×20, `logo=apache` | `LICENSE` in the repo |
| Engine (pixel chevron mark in #3a86ff, #ef476f, #f28e2b and #00a890) | Flide | #00a890 (label #555555) | flat-square, 99×20, base64 SVG logo | github.com/OmniJev/Flide |
| PyTorch (PyTorch logo) | 2.6+ | #ee4c2c (label #555555) | flat-square, 107×20, `logo=pytorch` | pytorch.org |
| Transformers (Hugging Face logo, black) | 5+ | #ffd21e, message text #333333 (label #555555) | flat-square, 125×20, `logo=huggingface&logoColor=black` | github.com/huggingface/transformers |
| (language line) | English · 简体中文 · 繁體中文 · 日本語 · 한국어 · ภาษาไทย · Türkçe | body #1f2328 for the bold current language, link blue #0969da for the rest | plain text links in a centred `<p>` | `assets/README_<lang>.md` |

The two rows mix where-to-get badges with version requirements (PyTorch 2.6+, Transformers 5+) and carry no status badges (stars, downloads, CI). The colors are brand colors rather than one palette, so the rows read as a strip of logos. Only the Demo badge's #f83800 and the Engine badge's #00a890 come from the project itself.

Other colors on the page are GitHub's own, not chosen by the author. Body text is #1f2328, links are #0969da, heading rules are #d1d9e0 and code blocks sit on #f6f8fa. The chart plates are Matplotlib 3.10.9 SVGs whose palette is read from their fills. In the light set the background is #fefefe inside a #ffffff figure patch, the dot grid is #dcdcdc, ink and table header bars are #1e1e1e, secondary text and the comparison bars are #6b6b6b and #c4c4c4, OneJev bars and highlight rows are signal red #f83800 and the 10-question bars in the speed chart are salmon #f87858. The dark set (`*-dark.svg`) swaps the background to #1e1e1e, ink to #fefefe, the dot grid to #3a3a3a, grey text to #abbab9 and the comparison bars to #5a5a5a, and makes #f87858 the main red and #f83800 the second. The downloads chart draws its line in #f83800 on a #ffffff background, and the star-history chart, served by api.star-history.com, draws its line in its own #dd4528.

## Section Outline

| Level | Text | What it holds |
|---|---|---|
| (no heading) | banner image | the banner, the language line, two badge rows and the two-line intro |
| h2 | 🔥 News | five dated bullets, newest first, the newest with a second 🔥 |
| h2 | Decision Index (public part) | two full-width `<picture>` charts, the 1.6-versus-1.5 progress chart and four top-ten leaderboards |
| h2 | Other benchmarks | one full-width `<picture>` chart of four benchmarks, then a one-line plain caption paragraph |
| h2 | Speed | one full-width `<picture>` latency chart, no caption |
| h2 | Quick start | a one-sentence lead, h3 "Option A: Flide", h3 "Option B: llama.cpp", h3 "Option C: Docker" (each a sentence and a `bash` block), h3 "Send a request" (a `bash` heredoc with a JSON request, two paragraphs on the answer fields and example links) |
| h2 | Training | a `bash` block with a commented A/B choice, two paragraphs, h3 "Fine-tune" (a paragraph, a `bash` block, a dot-joined config link line, a paragraph, a `bash` block) |
| h2 | Friendly Links | five bullet links |
| h2 | License | one link, `[Apache 2.0](LICENSE)` |
| h2 | Stars and downloads | two 49% charts side by side in a plain `<p>` |
| h2 | Citation | a `bibtex` block (`@misc{onejev2026`), the last thing on the page |

Absent from the source are a text title (no h1 at all), authors, affiliations, a paper or arXiv link, a venue line, a table of contents, any Markdown table (every score is in an image, with the numbers repeated in the alt text), a model zoo table (the sizes are named in the intro, the banner and the config links), `<details>` drawers, GitHub alerts, a teaser video or GIF, acknowledgements, a contact section and a footer.

Present but unusual are the following.

- The name and version existing only in the banner SVG and its alt text.
- Seven translations kept in `assets/`, each with its own localized chart set (`assets/ja/`, `assets/ko/`, `assets/zh/`, `assets/zh-Hant/`, `assets/tr/`), except Thai, which reuses the English charts. Each translation links back to the English README by its absolute GitHub URL.
- Every chart, including the banner, as a light and dark SVG pair, all set in one pixel-and-monospace look on a dot grid, with the text drawn as paths (no `<text>` elements).
- Long alt texts that carry every number in the chart (`0.8B 48.82 vs 42.71 (+6.1), 4B 62.01 vs 54.89 (+7.1), ...`).
- A "Friendly Links" section of five bullet links to a forum and sister projects.
- A hand-made downloads chart (`assets/downloads.svg`, from `assets/downloads.csv`) drawn in star-history's xkcd style with an embedded xkcd font, set beside the real star-history chart.
- A commented choice inside one code block (`# Choose A or B. A is enabled below.`), with option B left commented out.
- News items that end in a set phrase, "Welcome to have a try.", and a "👉 [Click me]" link.

## Components

**Banner plate.** `<p align="center">`, `<picture>`, a `<source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">`, an `<img alt="NAME, a ..." src="assets/banner.svg" width="100%">`, then `</picture></p>`. It renders 856×201, a pixel icon at the left and the wordmark, a #f83800 version chip and three monospace lines at the right, all on a #dcdcdc dot grid over #fefefe.

**Language line.** One centred `<p>` of seven names joined by ` · `, the current one in `<b>` and the others as `<a href="assets/README_xx.md">`.

**Square badge rows.** Two consecutive `<p align="center">` blocks of five shields.io static badges each, written `<a href="..."><img alt="Short name" src="...?style=flat-square&logo=NAME&logoColor=white"></a>` on their own lines. Messages take brand colors (#ffd21e, #624aff, #f83800, #181717, #0a84ff in the first row, #ff9d00, #d22128, #00a890, #ee4c2c, #ffd21e in the second) on the #555555 label. Alt texts are one or two words ("Hugging Face", "Demo").

**Intro paragraph.** Two plain left-aligned sentences and a fragment, with one link, directly under the badges and before the first heading.

**Dated news.** `- **2026-10-17** We released OneJev 1.6 on [Hugging Face](...) and [ModelScope](...). Welcome to have a try.`, the date bold in ISO form and followed by a plain space. The newest item starts `- 🔥 **2026-11-26**`. Five items, rendered 24px each, the first wrapping to 48px.

**Chart plate.** `<p align="center">`, `<picture>`, a `<source>` for `assets/NAME-dark.svg`, `<img alt="Full description with every number" src="assets/NAME.svg" width="100%">`. Each renders 856px wide at 0.70 of its 1229px SVG width, with about 16px between two plates. Titles inside the plate start with a `>` prompt ("> Decision Index 0.3, public part", "> one H200, one 1280x720 screenshot"). Only Other benchmarks follows its plate with a caption, a plain paragraph `Accuracy (%). The OneJev test set is our own held-out set; the others are public.`

**Block bars.** In every chart a bar is a stack of short segments, red #f83800 for OneJev 1.6 and grey #c4c4c4 with #6b6b6b outlines for comparisons, with the value printed at the end in monospace and the gain over 1.5 printed above in larger red type ("+7.1").

**Leaderboard tables.** Four top-ten tables in a 2×2 grid inside one plate, each with a `>` title ("> 3B to 6B parameters"), a model count at the right, a #1e1e1e header bar with white column names (#, model, params, score) and the OneJev row filled #f83800 with white text.

**Option headings.** `### Option A: Flide`, one or two sentences saying what the option is for ("For NVIDIA GPUs. Supports text, images and video."), then a `bash` block. Options B and C follow the same pattern, and a fourth h3, "Send a request", holds the shared request.

**Code blocks.** Seven `bash` blocks and one `bibtex` block on #f6f8fa at 13.6px monospace. Long commands break with `\` (the `docker run` block), and the request uses a heredoc (`-d @- <<EOF`) holding a JSON body with three typed questions (`noul`, `choice`, `score`). Comments inside blocks are full sentences (`# B. Full dataset: 94,707 examples (17.7 GB). Uncomment these two lines instead of A.`).

**Config link line.** `Configs: [0.8B](train/configs/onejev_08b_full.yaml) · [4B](...) · [9B](...) · [27B](...).`, one link per model size joined by ` · `, inside a paragraph.

**Friendly links.** A plain bullet list of five `[Name](url)` links under their own h2.

**License line.** `## License` over a single `[Apache 2.0](LICENSE)` link.

**Growth pair.** A plain `<p>` with two `<a><img ... width="49%"></a>` lines, star history from `api.star-history.com/svg?repos=OmniJev/OneJev&type=Date` and downloads from `assets/downloads.svg`, rendered 419×280 each at x≈56 and x≈480.

**Citation block.** A `bibtex` block with no lead sentence, `@misc{onejev2026,` with `title`, `author = {{OmniJev Team}}`, `year` and `howpublished = {\url{https://github.com/OmniJev/OneJev}}`, every `=` aligned in one column. It is the last thing on the page.

## Imagery

| Image | Type | Source size | Markdown | Rendered at 920px | Placement |
|---|---|---|---|---|---|
| banner.svg / banner-dark.svg | pixel monitor icon with a red eye, pixel wordmark "OneJev" with a shadow, red "1.6" chip, three monospace lines, dot grid | 921.6×216pt (1229×288px) Matplotlib SVG, 485 KB each | `<picture>` pair, `width="100%"` | 856×201 | header (y≈94–295) |
| progress.svg / progress-dark.svg | block column chart, OneJev 1.6 against 1.5 for four sizes, red gains above the columns | 1229×586px, 974 KB each | `<picture>` pair, `width="100%"` | 856×408 | Decision Index (y≈805–1213) |
| leaderboard.svg / leaderboard-dark.svg | four top-ten tables by size class, OneJev row in red | 1229×1033px, 1.73 MB each | `<picture>` pair, `width="100%"` | 856×720 | Decision Index (y≈1235–1955) |
| results.svg / results-dark.svg | four block bar panels (OneJev test set, DecisionBench hard, TypeSafe, MMStar), four OneJev sizes in red and three comparisons in grey | 1229×730px, 1.26 MB each | `<picture>` pair, `width="100%"`, then a plain caption paragraph | 856×508 | Other benchmarks (y≈2039–2547) |
| speed.svg / speed-dark.svg | latency bars for one and ten questions per size, per-question time in large red pixel type at the right | 1229×432px, 714 KB each | `<picture>` pair, `width="100%"` | 856×301 | Speed (y≈2671–2972) |
| star-history chart | xkcd-style line chart of GitHub stars, served live by api.star-history.com | 800×533 SVG | `<img ... width="49%">`, no dark source | 419×280 | Stars and downloads (y≈5515–5795) |
| downloads.svg | xkcd-style line chart of Hugging Face downloads in #f83800, made to match the star chart | 800×533 SVG with an embedded xkcd font, 63 KB | `<img ... width="49%">`, no dark source | 419×280 | Stars and downloads, right |

The five chart pairs are the README's look. They share one pixel-and-monospace type (drawn as paths, so the font cannot be named from the files), one dot grid and the three-tone black, grey and red palette listed in Badges, and each has a dark twin with its own swapped colors. The light set alone weighs about 5.2 MB, because every grid dot and glyph is a separate path (2,650 dot fills in the banner, 9,434 in the leaderboard). The two growth charts are the only light-only images and show as white plates in GitHub's dark theme.

## Adapting to Other Content

- **A library or tool.** Keep the banner pair, the language line and the two badge rows, swap the Hugging Face and ModelScope badges for PyPI version and downloads badges in `flat-square`, and put Quick start straight after News, dropping the score sections to one speed or comparison plate.
- **A dataset.** Make the banner's third line the counts (items, sources, size), replace the leaderboards with one composition chart in the same block style, and keep the Data badge first in row one.
- **A benchmark.** Keep the four-table leaderboard plate as the first section and add the same scores as a Markdown table under a `<details>`, so they can be searched as text as well as read in the alt.
- **No banner art.** Write `# NAME` as a centred h1 with the subtitle in bold under it. The language line and badges then start at about y≈170.
- **One language.** Drop the language line, and the badges move up to about y≈317.
- **Dark-only charts.** Keep the `<picture>` pairs, and give the growth charts dark sources too (star-history.com offers `&theme=dark`), so no white plate remains.

## Do's and Don'ts

| Do | Don't |
|---|---|
| Ship every chart as a light and dark SVG pair in `<picture>` | Leave two growth charts light-only at the bottom |
| Repeat every number from a chart in its alt text | Leave the numbers only in drawn paths |
| Keep one palette (#1e1e1e, #6b6b6b, #f83800) across banner and charts | Mix in a fourth accent |
| Put each translation's charts beside it in `assets/<lang>/` | Leave one translation (Thai) on English charts without saying so |
| Say which kind of example follows ("run the request below") | Promise a Python example and show a `bash` heredoc |
| Keep the intro's size list in step with News | Announce a 31B model in News while the intro lists only 0.8B to 27B |
| Use descriptive link text | Write "👉 Click me" |
| Draw dot grids with a pattern or one path | Export each dot as its own path, 1.7 MB for one plate |

## Agent Prompt Guide

1. "Open the README with no h1. Put a `<p align="center">` holding a `<picture>` with a `prefers-color-scheme: dark` source for `assets/banner-dark.svg` and `<img alt="NAME, a ..." src="assets/banner.svg" width="100%">`, a pixel wordmark with a #f83800 version chip and three monospace lines on a #dcdcdc dot grid over #fefefe, rendered 856×201. Under it write a centred language line of seven names joined by ` · `, the current one in `<b>` and the rest linked to `assets/README_xx.md`. Then two centred `<p>` rows of five shields.io `flat-square` badges each, every one with `logo=`, messages in brand colors (#ffd21e, #624aff, #f83800, #181717, #0a84ff, then #ff9d00, #d22128, #00a890, #ee4c2c, #ffd21e) on the #555555 label. End the header with a two-sentence plain intro paragraph."
2. "Use plain `##` sections in this order. 🔥 News with bold ISO dates (`**2026-10-17**`), newest first. Then three score sections, each one or two full-width `<picture>` chart plates with a dark source and an alt text that lists every number, and one plain caption paragraph where the metric needs saying. Quick start with h3 options (`### Option A: ...`), each a purpose sentence and a `bash` block, and a shared h3 request example. Training with a `bash` block and an h3 Fine-tune. Then Friendly Links, License as one `[Apache 2.0](LICENSE)` link, Stars and downloads as two `width="49%"` charts in a plain `<p>`, and Citation as a bare `bibtex` block."
3. "Draw every chart in one style, a #1e1e1e and #6b6b6b ink on a #dcdcdc dot grid over #fefefe, with bars built from short segments, the project's bars in #f83800 and comparisons in #c4c4c4, a `>` prompt before each title and values in monospace at the bar ends. For the dark twin use #1e1e1e ground, #fefefe ink, #3a3a3a dots, #abbab9 grey and #f87858 as the main red. Put leaderboards as tables with a #1e1e1e header bar and the project's row filled #f83800 with white text. End with `@misc{key2026name,` and aligned `=` signs, and no footer."

## Similar Pages

- readme-holdrain-so-arena is the README of a benchmark for System One models, the kind of model OneJev is. Both lean on full-width figure plates, but SO-Arena uses a text title, three 28px for-the-badge buttons in muted figure colors and light-only pastel plates, where OneJev has no h1, ten square brand badges and dark-switched pixel charts.
- readme-jiwoogit-varbooth also has no text title and opens on a wide drawn banner, and it switches its sample grid with `<picture>`, where OneJev switches the banner and every chart.
- readme-unikcc-retas sets two rows of `flat-square` badges in a centred header, split by purpose as OneJev's are, but under a two-line h1 and with an author block.
- readme-sophtang-awesome-continuous-language-models closes with a star-history chart in a `<picture>` with a dark source, where OneJev's star and download charts are light-only and paired at 49%.
- readme-eku127-satnav has a centred English and 简体中文 toggle in its header, where OneJev links seven languages, each with its own localized charts.
- omnijev-2026-onejev is the project page for the same model, recorded together with this README.

## Quick Start

````markdown
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img alt="NAME, a One-Line Description" src="assets/banner.svg" width="100%">
  </picture>
</p>

<p align="center"><b>English</b> · <a href="assets/README_zh.md">简体中文</a> · <a href="assets/README_ja.md">日本語</a></p>

<p align="center">
  <a href="https://huggingface.co/collections/ORG/NAME"><img alt="Hugging Face" src="https://img.shields.io/badge/Hugging_Face-NAME1.0-FFD21E?style=flat-square&logo=huggingface&logoColor=black"></a>
  <a href="https://huggingface.co/spaces/ORG/NAME"><img alt="Demo" src="https://img.shields.io/badge/Demo-Try_it-F83800?style=flat-square&logo=gradio&logoColor=white"></a>
  <a href="https://ORG.github.io/NAME/"><img alt="Website" src="https://img.shields.io/badge/Website-NAME-0A84FF?style=flat-square&logo=googlechrome&logoColor=white"></a>
</p>
<p align="center">
  <a href="https://huggingface.co/datasets/ORG/NAME-Data"><img alt="Data" src="https://img.shields.io/badge/Data-NAME--Data-FF9D00?style=flat-square&logo=huggingface&logoColor=white"></a>
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/badge/License-Apache_2.0-D22128?style=flat-square&logo=apache&logoColor=white"></a>
  <a href="https://pytorch.org"><img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-2.6%2B-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"></a>
</p>

NAME is a WHAT based on [BASE](https://huggingface.co/BASE). One sentence on what it returns. Available in SIZES.

## 🔥 News

- 🔥 **YYYY-MM-DD** We released [NAME 1.1](https://huggingface.co/collections/ORG/NAME11).
- **YYYY-MM-DD** We released [NAME](https://huggingface.co/collections/ORG/NAME) and the [NAME dataset](https://huggingface.co/datasets/ORG/NAME-Data).

## Main benchmark

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/progress-dark.svg">
    <img alt="Block column chart of SCORE by size: SIZE A 0.0 vs 0.0 (+0.0), SIZE B 0.0 vs 0.0 (+0.0)" src="assets/progress.svg" width="100%">
  </picture>
</p>

## Other benchmarks

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/results-dark.svg">
    <img alt="Block bar charts: the NAME sizes against BASELINES on BENCHMARKS" src="assets/results.svg" width="100%">
  </picture>
</p>

Accuracy (%). One sentence on which sets are held out.

## Quick start

Choose one backend, then send the request below.

### Option A: ENGINE

For HARDWARE. One sentence on what it supports.

```bash
pip install ENGINE
ENGINE serve --model ORG/NAME-SMALL --port 8000
```

### Option B: Docker

```bash
docker run --gpus all -p 8000:8000 \
  -v ~/.cache/huggingface:/data/hf \
  ORG/ENGINE serve --model ORG/NAME-SMALL
```

### Send a request

```bash
curl http://localhost:8000/v1/ENDPOINT -H "Content-Type: application/json" -d @request.json
```

## Training

```bash
git clone https://github.com/ORG/NAME.git
cd NAME
pip install -e ".[train]"
```

### Fine-tune

```bash
torchrun --nproc-per-node 4 -m train.sft --config train/configs/NAME_full.yaml
```

Configs: [SIZE A](train/configs/a.yaml) · [SIZE B](train/configs/b.yaml).

## License

[Apache 2.0](LICENSE)

## Stars and downloads

<p>
  <a href="https://star-history.com/#ORG/NAME&Date"><img src="https://api.star-history.com/svg?repos=ORG/NAME&type=Date" alt="NAME stars on GitHub" width="49%"></a>
  <a href="https://huggingface.co/ORG"><img src="assets/downloads.svg" alt="NAME downloads on Hugging Face" width="49%"></a>
</p>

## Citation

```bibtex
@misc{name2026,
  title        = {{NAME}: One-Line Description},
  author       = {{ORG Team}},
  year         = {2026},
  howpublished = {\url{https://github.com/ORG/NAME}}
}
```
````

## Provenance

- The repository is https://github.com/OmniJev/OneJev (`README.md`, branch `main`, last README commit e11f9ab on 2026-12-01, created 2026-09-27, 305 stars, 31 forks, Apache-2.0 license).
- It is a model release by the OmniJev organization, OneJev, a multimodal System One decision model fine-tuned from Qwen in 0.8B, 4B, 9B and 27B sizes, with a Gemma-based 1.7g-31B added on 2026-11-26. There is no paper and no venue, and the BibTeX cites the repository as a `@misc` by the "OmniJev Team". The project page is https://omnijev.github.io/OneJev/, recorded in this gallery as omnijev-2026-onejev, and the weights and data are on Hugging Face and ModelScope.
- It was added on the maintainer's suggestion on 2026-12-03 together with the project page, outside the design selection rounds and the pool rules (the README pool only took repositories linked from accepted-venue project pages). It is notable for a banner and five chart plates drawn in one pixel style and each switched to a dark twin with `<picture>`, two rows of square brand badges, a seven-language line with localized charts per translation and alt texts that carry every number.
- Evidence (2026-12-03) is the raw Markdown and the GitHub-rendered HTML, a 968×605 first-screen capture, a 968×1815 tall capture and a 968×6086 full-length capture at a 920px README column with element boxes measured in the same render, the shields.io SVGs for the ten badge URLs, the eleven SVGs fetched from `assets/` (five light and dark pairs and the downloads chart) for size and fill colors, the live star-history SVG, the repository's file listing for every relative link, the README's commit history, the Japanese, Chinese, Korean, Thai, Turkish and Traditional Chinese READMEs for their image paths, and HTTP checks of the 23 external links.
- Checked and correct. All fourteen relative link targets (`LICENSE`, six translations, three files in `examples/` and four configs) and the eleven image files exist, and 22 of 23 external links return 200 (linux.do returned 403 to the automated check, so it is unverified rather than broken). The chart numbers agree with the alt texts and with each other, the progress gains match the leaderboard scores (48.82, 62.01, 65.31 and 69.49), the 27B model shares second place at 69.49 as its alt says, and each per-question latency is the 10-question time divided by ten.
- Defects seen. Quick start says "run the Python example below", but the example under Send a request is a `bash` heredoc with `curl`, and the Python examples are only linked. The intro lists 0.8B to 27B and the banner chip says 1.6, while the top News item announces OneJev 1.7g-31B. The results chart labels "Qwen 27B thinking" where its alt and the translations say "Qwen3.8-27B thinking". The two growth charts have no dark source, unlike every other image. The Thai translation uses the English charts. The light chart SVGs weigh about 5.2 MB together because each grid dot and glyph is its own path, and the chart text cannot be selected or searched. The News demo link reads "👉 Click me".
- Written 2026-12-03.
