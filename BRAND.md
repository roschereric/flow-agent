# flow-agent brand guide

How the flow-agent mark, colours and type are built and used. The files are in [`assets/brand/`](assets/brand/)
and [`site/`](site/).

## 1. Concept

flow-agent does one thing: it turns a conversation on a server into **one record, always client → server**, and
hands it to a collector. The mark draws exactly that, in the language of a technical drawing:

- a **point**: the client, the origin;
- a **dimension line with a filled arrowhead**: the record, the only thing flow-agent produces, and the only
  element in the signal colour;
- an **extension line**: the server, the edge the record stops at, where the service port lives.

It reads as a running dimension on an engineering drawing (origin, line, arrowhead, extension line), as a
pointer to a boundary, and, next to the name, a little like a shell prompt. All three fit a tool that measures,
draws nothing it was not asked to, and is run from a terminal.

The rest of the identity follows the same source: the page of a component datasheet. Warm paper, black ink, one
signal colour, a visible grid, a grotesque for words and a monospace for values, numbered sections, figures with
captions, tables of characteristics with their conditions. The tone is that of a datasheet: plain statements,
units, and conditions next to every number.

## 2. The mark

### 2.1 Construction (master, 48-unit grid)

The master mark is drawn on a 48 × 48 grid. All coordinates are in grid units; the SVG source in
`assets/brand/mark.svg` is these numbers and nothing else.

![The master mark on its 48-unit grid, with running dimensions](assets/brand/construction.svg)

| Element | Geometry (grid units) | Colour |
|---|---|---|
| Client point | circle, centre (9, 24), radius 4.5 | ink |
| Dimension line | rectangle x 9–25, y 22.75–25.25 (thickness 2.5), starts under the point | signal |
| Arrowhead | triangle (25, 19.5) (39, 24) (25, 28.5): length 14, width 9, half-angle 17.8°, close to the 15° of drafting practice | signal |
| Extension line | rectangle x 39–42, y 4–44 (3 × 40) | ink |

Ratios worth keeping if the mark is ever redrawn: the point's diameter is 9 (3 × the bar's width); the arrowhead
is 14 long and 9 wide (about 3 : 2); the bar is 40 tall, extending 20 above and below the axis. The bar is thinner
than the stems of the wordmark on purpose, so that it reads as a line on a drawing and not as a letter.

### 2.2 Small cut (16-unit pixel grid)

Below 32 px the master's 2.5-unit line disappears. The small cut, used by `site/favicon.svg`, `favicon-16.png`,
`favicon-32.png` and `favicon.ico`, is redrawn on a 16 × 16 pixel grid with every straight edge on a whole pixel:

| Element | Geometry (pixels) |
|---|---|
| Client point | circle, centre (3, 8), radius 2 (x 1–5, y 6–10) |
| Dimension line | x 5–7, y 7–9 (2 px thick) |
| Arrowhead | (7, 5) (12, 8) (7, 11): length 5, width 6 |
| Extension line | x 12–14, y 1–15 (2 × 14) |

Use the small cut at 12–31 px and the master at 32 px and above. Do not scale the small cut up to make a large mark.

### 2.3 The wordmark

`assets/brand/wordmark.svg` sets the master mark next to the name. The name is **flow-agent**, always lower case,
always with the hyphen, set in Archivo Medium (weight 500, width 100) at 48 units, outlined so the file needs no
font. Layout on the 280 × 48 box:

- the mark occupies x 0–48 at its master size;
- the name starts at x 52, 10 units after the bar (just over one point diameter);
- the baseline is at y 36; the ascender of the `l` reaches y 1.3 and the descender of the `g` y 44.7, so the bar
  (y 4–44) spans the name from cap height to descender;
- the arrow's axis (y 24) sits at the middle of the x-height.

Do not retype the wordmark in a live font; use the SVG.

### 2.4 Clear space

Keep free space around the mark and the wordmark equal to the **client point's diameter** (9 grid units, that is
3/16 of the mark's height). Nothing — text, edges, other logos — enters it.

### 2.5 Minimum sizes

| Asset | Minimum on screen | Minimum in print |
|---|---|---|
| Master mark | 32 px | 10 mm |
| Small cut | 12 px | not for print |
| Wordmark | 20 px tall (117 px wide) | 6 mm tall |

## 3. Colour

One ink, one paper, one signal. The signal colour marks **the record** and little else: the arrow, the section
numbers, the focus ring, a single emphasised word in a headline. If two things on a page are signal-coloured,
one of them is probably wrong.

| Token | Light | Dark | Use |
|---|---|---|---|
| `paper` | `#F3F0E8` | `#121210` | background |
| `panel` | `#EAE6DC` | `#1C1B18` | code blocks, figure fills |
| `ink` | `#161513` | `#ECE8DF` | text, mark (point and bar), rules |
| `muted` | `#57534B` | `#A8A398` | secondary text, labels, captions |
| `signal` | `#C8390A` | `#FF6B35` | the arrow of the mark; sparse emphasis |
| `hair` | ink at 22 % | ink at 22 % | hairlines, table rules |
| `grid` | ink at 7 % / 13 % | ink at 5 % / 10 % | the 8 px / 40 px drawing grid |

