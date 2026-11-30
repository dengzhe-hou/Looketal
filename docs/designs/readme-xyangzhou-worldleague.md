# WorldLeague — README Reference

> A league's opening ceremony, with a gilded wordmark, a strip of five small pennants and a framed reel of robots at work, then an emoji-signposted programme of tables, numbered drills and four white plates between ruled lines.

**Theme:** light

Read from `README.md` on the default branch `main` of github.com/xyangzhou/WorldLeague (last commit touching the file 83dea45 "Update README & Project", 2026-11-29, read 2026-11-30). Evidence is the raw Markdown (296 lines, 15,269 bytes), the HTML that GitHub's API returns for it, a first-screen capture at a 968×605 window, a 968×1815 tall capture and a full-length 968px capture (the README column is 920px wide, 856px content width), element boxes measured in that render, the same boxes measured on the live github.com repository page, the five badge SVGs and the five image files fetched from `assets/`. y values below are in the 968px-wide frame at scale 1, where the README box starts at y≈24 with its "README.md" file bar. GitHub sets the type (its system stack, Segoe UI in the Windows captures), the 16px body size and the heading rules. The README adds a wordmark image, `<sub>`, `<em>` and one emoji in every h2.

The video player GitHub generates depends on Primer utility classes (`width-fit`, `d-block`). The first local render lacked them, so the video drew 1138×640 in a 1165px cell and overflowed the column. `tools/readme_render.py` now adds those classes, and the gallery's captures were retaken with them. On github.com the table measured 699px wide with a 669×377 video and no overflow, and the fixed render gave the same boxes. The sizes and y values below are the github.com ones.

## Overview

The page opens like a league's crest. Inside `<div align="center">` the h1 is a wordmark image, "World" in a black serif whose O is a three-arc ring labelled Shape, Seek and Shift in green, blue and red, and "League" with a gold L holding a small robot, with "Benchmarking Physical Agency" set under it as a `<sub>` inside the same h1, so GitHub's grey rule falls under the subtitle. A row of five 20px flat badges (License MIT, arXiv, WorldHarness, Leaderboard, HuggingFace) and a bold one-sentence tagline close the div. Below it a single-cell table holds GitHub's video player for a 2:10 demo reel, and a blockquote name card gives the paper title, three mailto-linked authors and the lab. From there the README is fifteen emoji h2 sections, each introduced by an explicit `<a id>` and closed by a `---` rule, so the body reads as a stack of ruled panels. Updates and Highlights come before the Table of Contents, then prose sections with three centred figures captioned in full-size italics, two Markdown tables, eight `bash` blocks and h3 numbered steps under Evaluation, ending in a `bibtex` block with no footer. The README is about 8,600px tall, and the video and five images fill about 2,350px of it (27%).

## Header Block

Everything down to the tagline is wrapped in `<div align="center">` with a blank line after the tag. The video table and the author card sit outside the div.

