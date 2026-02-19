# CLAUDE.md — google-ads-report

This file documents the codebase structure, conventions, and workflows for AI assistants working in this repository.

---

## Project Overview

A self-contained, single-file Google Ads performance dashboard that visualises year-over-year (YoY) advertising metrics for a Czech client. The report compares 2024 vs 2025 data with an interactive Chart.js line chart and static KPI tiles.

- **Language**: Czech (`lang="cs"`, all labels, commentary, and currency in Czech)
- **Currency / locale**: CZK, `cs-CZ`, timezone `Europe/Prague`
- **Reporting period**: Full calendar year (January–December), monthly granularity

---

## Repository Structure

```
google-ads-report/
├── index.html      # Entire application: HTML, CSS, and JavaScript in one file
└── README.md       # Minimal project heading (19 bytes)
```

There is no build system, no package manager, no back-end, and no test suite. The project is intentionally kept as a single deployable file.

---

## Technology Stack

| Concern      | Solution                                       |
|--------------|------------------------------------------------|
| Markup       | HTML5 (semantic elements)                      |
| Styling      | Inline CSS3 with CSS custom properties         |
| Charting     | Chart.js v4.4.1 via CDN (jsdelivr)             |
| Scripting    | Vanilla JavaScript (ES2020+, no bundler)       |
| Localisation | `Intl.NumberFormat` with `cs-CZ` / `CZK`      |
| Deployment   | Static file — no server required               |

**External dependency** (CDN, loaded at runtime):
```
https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js
```

If the CDN fails to load, the chart canvas is replaced with a Czech-language fallback warning message.

---

## File Anatomy: `index.html`

The file is structured in three logical sections inside one HTML document.

### 1. `<style>` block (lines 7–58)
All styling is inline. Key design tokens are defined as CSS custom properties on `:root`:

```css
:root {
  --bg:   #0b0f14;   /* dark navy background */
  --text: #e9eef7;   /* near-white body text  */
  --muted:#a9b4c7;   /* secondary/label text  */
  --line: #263247;   /* border / divider      */
  --good: #2ee59d;   /* positive delta (green)*/
  --bad:  #ff6b6b;   /* negative delta (red)  */
}
```

Layout uses CSS Grid (12-column) and Flexbox. KPI tiles span 3 columns each on desktop, 6 columns on `max-width: 980px`.

### 2. `<body>` / HTML structure (lines 60–130)
```
<header>   — title + subtitle
<main>
  <section class="grid tiles">   — 4 KPI tiles (hardcoded values)
  <section class="grid charts">  — Chart.js canvas wrapped in a .card
  <section class="card">         — Interpretation bullet list
<footer>   — data source attribution
```

KPI tiles are **fully static HTML** — they are not driven by the JavaScript data arrays. When updating data, both the JS arrays and the tile HTML must be updated manually.

### 3. `<script>` block (lines 134–259)
Contains all JavaScript:

- **`labels`** — array of 12 Czech month names
- **`rev24` / `rev25`** — monthly revenue in CZK for 2024 and 2025
- **`pno24` / `pno25`** — monthly PNO (%) for 2024 and 2025
- **`fmtCZK`** — `Intl.NumberFormat` instance for currency display
- Canvas wrapper setup — inserts a 420px-tall `<div>` around the canvas to control chart height
- Chart.js instantiation with dual Y-axes:
  - Left axis (`y`): Revenue in CZK
  - Right axis (`y1`): PNO in percent

---

## Data

All data is hardcoded directly in the JavaScript. The original source is CSV exports from the Google Ads interface.

### Updating data for a new reporting period

1. Export the required metrics from Google Ads (monthly breakdown, CZK, both years).
2. Replace the four data arrays in the `<script>` block:
   ```js
   const rev24 = [/* 12 monthly values in CZK */];
   const rev25 = [/* 12 monthly values in CZK */];
   const pno24 = [/* 12 monthly PNO values in % */];
   const pno25 = [/* 12 monthly PNO values in % */];
   ```
3. Update the four KPI tiles in the HTML with the new annual totals and YoY deltas.
4. Update the interpretation bullet points if the narrative changes.

### KPI tiles (hardcoded in HTML)
| Metric | Czech label | 2025 value | YoY |
|--------|-------------|-----------|-----|
| Revenue | Tržby | 13 689 251 Kč | −2,2 % |
| Sales (hard conversions) | Prodeje (hard konverze) | 4 469 | +12,1 % |
| Ad costs | Náklady | 2 502 682 Kč | −4,2 % |
| PNO (cost/revenue ratio) | PNO (náklady / tržby) | 18,28 % | −0,38 p. b. |

Delta badges use CSS class `good` (green, `--good`) or `bad` (red, `--bad`). Note: lower PNO is better, so a decrease in PNO uses `good` even though it is a negative number.

---

## CSS Conventions

- All CSS is in the `<style>` block inside `<head>` — no external stylesheet.
- Use CSS custom properties (`var(--*)`) for all colours; avoid hardcoded hex in new rules.
- Spacing unit: `px` throughout (no `rem` or `em`).
- New card-like elements should follow the existing `.card` pattern (gradient background, `--line` border, `border-radius: 18px`, box-shadow).
- Responsive breakpoint: `980px` (switch 3-column tiles to 2-column).

---

## JavaScript Conventions

- Plain ES2020 vanilla JS — no imports, no TypeScript, no framework.
- Czech locale formatting via `Intl.NumberFormat('cs-CZ', ...)` — do not hard-format numbers as strings.
- Tooltip decimal separator: Czech convention uses a comma, so `toFixed(2).replace('.', ',')` is applied to PNO percentages.
- Chart.js interaction mode is `'index'` with `intersect: false` so both datasets are shown in the tooltip on hover.
- Do not add `console.log` statements or debugging code to the committed file.

---

## Deployment

Because there is no build step, deployment is a direct file copy:

- **Local preview**: Open `index.html` in any modern browser. No server required.
- **Static hosting**: Copy `index.html` to any static host (GitHub Pages, Netlify, S3, etc.).
- **CDN dependency**: The Chart.js CDN must be reachable. Offline environments or strict CSP setups may block it — the fallback warning message will display in that case.

---

## Development Workflow

1. Make changes directly in `index.html`.
2. Open in a browser to verify the chart renders and KPI tiles are correct.
3. Verify on a narrow viewport (~375px) to check responsive tile layout.
4. Commit with a descriptive message (e.g., `Update 2025 data through Q3`).
5. Push to the designated branch and open a pull request if applicable.

There are no linters, formatters, or pre-commit hooks configured. Keep code style consistent with the existing file (2-space indentation inside the `<style>` and `<script>` blocks).

---

## Adding New Metrics

To add a fifth KPI tile or a new chart dataset:

1. **Tile**: Add a new `<div class="tile">` inside the `.tiles` section. Adjust `grid-column: span N` so all tiles fit the 12-column grid.
2. **Chart dataset**: Add a new entry to the `datasets` array in the Chart.js config. Assign it `yAxisID: 'y'` (or create a new axis) and provide colour via `rgba(...)` following the existing muted-opacity-for-prior-year pattern.
3. **Legend**: Add a matching `<span>` with a `.dot` inside the `.legend` div below the canvas.
4. **Data array**: Define the new monthly data array near the top of the `<script>` block alongside the existing arrays.
