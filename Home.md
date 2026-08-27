# OpenCharts

**98 chart types** you can edit live and copy as HTML, CSS and JavaScript.
No build step, no framework, no account.

**[Open the gallery](https://hamza928505.github.io/OpenCharts/)**

## What is in this wiki

The [README](https://github.com/Hamza928505/OpenCharts#readme) is the guide — how to run it, paste your data, share a
chart, read a file. This wiki is the **reference**: the parts too long to sit in a README.

| Page | What it answers |
|---|---|
| [Chart Catalogue](Chart-Catalogue) | All 98 charts, what each is for, which engine draws it |
| [Data Formats](Data-Formats) | "I have this table — what can draw it?" |
| [Reading a Chart](Reading-a-Chart) | How to read each chart, and how each one misleads |
| [FAQ](FAQ) | Nothing renders, my file will not read, my country is grey |

## The shape of it

| | |
|---|---|
| Charts | 98 |
| Categories | 15 |
| Table layouts accepted | 15 |
| Charts needing no charting library at all | 42 |

### Categories

- **Line & Area** — 12 charts
- **Bar** — 9 charts
- **Deviation** — 3 charts
- **Part to Whole** — 8 charts
- **Radar** — 3 charts
- **Scatter** — 5 charts
- **Distribution** — 10 charts
- **Hierarchy** — 6 charts
- **Network** — 5 charts
- **Flow** — 5 charts
- **Comparison** — 12 charts
- **Finance** — 4 charts
- **Geo** — 8 charts
- **KPI & Micro** — 3 charts
- **Custom Engine** — 5 charts

### Engines

Each chart is drawn by whichever engine suits it; the badge on every gallery tile says which.

| Engine | Charts |
|---|---|
| Chart.js | 39 |
| Canvas 2D — hand-drawn, no charting library | 36 |
| D3 — SVG, including every map | 17 |
| OpenCharts engine — dependency-free | 5 |
| DOM / CSS | 1 |

## One thing worth knowing up front

No chart here invents its own numbers. Every one opens on literal data you can edit,
and a renderer that does not read its data from the spec is treated as a bug rather
than a demo. If a chart appears to be showing you something, it is showing you the
table underneath it.

---

*MIT licensed. Generated from the registry — where a count here disagrees with the code, the code is right.*