1. **Wordmark h1** (y≈118–246): `<h1 align="center">` holding `<img src="assets/worldleague-title.png" width="45%" alt="WorldLeague"><br>` and `<sub>Benchmarking Physical Agency</sub>`. The PNG is 1440×265 on white, so `width="45%"` renders it 385×71 (x≈291–676), and GitHub wraps it in a link to the file. The `<sub>` takes 75% of the h1's 32px, so the subtitle is 24px, weight 600, 337px wide at y≈209–241. GitHub's rule under the h1 sits at y≈246 across the full 856px. The heading's anchor comes from the subtitle text (`#----benchmarking-physical-agency`), since the image alt does not count.
2. **Badge row** (y≈262–282): a `<p>` with five `<a href="..."><img ...></a>` pairs, each on its own indented lines, which GitHub joins with single spaces (about 5px). Three are shields.io static URLs and two are SVG files committed to `assets/badges/` (commit a385c81 "Serve paper and leaderboard badges from the repository"). They render 82, 116, 152, 156 and 134px wide and 20px tall, so the row spans 658px (x≈155–813). Details in Badges.
3. **Tagline** (y≈304–328): `<p><strong>WorldLeague evaluates what an embodied agent can accomplish in 60 interactive household tasks.</strong></p>`, bold 16px (weight 600), one line 716px wide.
4. **Close**: `</div>`.
5. **Video table** (y≈344–777): `<table align="center"><tr><td width="698">` around a bare line `https://github.com/user-attachments/assets/e22fa981-...`, which GitHub turns into `<details open>` with a camera icon and the filename "worldleague-demo-readme.mp4" as its 40px summary bar, then `<video controls muted>` with `style="max-height:640px; min-height: 200px"`. The table is 699px wide and centred (x≈135–834) with GitHub's #d1d9e0 cell border, and the 1280×720 video renders 669×377 (y≈392–769). Its first frame is a four-column grid of robot clips with the ring-and-L emblem in the middle. The cell width is fixed by `width="698"`, so the same box appears at any column of 700px or more.
6. **Author card** (y≈794–866): a three-line blockquote held together by two trailing spaces per line, `> **WorldLeague: Benchmarking Physical Agency**`, `> [Xinyang Zhou](mailto:xinyangzhou@u.nus.edu), [Qi Li](mailto:liqi@u.nus.edu), [Xinchao Wang](mailto:xinchao@nus.edu.sg)` and `> [xML Lab](https://sites.google.com/view/xml-nus), National University of Singapore`, in GitHub's #59636e quote text beside a #d1d9e0 bar, left-aligned.
7. **Rule**: `---` at y≈890, then `<a id="updates"></a>` and `## ⭐ Updates` at y≈918.

The first screen (605px tall) ends about 213px into the video, so it shows the wordmark, the subtitle, the badges, the tagline, the summary bar and the upper half of the video's first frame with the top of the emblem. The author card and any section heading fall below it. There is no venue line. The paper is an arXiv preprint, named only by the arXiv badge, the "our paper" link in Citation and `archivePrefix = {arXiv}` in the BibTeX.

## Badges

All five badges are shields.io's default `flat` style (no `style=` parameter, and the two committed SVGs are shields output with the same gradient), 20px tall with 3px rounded corners and Verdana text. Labels sit on #555555 and the text is white (#ffffff), except the HuggingFace message, which shields.io sets in #333333 because #ffb000 is light. None has a logo. The message colors are hex values written in the URL path (`License-MIT-4E94CE`) or in the committed SVG (`fill="#b31b1b"`, `fill="#6f42c1"`).

| Label | Message | Color (hex) | Style | Links to |
|---|---|---|---|---|
| License | MIT | #4e94ce (label #555555) | flat, 82×20, shields.io URL | `LICENSE` in the repo |
| arXiv | 2611.30989 | #b31b1b (label #555555) | flat, 116×20, `assets/badges/arxiv.svg` | arxiv.org/abs/2611.30989 |
| WorldHarness | Interfaces | #28736d (label #555555) | flat, 152×20, shields.io URL | github.com/xyangzhou/WorldHarness |
| Leaderboard | View results | #6f42c1 (label #555555) | flat, 156×20, `assets/badges/leaderboard.svg` | xyangzhou.github.io/WorldLeague/#leaderboard |
| HuggingFace | Dataset | #ffb000, message text #333333 (label #555555) | flat, 134×20, shields.io URL | huggingface.co/datasets/xyangzhou/WorldLeague |

The row mixes a status badge (License) with paper, code, results and data links, and its colors come from brands and conventions rather than from the wordmark. arXiv red #b31b1b is the usual one, #6f42c1 is GitHub's purple (the leaderboard badge was switched to it in commit 383a266 "Use purple for the leaderboard badge") and #ffb000 is an amber close to Hugging Face yellow. Only the WorldHarness teal #28736d sits near a wordmark color, the ring's Shape green. SO-Arena, from the same group, does the opposite, with three 28px for-the-badge buttons whose messages take muted colors from its figures.