### 3.1 Contrast (WCAG 2.x)

| Pair | Light | Dark | Passes |
|---|---|---|---|
| ink on paper | 16.0 : 1 | 15.3 : 1 | AAA |
| ink on panel | 14.6 : 1 | 14.1 : 1 | AAA |
| muted on paper | 6.7 : 1 | 7.5 : 1 | AA (AAA in dark) |
| muted on panel | 6.1 : 1 | 6.9 : 1 | AA |
| signal on paper | 4.56 : 1 | 6.6 : 1 | AA for text |
| signal on panel | 4.2 : 1 | 6.1 : 1 | light: graphics and large text only (≥ 3 : 1) |
| white on signal (light button hover) | 5.2 : 1 | — | AA |
| paper on signal (dark button hover) | — | 6.6 : 1 | AA |

Signal-coloured text goes on `paper` only. On `panel`, in light mode, use the signal colour for graphics only.

### 3.2 One-colour use

When only one colour is available (stamps, engraving, a monochrome terminal), draw the whole mark in ink, or the
whole mark in paper on a dark ground. Never make the point or the bar signal-coloured while leaving the arrow ink.

## 4. Typography

Both families are under the SIL Open Font License 1.1 and are shipped in `site/fonts/` with their licences. Nothing
is loaded from a font service.

| Role | Family | Settings |
|---|---|---|
| Headlines | **Archivo** | weight 600, width 75 % (condensed), tight leading (0.95–1.02), slight negative tracking |
| Text | **Archivo** | weight 400, width 100 %, 16–19 px, leading 1.55 |
| Wordmark | **Archivo** | weight 500, width 100 %, outlined |
| Values, labels, code, captions | **IBM Plex Mono** | 400 and 500; labels in upper case with +0.06–0.08 em tracking |

Why these: Archivo is a grotesque drawn from late-19th-century American grotesques and has a width axis, so one
family gives both the condensed headings of a datasheet and a comfortable text face. IBM Plex Mono has the plain,
engineered figures that tables of values need, clear `0`/`O` and `1`/`l`, and comes from an engineering
tradition rather than a fashion. Figures are lining and tabular everywhere (`font-variant-numeric: lining-nums
tabular-nums`), so columns of numbers line up.

The site uses a subset of Archivo (Latin, punctuation, arrows and a few mathematical signs; weights 400–700,
widths 75–100 %). IBM Plex Mono is shipped unmodified, only converted to WOFF2, because "Plex" is a Reserved Font
Name under its licence: subset or modify it and you must rename it.

## 5. Layout language

- **Grid.** 8 px minor, 40 px major, drawn on figure plates; a ruler with the same ticks on the left edge of the
  page on wide screens.
- **Rules.** 3 px ink under the header, 1.5 px ink on top of tables and lists, hairlines between rows.
- **Numbered sections** (`01`, `02` …) in the signal colour, in Plex Mono.
- **Figures** are drawings, not illustrations: lines, arrowheads, dimension lines, labels in Plex Mono, a caption
  `FIG. n` underneath. Use documentation addresses (192.0.2.0/24, 198.51.100.0/24, 203.0.113.0/24).
- **Tables of characteristics**: parameter, value, conditions. Every figure has its condition next to it.
- **Footer title block**, as on a drawing: title, revision, date, licence, source.

## 6. Correct and incorrect use

Do:

- use the SVG files as they are, on `paper`, white, or (with the `-on-dark` variants) on `#121210` or similar;
- keep the clear space and the minimum sizes;
- use the small cut for favicons and anything under 32 px;
- keep the arrow, and only the arrow, in the signal colour.

Do not:

- rotate or mirror the mark: the record always goes left to right, client to server;
- add a second arrowhead, or put the arrowhead at the client: the direction is the point;
- change the proportions, round the corners, add outlines, shadows, gradients, glows or 3-D effects;
- put the mark in a coloured circle or rounded square ("app icon" style), except where a platform imposes it;
- recolour the point or the bar with the signal colour, or the arrow with any colour other than signal or ink;
- set the name in capitals, in another typeface, or without the hyphen;
- place the mark on busy photographs or on mid-tone backgrounds where the ink or the signal drops below 3 : 1.

## 7. Files

| File | What |
|---|---|
| `assets/brand/mark.svg` | master mark, for light backgrounds |
| `assets/brand/construction.svg` | the master mark on its grid, with dimensions |
| `assets/brand/mark-on-dark.svg` | master mark, for dark backgrounds |
| `assets/brand/wordmark.svg` | mark and name, for light backgrounds |
| `assets/brand/wordmark-on-dark.svg` | mark and name, for dark backgrounds |
| `assets/brand/social-preview.png` | 1280 × 640 image for link previews (repository Settings → Social preview) |
| `assets/brand/social-preview.html` | its source; render at 1280 × 640 with a headless browser |
| `site/favicon.svg` | small cut, follows the browser's light or dark scheme |
| `site/favicon.ico`, `site/favicon-16.png`, `site/favicon-32.png` | small cut on paper, 16, 32 and 48 px |
| `site/apple-touch-icon.png` | master mark on paper, 180 × 180 |
| `site/fonts/` | Archivo (subset) and IBM Plex Mono, WOFF2, with their OFL licences |
