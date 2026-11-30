# flow-agent brand guide

How the flow-agent mark, colours and type are built and used. The files are in [`assets/brand/`](assets/brand/)
and [`site/`](site/).

## 1. Concept

flow-agent exists for the servers nobody can see: the network gear that exports flows sits somewhere else, and the
conventional agent cannot be installed. The mark is that situation drawn as simply as possible:

- a **square**: the host;
- a **missing sector** in one corner, a quarter circle centred on the corner: the part of the host that nobody
  sees;
- a **dot** in that sector: flow-agent, which puts a point exactly there. It is the only element in the signal
  colour.

In one line: **a square missing the sector nobody sees; flow-agent puts the dot there.** The corner is the bottom
right, where reading ends, so the dot sits next to the name in the wordmark.

The rest of the identity follows the page of a component datasheet. Warm paper, black ink, one signal colour, a
visible grid, a grotesque for words and a monospace for values, numbered sections, figures with captions, tables
of characteristics with their conditions. The tone is that of a datasheet: plain statements, units, and
conditions next to every number.

**The dimension `•→|` stays in the figures.** The first mark, a running dimension (client point, record arrow,
server extension line), is still the drawing language of the site's technical figures and of the social preview,
where it explains what one record is. It is a figure, not a logo: do not set it next to the name.

## 2. The mark

### 2.1 Construction (master, 48-unit grid)

The master mark is drawn on a 48 × 48 grid with a live area of 6–42 and a module of 3 units, so that at 16 px
one module is one pixel. All coordinates are in grid units; the SVG source in `assets/brand/mark.svg` is these
numbers and nothing else.

![The master mark on its 48-unit grid, with running dimensions](assets/brand/construction.svg)

| Element | Geometry (grid units) | Colour |
|---|---|---|
| Host | square x 6–42, y 6–42 (36 × 36, 12 modules) | ink |
| Blind sector | quarter circle cut from the square, centre (42, 42), radius 19.5: the square's edges run to (42, 22.5) and (22.5, 42) | ground (no ink) |
| Dot | circle, centre (36, 36), radius 6 | signal |

Ratios worth keeping if the mark is ever redrawn: the dot's diameter is one third of the square's side; the
sector's radius is a little over half the side (19.5 / 36); the dot keeps a gap of about 5 units to the arc and
6 to the square's outer edges, so it reads as inside the sector and not stuck to the host.

### 2.2 Small sizes and the plate

The master needs no separate small cut: on the 16 px grid the square is x 2–14, the dot is centred at (12, 12)
with radius 2, and every straight edge falls on a whole pixel. `site/favicon.svg`, `favicon-16.png`,
`favicon-32.png`, `favicon.ico` and `apple-touch-icon.png` use the **plate** version: the same drawing knocked out
of a full 48 × 48 ink tile (square in paper, dot in the bright signal `#FF6B35`), which holds its shape on any tab
colour and read better at 16 px in review. In a dark browser scheme `favicon.svg` inverts the plate (light tile,
dark square, signal `#C8390A`). Use the plate for favicons and app icons only; everywhere else use the open mark.

### 2.3 The wordmark

`assets/brand/wordmark.svg` sets the master mark next to the name. The name is **flow-agent**, always lower case,
always with the hyphen, set in Archivo Medium (weight 500, width 100) at 48 units, outlined so the file needs no
font. Layout on the 282 × 48 box:

- the mark occupies x 0–48 at its master size (square x 6–42);
- the name starts at x 54, 12 units after the square: one clear-space unit (the dot's diameter);
- the baseline is at y 36; the ascender of the `l` reaches y 1.3 and the descender of the `g` y 44.7, so the
  square (y 6–42) spans the name from just under the ascender to just above the descender;
- the square's centre (y 24) sits at the middle of the x-height.

Do not retype the wordmark in a live font; use the SVG.

### 2.4 Clear space

Keep free space around the mark and the wordmark equal to the **dot's diameter** (12 grid units, a third of the
square's side). Nothing — text, edges, other logos — enters it.

### 2.5 Minimum sizes

| Asset | Minimum on screen | Minimum in print |
|---|---|---|
| Mark (open) | 16 px | 6 mm (not yet tested in print) |
| Plate (favicons) | 16 px | not for print |
| Wordmark | 20 px tall (118 px wide) | 6 mm tall |

## 3. Colour

One ink, one paper, one signal. The signal colour marks **what flow-agent adds** and little else: the dot of the mark, the record in figures, the section
numbers, the focus ring, a single emphasised word in a headline. If two things on a page are signal-coloured,
one of them is probably wrong.

| Token | Light | Dark | Use |
|---|---|---|---|
| `paper` | `#F3F0E8` | `#121210` | background |
| `panel` | `#EAE6DC` | `#1C1B18` | code blocks, figure fills |
| `ink` | `#161513` | `#ECE8DF` | text, mark (the square), rules |
| `muted` | `#57534B` | `#A8A398` | secondary text, labels, captions |
| `signal` | `#C8390A` | `#FF6B35` | the dot of the mark; the record in figures; sparse emphasis |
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
whole mark in paper on a dark ground. Never make the square signal-coloured while leaving the dot ink.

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
- use the plate for favicons and app icons, the open mark everywhere else;
- keep the dot, and only the dot, in the signal colour.

Do not:

- rotate or mirror the mark: the blind corner is always the bottom right;
- move the dot out of the sector, fill the sector, or add a second dot;
- change the proportions, round the corners, add outlines, shadows, gradients, glows or 3-D effects;
- put the mark in a coloured circle or rounded square ("app icon" style); the square plate is the only tile, and only for favicons and app icons;
- recolour the square with the signal colour, or the dot with any colour other than signal or ink;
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
| `site/favicon.svg` | plate version, follows the browser's light or dark scheme |
| `site/favicon.ico`, `site/favicon-16.png`, `site/favicon-32.png` | plate version, 16, 32 and 48 px |
| `site/apple-touch-icon.png` | plate version, 180 × 180 |
| `site/fonts/` | Archivo (subset) and IBM Plex Mono, WOFF2, with their OFL licences |