Other colors on the page are GitHub's own, not chosen by the author. Body text is #1f2328, links are #0969da, the `---` rules (4px) and the quote bar are #d1d9e0, quote text is #59636e and code blocks sit on #f6f8fa. The wordmark PNG, sampled, sets "World" and "eague" in ink #0f1216, the L in gold #cda027 and the ring arcs in Shape green #008570, Seek blue #0057a6 and Shift red #c20027. The tasks and trajectory figures use the same three hues for the three tracks, as the tasks caption says ("WorldSeek (blue), WorldShape (green) and WorldShift (red)"), with pale tints of them behind the task panels.

## Section Outline

| Level | Text | What it holds |
|---|---|---|
| h1 (centred, ruled, wordmark image) | WorldLeague image over `<sub>`Benchmarking Physical Agency | the name and subtitle, then the badges and tagline inside the div, the video table and the author card |
| h2 | ⭐ Updates | one dated bullet, `**Nov 24, 2026** · ...` |
| h2 | 💪 Highlights | four bullets that each open with a bold phrase ending in a period, the 93% tasks figure with an `<em>` caption |
| h2 | 📚 Table of Contents | twelve emoji-led anchor links in a bullet list |
| h2 | 💡 Introduction | three paragraphs with bold track names and headline numbers, the 94% task-construction figure with a two-sentence caption |
| h2 | 💻 Benchmark | a three-row track table with a right-aligned Tasks column, one paragraph ending in a `🤗 Our Benchmark` link |
| h2 | 🤖 WorldHarness | one paragraph, the 50% loop diagram with a caption |
| h2 | 🚀 Quick Start | a three-line `bash` block and a paragraph on `WORLDLEAGUE_BENCHMARK` |
| h2 | 🔧 Installation | an ordered list of four steps, three with indented `bash` blocks |
| h2 | 🔥 Policy Integration | a two-column table, Interface and How to use it, five rows, then a paragraph ending in a docs link |
| h2 | ⚡ Evaluation | h3 "1. Open a scene", h3 "2. Run a policy" (bold-led **VLM.** and **VLA or WAM.** paragraphs, two `bash` blocks), h3 "3. Read the Physical Agency Profile" (three ✅ bullets, a paragraph, a `bash` block) |
| h2 | 🔍 Trajectory Visualization | the 95% trajectories figure with a caption, one paragraph |
| h2 | 🤝 Contributing | two paragraphs |
| h2 | 📝 TODO | one unchecked task-list item |
| h2 | ☀️ Acknowledgement | three paragraphs, thanks, the demo music credit and the licences |
| h2 | 📚 Citation | one lead sentence linking the paper, a `bibtex` block (`@misc{zhou2026worldleague`) |

Absent from the source are a text title (the name exists only as the wordmark image and the image alt), authors in the centred header, a venue line, a results table or leaderboard numbers (the 13 evaluated systems are summed up in two Introduction sentences, and the leaderboard is a badge to the project page), a model zoo, `<details>` drawers apart from GitHub's own video wrapper, GitHub alerts, a star-history chart, a contact section apart from the mailto links, and a closing footer.

Present but unusual are the following.

- The subtitle as `<sub>` inside the h1, so the heading has one rule and takes its anchor from the subtitle.
- The video in a one-cell table with `<td width="698">`, which frames it and keeps it narrower than the column.
- A blockquote name card placed after the video rather than in the header.
- An explicit `<a id="..."></a>` before every section after the card (fifteen of them), so the Table of Contents links to clean ids instead of GitHub's emoji-prefixed ones. One of them, `models-and-dataset`, is left over and nothing links to it.
- A `---` rule between every pair of sections (fifteen in all).
- The Table of Contents placed after Updates and Highlights and listing neither.
- The same 📊 emoji at the start of every Track cell in the Benchmark table.
- ✅ checkmarks as bullet heads for the three profile metrics.
- The tasks figure naming the six dimensions in long form (Physical Reasoning & Planning, Goal Grounding & Perception, Geometric Reconfiguration, Navigation & Topology, Temporal Memory, Constraints & Recovery) where the Benchmark table uses one word each (Navigation, Grounding, Geometry, Physics, Memory, Control).
- A music credit for the demo video in Acknowledgement.

## Components

**Wordmark heading**: `<h1 align="center">`, `<img src="assets/worldleague-title.png" width="45%" alt="NAME"><br>`, `<sub>Subtitle</sub>`, `</h1>`, inside the centred div. The wordmark renders 385×71 and the subtitle 24px semibold.

**Flat badge row**: five `<a href="..."><img src="..." alt="..."></a>` pairs in one `<p>`, each with descriptive alt text ("WorldLeague paper on arXiv", "View the WorldLeague leaderboard"). Messages in #4e94ce, #b31b1b, #28736d, #6f42c1 and #ffb000 on the #555555 label, 20px tall, 658px in all.

**Tagline**: one bold sentence in `<p><strong>...</strong></p>` that states the task count, centred under the badges.

**Framed video**: `<table align="center">`, `<tr><td width="698">`, a blank line, the bare `https://github.com/user-attachments/assets/...` URL, a blank line, `</td></tr>`, `</table>`. GitHub draws a 40px summary bar with the filename and a muted, controls-on player at 669×377 inside a 699px bordered cell.

**Name card**: a three-line `>` blockquote with two trailing spaces on the first two lines, bold title, comma-joined mailto author links, linked lab and university. Quote text #59636e, bar #d1d9e0.

**Ruled section**: `---`, a blank line, `<a id="slug"></a>`, a blank line, `## EMOJI Title`. GitHub draws each rule as a 4px #d1d9e0 bar with 24px above and below, and the empty anchor paragraph takes no height.

**Dated update**: `- **Nov 24, 2026** · Sentence with [a link](...)`, the date written as a bold abbreviated month, day and year, joined to the text by a middle dot.

**Bold-led bullets**: `- **60 household tasks across six dimensions.** Find a target, ...` in Highlights, and `- ✅ **Interactive Score (0–100).** Multiply ...` in Evaluation, with the range in parentheses inside the bold.

**Emoji table of contents**: `- [💡 Introduction](#introduction)`, twelve lines, one per section from Introduction to Citation.

**Captioned figure**: `<div align="center">`, `<img src="assets/NAME.png" width="93%" alt="...">`, `<br>`, `<em>Caption sentence.</em>`, `</div>`. Widths run 93%, 94%, 50% and 95%, and captions are centred 16px italics in body color, one to three sentences, with no bold lead. Alt texts are full phrases ("Three panels showing the task instruction, initial scene and physical checks for an ordered pickup task").

**Track table**: `| Track | Primary dimensions | Tasks |` with `| --- | --- | ---: |`, three rows such as `| 📊 WorldSeek | D1 Navigation (5), D2 Grounding (17) | 22 |`. GitHub sizes it to its content, 495px wide, header cells bold and centred, counts right-aligned.

**Interface table**: `| Interface | How to use it |`, five rows whose second cell is a sentence or two with flags and function signatures in inline code (`--config sol-medium`, `act(observation, actions, notes)`). It fills the 856px column with a 204px first column.

**Numbered h3 steps**: `### 1. Open a scene`, `### 2. Run a policy`, `### 3. Read the Physical Agency Profile` at 20px semibold, each followed by a `bash` block or bold-led paragraphs.

**Code blocks**: eight `bash` blocks on #f6f8fa at 13.6px monospace. The three under Installation are indented three spaces inside the ordered list, so they render 824px wide at x≈88, and the long `prepare_robot` command breaks with `\`. One Evaluation line (`worldleague continuous OpenWAM-Alpha-RoboCasa365 ...`) is wider than the block and scrolls sideways.

**Doc links**: links to `docs/*.md` at the end of a paragraph, either alone (`[Plugin specification and runnable examples](docs/plugins.md)`) or two joined by ` · `.

**Task list**: `- [ ] Add a public scene-generator entry point ...`, which GitHub draws with a disabled checkbox.

**Citation block**: one lead sentence ending in `[our paper](https://arxiv.org/abs/2611.30989)`, then a `bibtex` block, `@misc{zhou2026worldleague,` with `title`, `author`, `year`, `eprint`, `archivePrefix`, `primaryClass` and `url`, every `=` aligned in one column and the name braced as `{{WorldLeague}: ...}`. It is the last thing on the page.

## Imagery

| Image | Type | Source size | Markdown | Rendered at 920px | Placement |
|---|---|---|---|---|---|
| worldleague-title.png | serif wordmark, the O a three-arc Shape/Seek/Shift ring and the L gold with a robot figure | 1440×265 PNG on white, 72 KB | `<img ... width="45%">` inside the h1 | 385×71 | header (y≈118–189) |
| demo video (worldleague-demo-readme.mp4) | edited reel of robot episodes, opening on a four-column grid of clips around the emblem, with music | 1280×720 MP4, 2:10 (the repo copy in `assets/media/` is 9.7 MB) | bare `user-attachments` URL in `<td width="698">` | 669×377 in a 699px table | after the header div (y≈392–769) |
| tasks.png | six task panels, two per track, around the ring-and-L emblem, each with two or three numbered frames on a pale track tint | 1801×1021 PNG, opaque, 1.26 MB | the captioned-figure recipe at 93% | 796×451 | end of Highlights (y≈1418–1869) |
| task-construction.png | a column of BEHAVIOR-1K scenes and a three-stage Task Construction panel (A Public Task, B Scene Initialization, C Physical Goal Checks) with code snippets in peach, blue-grey and green boxes | 3900×1500 PNG, opaque, 4.45 MB | the captioned-figure recipe at 94% | 805×309 | end of Introduction (y≈2756–3065) |
| worldharness.png | portrait loop diagram, Perception and VLM/VLA/WAM boxes over the WorldHarness command loop over two scoring panels with formulas | 1334×1800 PNG, opaque, 310 KB | the captioned-figure recipe at 50% | 428×578 | WorldHarness (y≈3657–4235) |
| trajectories.png | three filmstrips of four frames, titled in track colors ("WorldSeek · Fable · Reflection-guided reconfiguration" and so on), with the command and its status under each frame and a tinted "Final goals" line per row | 1800×1125 PNG, opaque, 942 KB | the captioned-figure recipe at 95% | 813×508 | Trajectory Visualization (y≈6928–7436) |

All images are opaque white with no `<picture>` alternative, so they show as white plates in GitHub's dark theme, and the wordmark's black letters depend on that white. No figure fills the column, so the three wide ones sit with about 20–30px of white on each side, and the portrait WorldHarness diagram stands alone at half width. The five image files weigh about 7.0 MB, 4.45 MB of it in task-construction.png at 4.8 times its rendered width. The figures share the wordmark's track colors, and the paper figures use a serif for panel titles, so the README's look comes from the crest and the three track colors more than from any Markdown.

## Adapting to Other Content

- **A benchmark with a leaderboard.** Keep the wordmark h1, the badge row and the framed video, and add a Results section after Benchmark with a Markdown table of the top systems, scores right-aligned (`| ---: |`), so the numbers are on the page rather than behind the Leaderboard badge.
- **A dataset.** Keep the track table as the composition table, put the item count in the tagline, and replace the WorldHarness badge with a licence or datasheet badge in the same flat style and #28736d.
- **A library or tool.** Move Quick Start directly after Highlights, keep Installation as the ordered list with indented `bash` blocks, and swap the arXiv badge for a PyPI version badge in flat style.
- **No wordmark image.** Write the name as a plain `# NAME` with the subtitle still in `<sub>` inside it, so the heading keeps its single rule under the subtitle.
- **No video.** Drop the one-cell table and put the tasks figure at 93% directly under the div, so the first screen ends in a figure rather than a player. The name card then follows at about y≈800.
- **Dark theme.** Export the wordmark and figures twice and switch them with `<picture>` and `prefers-color-scheme`, since the black serif wordmark disappears on a dark background.

## Do's and Don'ts

| Do | Don't |
|---|---|
| Put the subtitle in `<sub>` inside the h1 when the name is an image | Leave the heading's only text in an image alt |
| Frame a `user-attachments` video in a fixed-width cell (`width="698"`) | Expect GitHub's player to stay inside the column without the cell |
| Give every section an explicit `<a id>` that the contents list uses | Leave stale ids such as `models-and-dataset` behind |
| Use the same emoji in the contents list and the heading | Write "📖 Citation" in the list and "📚 Citation" in the heading, after using 📚 for the contents |
| Point the WorldHarness badge and text links at the same live address | Link text to xyangzhou.github.io/WorldHarness, which returns 404, while the badge goes to the repository |
| Caption every figure in centred `<em>` and follow it with a rule or a blank paragraph | Run the trajectory caption straight into the next paragraph with no gap |
| Export figures near twice the rendered width (about 1,700px) | Serve a 3900px, 4.45 MB PNG into an 805px slot |
| Break long commands with `\` as Installation does | Leave a command wider than the code block, as the OpenWAM line is |
| Keep one name per dimension across the figure and the table | Call the same dimension "Physics" in the table and "Physical Reasoning & Planning" in the figure without saying so |

## Agent Prompt Guide

1. "Open the README with `<div align="center">` and a blank line. Inside it write `<h1 align="center">` holding a wordmark image at `width="45%"` (renders 385×71), `<br>` and `<sub>Subtitle</sub>`, then a `<p>` of five shields.io flat badges, each `<a><img alt="..."></a>` on its own lines, License MIT in #4e94ce, arXiv with the ID in #b31b1b, a companion-code badge in #28736d, Leaderboard View results in #6f42c1 and HuggingFace Dataset in #ffb000, all on the #555555 label. Add one bold tagline sentence in `<p><strong>` and close the div. Follow it with `<table align="center"><tr><td width="698">` around a bare `github.com/user-attachments` video URL, then a three-line blockquote name card with a bold title, comma-joined mailto author links and the linked lab, and a `---` rule."
2. "Write every section as `<a id="slug"></a>` and `## EMOJI Title`, with a `---` rule between sections. Order them Updates (bold dated bullets joined by ` · `), Highlights (four bold-led bullets and a captioned figure), Table of Contents (emoji anchor links), Introduction, Benchmark (a track table with `---:` counts), the interface section, Quick Start, Installation (an ordered list with indented `bash` blocks), Policy Integration (a two-column table), Evaluation (h3 steps `### 1. ...`), Trajectory Visualization, Contributing, TODO, Acknowledgement and Citation."
3. "Write each figure as `<div align="center"><img src="assets/NAME.png" width="93%" alt="Full description"><br><em>One or two caption sentences.</em></div>`, opaque white, in the wordmark's track colors #008570, #0057a6 and #c20027, near 1,700px wide, and use 50% for a portrait diagram. Put commands in `bash` blocks on #f6f8fa, breaking long ones with `\`. End with a lead sentence linking the paper and a `bibtex` `@misc` block with `primaryClass` and aligned `=` signs, and no footer."

## Similar Pages

- readme-holdrain-so-arena is the README of SO-Arena, from the same group (Qi Li and Xinchao Wang), whose project page the WorldLeague project page credits as its model. The READMEs share a centred header div, an arXiv badge in #b31b1b, a Hugging Face dataset badge and the `@misc` BibTeX with aligned `=` signs, but SO-Arena uses a text h1 with an h3 subtitle, bold authors in the header, three 28px for-the-badge buttons in muted figure colors, a bold stat line, a full-width infographic, plain h2s with no emoji or rules, `<details>` drawers and a centred footer, where WorldLeague uses a wordmark, five flat badges, a video, a name card below it, emoji h2s between rules and two Markdown tables.
- readme-liqiiiii-dllm-survey shares Qi Li and Xinchao Wang and also introduces the paper with a blockquote citation card, but its card sits above full-width figures in a survey list, where WorldLeague's follows a framed video.
- readme-drexubery-viewcrafter also puts a logo wordmark image in a centred header above flat badges, at a fixed 100px height, where WorldLeague's wordmark is the h1 itself at 45%.
- readme-vveicao-freeorbit4d frames its teaser media in a bordered table too, three GIF columns wide, where WorldLeague's table has one cell for a video.
- arxiv-2026-worldleague is the project page for the same paper, recorded together with this README.

## Quick Start

````markdown
<div align="center">

<h1 align="center">
  <img src="assets/NAME-title.png" width="45%" alt="NAME"><br>
  <sub>Full Paper Subtitle</sub>
</h1>

<p>
  <a href="LICENSE">
    <img alt="MIT License" src="https://img.shields.io/badge/License-MIT-4E94CE.svg">
  </a>
  <a href="https://arxiv.org/abs/XXXX.XXXXX">
    <img src="https://img.shields.io/badge/arXiv-XXXX.XXXXX-b31b1b.svg" alt="NAME paper on arXiv">
  </a>
  <a href="https://github.com/OWNER/COMPANION">
    <img src="https://img.shields.io/badge/COMPANION-Interfaces-28736D.svg" alt="COMPANION interfaces">
  </a>
  <a href="https://OWNER.github.io/NAME/#leaderboard">
    <img src="https://img.shields.io/badge/Leaderboard-View_results-6f42c1.svg" alt="View the NAME leaderboard">
  </a>
  <a href="https://huggingface.co/datasets/OWNER/NAME">
    <img src="https://img.shields.io/badge/HuggingFace-Dataset-FFB000.svg" alt="Hugging Face dataset">
  </a>
</p>

<p><strong>NAME evaluates what X can accomplish in N tasks.</strong></p>

</div>

<table align="center">
<tr><td width="698">

https://github.com/user-attachments/assets/VIDEO-ID

</td></tr>
</table>

> **NAME: Full Paper Subtitle**  
> [Author One](mailto:one@example.edu), [Author Two](mailto:two@example.edu), [Author Three](mailto:three@example.edu)  
> [Lab](https://example.edu/lab), University

---

<a id="updates"></a>

## ⭐ Updates

- **Mon DD, YYYY** · The benchmark dataset is available on [Hugging Face](https://huggingface.co/datasets/OWNER/NAME).

---

<a id="highlights"></a>

## 💪 Highlights

- **N tasks across N dimensions.** One or two sentences.
- **Second property.** One or two sentences.
- **Third property.** One or two sentences.
- **Fourth property.** One or two sentences.

<div align="center">
  <img src="assets/tasks.png" width="93%" alt="Example tasks arranged by track and capability">
  <br>
  <em>Examples from Track A (blue), Track B (green) and Track C (red).</em>
</div>

---

## 📚 Table of Contents

- [💡 Introduction](#introduction)
- [💻 Benchmark](#benchmark)
- [🚀 Quick Start](#quick-start)
- [🔧 Installation](#installation)
- [⚡ Evaluation](#evaluation)
- [📚 Citation](#citation)

---

<a id="introduction"></a>

## 💡 Introduction

The question the benchmark answers, the tracks in **bold**, and how runs are scored.

The headline result in one or two sentences with its numbers.

---

<a id="benchmark"></a>

## 💻 Benchmark

| Track | Primary dimensions | Tasks |
| --- | --- | ---: |
| 📊 Track A | D1 Name (n), D2 Name (n) | N |
| 📊 Track B | D3 Name (n), D4 Name (n) | N |

One paragraph on what the dataset contains. [🤗 Our Benchmark](https://huggingface.co/datasets/OWNER/NAME)

---

<a id="quick-start"></a>

## 🚀 Quick Start

```bash
python -m pip install -e .
git clone https://huggingface.co/datasets/OWNER/NAME benchmark
name tasks
```

---

<a id="installation"></a>

## 🔧 Installation

1. Set up the simulator and its assets.
2. Install the package.

   ```bash
   python -m pip install -e '.[simulation]'
   ```

---

<a id="evaluation"></a>

## ⚡ Evaluation

### 1. Open a scene

```bash
name scene T01 --seed 0 --gpu 0 --output outputs/scene-T01
```

### 2. Run a policy

**Model type.** How to run one episode.

```bash
name eval T01 --config preset --gpu 0 --seed 0 --output outputs/run/T01
```

---

<a id="citation"></a>

## 📚 Citation

If you use NAME, please cite [our paper](https://arxiv.org/abs/XXXX.XXXXX).

```bibtex
@misc{key2026name,
  title         = {{NAME}: Full Paper Subtitle},
  author        = {One, Author and Two, Author and Three, Author},
  year          = {2026},
  eprint        = {XXXX.XXXXX},
  archivePrefix = {arXiv},
  primaryClass  = {cs.RO},
  url           = {https://arxiv.org/abs/XXXX.XXXXX}
}
```
````

## Provenance

- Repo: https://github.com/xyangzhou/WorldLeague (`README.md`, branch `main`, last README commit 83dea45 on 2026-11-29, created 2026-11-23, 23 stars, 0 forks, MIT license).
- Paper: "WorldLeague: Benchmarking Physical Agency" by Xinyang Zhou, Qi Li and Xinchao Wang (xML Lab, National University of Singapore), arXiv 2611.30989, posted 2026-11-23. It is a preprint and has not yet been accepted at a venue. The project page is https://xyangzhou.github.io/WorldLeague/, recorded in this gallery as arxiv-2026-worldleague, whose footer says it was adapted from SO-Arena's page. The data is at huggingface.co/datasets/xyangzhou/WorldLeague.
- Selection: added on the maintainer's suggestion on 2026-11-30 together with the project page, outside the design selection rounds and the pool rules (the README pool only took repositories linked from accepted-venue project pages). It is notable for a wordmark h1 with its subtitle in `<sub>`, a demo video framed in a one-cell table, a name card below the video and fifteen emoji sections between rules.
- Evidence (2026-11-30): the raw Markdown and the GitHub-rendered HTML, a 968×605 first-screen capture, a 968×1815 tall capture and a full-length 968px capture at a 920px README column, element boxes measured in that render with and without Primer's utility classes, the video and header boxes measured on the live github.com page, the shields.io SVGs and the two committed badge SVGs, the five images fetched from `assets/` for size, opacity and sampled colors, the repository's file listing for every relative link, the README's commit history, and HTTP checks of the thirteen external links.
- Checked and correct: all six relative links (`LICENSE`, `configs/chat.example.yaml` and four files in `docs/`) exist, the track counts add up (5 + 17 = 22, 17 + 7 = 24, 8 + 6 = 14, 60 in all), 249 of 347 is 71.8%, and the video runs 2:10 as its player shows. The track colors in the wordmark, the tasks figure, the trajectories figure and the tasks caption agree.
- Defects seen: the two text links to https://xyangzhou.github.io/WorldHarness (Updates and Highlights) return 404, while the WorldHarness badge points to the live repository, and the Show-Harness-Explore link in Acknowledgement (github.com/XuanCheg/Show-Harness-Explore) also returns 404. The Updates sentence reads "Our Code and WorldHarness is available on WorldLeague and is available on WorldHarness" and links project pages rather than code. The second Highlights bullet says WorldHarness lets VLMs "act through our WorldHarness". The contents list writes "📖 Citation" where the heading is "📚 Citation", 📚 also heads the contents, and the list leaves out Updates and Highlights. The anchor `models-and-dataset` is unused. task-construction.png is 3900px wide and 4.45 MB for an 805px slot. The OpenWAM command in Evaluation is wider than its code block. The trajectory caption runs into the following paragraph with about 2px between them.
- Written 2026-11-30.
