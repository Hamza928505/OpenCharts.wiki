# Chart Catalogue

All 114 charts, grouped by category. **Every title links straight into the studio**,
where the chart opens with editable data and a copyable snippet.

The *Data* column names the table layout it reads — see [Data Formats](Data-Formats)
for what each means and how to lay one out.

**Jump to:** [Line & Area](#line--area) · [Bar](#bar) · [Deviation](#deviation) · [Part to Whole](#part-to-whole) · [Radar](#radar) · [Scatter](#scatter) · [Distribution](#distribution) · [Hierarchy](#hierarchy) · [Network](#network) · [Flow](#flow) · [Comparison](#comparison) · [Finance](#finance) · [Geo](#geo) · [KPI & Micro](#kpi--micro) · [Custom Engine](#custom-engine)

## Line & Area

13 charts.

| Chart | What it is for | Engine | Data |
|---|---|---|---|
| [Basic Line](https://hamza928505.github.io/OpenCharts/studio.html?chart=line-basic) | A single measure over time — the default answer to "how has this moved?" | Chart.js | `labelSeries` |
| [Multi-Series Line](https://hamza928505.github.io/OpenCharts/studio.html?chart=line-multi) | Several measures on one scale, so the reader compares shapes rather than levels. | Chart.js | `labelSeries` |
| [Stepped Line](https://hamza928505.github.io/OpenCharts/studio.html?chart=line-stepped) | For values that hold flat then jump — prices, tiers, headcount. | Chart.js | `labelSeries` |
| [Stepped Line — Multi](https://hamza928505.github.io/OpenCharts/studio.html?chart=line-stepped-multi) | Two plans side by side, each holding its price until it changes. | Chart.js | `labelSeries` |
| [Area](https://hamza928505.github.io/OpenCharts/studio.html?chart=area-basic) | A filled line. The fill implies accumulation, so use it for volumes, not rates. | Chart.js | `labelSeries` |
| [Stacked Area](https://hamza928505.github.io/OpenCharts/studio.html?chart=area-stacked) | Composition over time. Only the bottom band has a flat baseline — read the total, not the middles. | Chart.js | `labelSeries` |
| [Confidence Band](https://hamza928505.github.io/OpenCharts/studio.html?chart=area-band) | A mean line inside an upper and lower bound — a forecast that admits its uncertainty. | Chart.js | `labelValue` |
| [100% Stacked Area](https://hamza928505.github.io/OpenCharts/studio.html?chart=area-100stacked) | Share of total over time. Every column sums to 100, so only the mix moves. | Chart.js | `labelSeries` |
| [Step Area](https://hamza928505.github.io/OpenCharts/studio.html?chart=step-area) | A stepped line with the space beneath filled — discrete states that hold, then change. | Chart.js | `labelSeries` |
| [Fan Chart](https://hamza928505.github.io/OpenCharts/studio.html?chart=fan-chart) | A projection whose uncertainty widens with distance. History is one line; the future is a spread. | Chart.js | `labelValue` |
| [Horizon Chart](https://hamza928505.github.io/OpenCharts/studio.html?chart=horizon-chart) | An area chart folded into bands so it survives being one-quarter the height. Density over precision. | Canvas 2D | `rowSeries` |
| [Spiral Plot](https://hamza928505.github.io/OpenCharts/studio.html?chart=spiral-plot) | Time coiled outward so each turn is one cycle — weekly or seasonal rhythm becomes visible. | Canvas 2D | `labelValue` |
| [Radial Line](https://hamza928505.github.io/OpenCharts/studio.html?chart=radial-line) | A cycle wrapped into a circle, so the end of one turn meets the start of the next. For seasons, hours and anything that repeats. | Canvas 2D | `labelSeries` |

## Bar

9 charts.

| Chart | What it is for | Engine | Data |
|---|---|---|---|
| [Vertical Bar](https://hamza928505.github.io/OpenCharts/studio.html?chart=bar-vertical) | Discrete comparison across a handful of categories. The workhorse. | Chart.js | `labelSeries` |
| [Stacked Bar](https://hamza928505.github.io/OpenCharts/studio.html?chart=bar-stacked) | Parts inside a total. Reliable for the total and the bottom band, harder for the middles. | Chart.js | `labelSeries` |
| [Horizontal Bar](https://hamza928505.github.io/OpenCharts/studio.html?chart=bar-horizontal) | Rotate when the category names are long — labels stay readable and ranking reads top-down. | Chart.js | `labelValue` |
| [100% Stacked Bar](https://hamza928505.github.io/OpenCharts/studio.html?chart=bar-100stacked) | Share of total per group. Every column reaches 100%, so only the mix is comparable. | Chart.js | `labelSeries` |
| [Diverging Bar](https://hamza928505.github.io/OpenCharts/studio.html?chart=bar-diverging) | Signed values around a zero baseline — variance, sentiment, net change. | Chart.js | `labelValue` |
| [Floating Bar (Gantt)](https://hamza928505.github.io/OpenCharts/studio.html?chart=bar-floating) | Bars given a start and an end instead of a length — schedules and ranges. | Chart.js | `pairs` |
| [Waterfall](https://hamza928505.github.io/OpenCharts/studio.html?chart=bar-waterfall) | How a starting figure becomes an ending figure, one contribution at a time. | Chart.js | `items` |
| [Butterfly (Population Pyramid)](https://hamza928505.github.io/OpenCharts/studio.html?chart=bar-butterfly) | Two groups mirrored across a shared category axis. One side is negated to fan out. | Chart.js | `pairs` |
| [Lollipop](https://hamza928505.github.io/OpenCharts/studio.html?chart=bar-lollipop) | A bar reduced to a stem and a dot — less ink for the same ranking, at any density. | Canvas 2D | `items` |

## Deviation

3 charts.

| Chart | What it is for | Engine | Data |
|---|---|---|---|
| [Surplus / Deficit Line](https://hamza928505.github.io/OpenCharts/studio.html?chart=surplus-deficit-line) | One line against a baseline, filled two colours. Reads sign and magnitude at once. | Canvas 2D | `labelValue` |
| [Diverging Stacked Bar (Likert)](https://hamza928505.github.io/OpenCharts/studio.html?chart=bar-diverging-stacked) | Survey responses split around a neutral centre. The standard chart for agree/disagree scales. | Chart.js | `rowSeries` |
| [Spine Chart](https://hamza928505.github.io/OpenCharts/studio.html?chart=spine-chart) | Two contrasting groups either side of a shared spine, with the categories down the middle. | Canvas 2D | `pairs` |

## Part to Whole

11 charts.

| Chart | What it is for | Engine | Data |
|---|---|---|---|
| [Pie](https://hamza928505.github.io/OpenCharts/studio.html?chart=pie) | Share of a single total. Honest up to about five slices, misleading beyond that. | Chart.js | `labelValue` |
| [Doughnut](https://hamza928505.github.io/OpenCharts/studio.html?chart=doughnut) | A pie with the middle removed — the hole is free space for a headline number. | Chart.js | `labelValue` |
| [Gauge](https://hamza928505.github.io/OpenCharts/studio.html?chart=doughnut-gauge) | A half doughnut reading one number against its ceiling. Score, capacity, progress. | Chart.js | `labelValue` |
| [Polar Area](https://hamza928505.github.io/OpenCharts/studio.html?chart=polar-area) | Equal angles, varying radius. Reads cyclical magnitude better than a pie. | Chart.js | `labelValue` |
| [Nightingale Rose](https://hamza928505.github.io/OpenCharts/studio.html?chart=nightingale-rose) | Florence Nightingale's coxcomb: radius scaled by square root so area, not length, carries the value. | Canvas 2D | `labelValue` |
| [Waffle](https://hamza928505.github.io/OpenCharts/studio.html?chart=waffle) | A hundred squares. Counting beats angle-judging, so small shares stay legible. | DOM / CSS | `items` |
| [Dot Matrix](https://hamza928505.github.io/OpenCharts/studio.html?chart=dot-matrix) | One dot per unit, blocked by category. The count is there to be counted rather than estimated off an axis. | Canvas 2D | `items` |
| [Proportional Area](https://hamza928505.github.io/OpenCharts/studio.html?chart=proportional-area) | Shapes scaled so area — not width — carries the value. Nested to make the ratio directly comparable. | Canvas 2D | `items` |
| [Radial Column](https://hamza928505.github.io/OpenCharts/studio.html?chart=radial-column) | Bars grown outward from a common circle. Fits many more categories than a bar chart, at the cost of comparing them exactly. | Canvas 2D | `labelValue` |
| [Nested Proportional Area](https://hamza928505.github.io/OpenCharts/studio.html?chart=nested-area) | Circles sized by area and drawn one inside another. Shows a part sitting inside its whole rather than beside it. | Canvas 2D | `items` |
| [Pictogram (Isotype)](https://hamza928505.github.io/OpenCharts/studio.html?chart=pictogram) | Counting in icons rather than squares. Isotype’s rule still holds: repeat the symbol, never scale it. | Canvas 2D | `items` |

## Radar

3 charts.

| Chart | What it is for | Engine | Data |
|---|---|---|---|
| [Radar](https://hamza928505.github.io/OpenCharts/studio.html?chart=radar-single) | One profile across several dimensions. Good for shape, poor for exact values. | Chart.js | `labelSeries` |
| [Radar — Comparison](https://hamza928505.github.io/OpenCharts/studio.html?chart=radar-multi) | Overlaid profiles. Three is the practical ceiling before the shapes stop separating. | Chart.js | `labelSeries` |
| [Radar — Filled](https://hamza928505.github.io/OpenCharts/studio.html?chart=radar-filled) | A single strongly filled profile, when the silhouette is the whole message. | Chart.js | `labelSeries` |

## Scatter

8 charts.

| Chart | What it is for | Engine | Data |
|---|---|---|---|
| [Scatter](https://hamza928505.github.io/OpenCharts/studio.html?chart=scatter-basic) | Two measures per item. The eye reads correlation from the cloud, not from any one dot. | Chart.js | `labelValue` |
| [Scatter — Clusters](https://hamza928505.github.io/OpenCharts/studio.html?chart=scatter-clusters) | Segments given their own colour, so the groups separate without a legend hunt. | Chart.js | `xyGroups` |
| [Bubble](https://hamza928505.github.io/OpenCharts/studio.html?chart=bubble) | A scatter with a third measure in the radius. Area encodes size — never diameter. | Chart.js | `xyGroups` |
| [Hexagonal Binning](https://hamza928505.github.io/OpenCharts/studio.html?chart=hexbin) | Counts points into hexagons and shades by how many landed in each. Reads density where a scatter has gone solid. | Canvas 2D | `labelValue` |
| [Scatterplot Matrix](https://hamza928505.github.io/OpenCharts/studio.html?chart=splom) | Every pair of variables plotted against every other. Finds the relationship worth a chart of its own. | Canvas 2D | `labelSeries` |
| [2D Density Contour](https://hamza928505.github.io/OpenCharts/studio.html?chart=density-contour) | Smooths a cloud of points into nested bands of equal density — a topographic map of where the data sits. | D3 | `labelValue` |
| [Connected Scatter](https://hamza928505.github.io/OpenCharts/studio.html?chart=connected-scatter) | A scatter whose points are joined in time order — traces how two variables moved together. | Chart.js | `xyGroups` |
| [Quadrant Chart](https://hamza928505.github.io/OpenCharts/studio.html?chart=quadrant-chart) | A scatter cut into four named zones. The labels do the interpreting, which is the whole appeal — and the risk. | Canvas 2D | `items` |

## Distribution

11 charts.

| Chart | What it is for | Engine | Data |
|---|---|---|---|
| [Histogram](https://hamza928505.github.io/OpenCharts/studio.html?chart=histogram) | Counts per bucket. Bin width is a real editorial choice — change it and see. | Chart.js | `observations` |
| [Box Plot](https://hamza928505.github.io/OpenCharts/studio.html?chart=box-plot) | Median, quartiles, whiskers and outliers — five numbers that survive skew. | Chart.js | `observations` |
| [Violin](https://hamza928505.github.io/OpenCharts/studio.html?chart=violin) | A mirrored kernel density estimate. Shows shape a box plot flattens — bimodality, skew. | Canvas 2D | `observations` |
| [Heatmap](https://hamza928505.github.io/OpenCharts/studio.html?chart=heatmap) | Density across two categorical axes. Colour carries the value, position carries the key. | Chart.js | `matrix` |
| [Density Plot](https://hamza928505.github.io/OpenCharts/studio.html?chart=density-plot) | A smoothed histogram. No bin-width argument, but the bandwidth choice is doing the same work. | Canvas 2D | `observations` |
| [Ridgeline Plot](https://hamza928505.github.io/OpenCharts/studio.html?chart=ridgeline) | Densities stacked and overlapped down the page. Trades exact values for a very readable shift. | Canvas 2D | `observations` |
| [Cumulative Curve (ECDF)](https://hamza928505.github.io/OpenCharts/studio.html?chart=ecdf) | Every point answers "what share is below this value?" — no binning decision to argue about. | Canvas 2D | `observations` |
| [Beeswarm](https://hamza928505.github.io/OpenCharts/studio.html?chart=beeswarm) | Every observation as its own dot, nudged aside so none hide. Honest about sample size. | Canvas 2D | `observations` |
| [Barcode Plot](https://hamza928505.github.io/OpenCharts/studio.html?chart=barcode-plot) | One thin tick per observation on a shared scale. Reads clustering and outliers in almost no height. | Canvas 2D | `observations` |
| [Radial Histogram](https://hamza928505.github.io/OpenCharts/studio.html?chart=radial-histogram) | Bins wrapped around a circle. The right choice when the variable itself is angular — wind, time of day. | Canvas 2D | `labelValue` |
| [Stem & Leaf Plot](https://hamza928505.github.io/OpenCharts/studio.html?chart=stem-leaf) | A histogram that keeps the digits. The bars are made of the numbers themselves, so nothing is rounded away. | Canvas 2D | `observations` |

## Hierarchy

7 charts.

| Chart | What it is for | Engine | Data |
|---|---|---|---|
| [Treemap](https://hamza928505.github.io/OpenCharts/studio.html?chart=treemap) | Nested rectangles sized by value. Packs a lot of parts into a fixed frame. | Chart.js | `tree` |
| [Sunburst](https://hamza928505.github.io/OpenCharts/studio.html?chart=sunburst) | Radial partition — depth outward, share by angle. Reads a deep tree in one glance. | D3 | `tree` |
| [Circle Pack](https://hamza928505.github.io/OpenCharts/studio.html?chart=bubble-pack) | Circles packed by size and tinted by group. Friendlier than a treemap, less precise. | D3 | `items` |
| [Icicle](https://hamza928505.github.io/OpenCharts/studio.html?chart=icicle) | A sunburst unrolled. Depth runs one way, share the other — easier to label than the radial form. | D3 | `tree` |
| [Dendrogram](https://hamza928505.github.io/OpenCharts/studio.html?chart=dendrogram) | The tree drawn as a tree. Shows structure and depth rather than the size of each part. | D3 | `tree` |
| [Voronoi Diagram](https://hamza928505.github.io/OpenCharts/studio.html?chart=voronoi) | Space divided by nearest point. Every cell is the territory closest to its seed. | D3 | `places` |
| [Radial Dendrogram](https://hamza928505.github.io/OpenCharts/studio.html?chart=dendrogram-radial) | The tree laid around a circle, leaves on the circumference. Fits a deeper hierarchy than a page is wide. | D3 | `tree` |

## Network

6 charts.

| Chart | What it is for | Engine | Data |
|---|---|---|---|
| [Network Graph](https://hamza928505.github.io/OpenCharts/studio.html?chart=network) | Force-directed nodes and edges. Good for structure and clustering, poor for anything precise. | D3 | `edges` |
| [Arc Diagram](https://hamza928505.github.io/OpenCharts/studio.html?chart=arc-diagram) | Nodes on one line, links as arcs above it. Trades the freedom of a force layout for a readable order. | D3 | `edges` |
| [Adjacency Matrix](https://hamza928505.github.io/OpenCharts/studio.html?chart=adjacency-matrix) | The same graph as a grid. Unreadable for paths, but far better than a hairball for dense networks. | Canvas 2D | `edges` |
| [Parallel Sets](https://hamza928505.github.io/OpenCharts/studio.html?chart=parallel-sets) | Categorical flow across several dimensions. A Sankey for attributes rather than quantities. | Canvas 2D | `dimensions` |
| [Venn Diagram](https://hamza928505.github.io/OpenCharts/studio.html?chart=venn) | Overlapping sets. Honest for two or three; past that the geometry stops being able to tell the truth. | Canvas 2D | `items` |
| [Non-ribbon Chord](https://hamza928505.github.io/OpenCharts/studio.html?chart=chord-nonribbon) | Nodes on a circle joined by thin curves instead of ribbons. Keeps forty connections countable where a chord diagram would go solid. | D3 | `edges` |

## Flow

6 charts.

| Chart | What it is for | Engine | Data |
|---|---|---|---|
| [Sankey](https://hamza928505.github.io/OpenCharts/studio.html?chart=sankey) | Quantities moving between stages. Ribbon width is the volume; the drop-offs are the story. | Chart.js | `links` |
| [Chord Diagram](https://hamza928505.github.io/OpenCharts/studio.html?chart=chord) | Symmetric flows between every pair. Ribbon thickness is the shared volume. | D3 | `links` |
| [Funnel](https://hamza928505.github.io/OpenCharts/studio.html?chart=funnel) | Stage-by-stage attrition. The taper is the drop-off; the side column is the honest number. | Canvas 2D | `items` |
| [Marimekko](https://hamza928505.github.io/OpenCharts/studio.html?chart=marimekko) | Column width is one measure, segment height another — market size against mix. | Canvas 2D | `items` |
| [Stream Graph](https://hamza928505.github.io/OpenCharts/studio.html?chart=stream-graph) | A stacked area freed from the baseline. Reads total volume and rhythm, not exact values. | D3 | `labelSeries` |
| [Alluvial Diagram](https://hamza928505.github.io/OpenCharts/studio.html?chart=alluvial) | One population re-sorted stage by stage. Blocks are where everybody is now; ribbons are who moved where. | D3 | `links` |

## Comparison

17 charts.

| Chart | What it is for | Engine | Data |
|---|---|---|---|
| [Word Cloud](https://hamza928505.github.io/OpenCharts/studio.html?chart=word-cloud) | Words sized by their count. Fast to read the top few terms, and honest about nothing below them. | Canvas 2D | `items` |
| [Tally Chart](https://hamza928505.github.io/OpenCharts/studio.html?chart=tally-chart) | Counts as five-bar gates, the way they were written down in the field. Exact for small numbers, useless for large ones. | Canvas 2D | `items` |
| [Slope Chart](https://hamza928505.github.io/OpenCharts/studio.html?chart=slope-chart) | Two points per item joined by a line. Rank change and direction, nothing else. | Canvas 2D | `pairs` |
| [Candlestick](https://hamza928505.github.io/OpenCharts/studio.html?chart=candlestick) | Open, high, low and close in one mark. Body is the move, wick is the range. | Canvas 2D | `ohlc` |
| [Parallel Coordinates](https://hamza928505.github.io/OpenCharts/studio.html?chart=parallel-coords) | One line per item crossing several axes. Crossings mean trade-offs. | D3 | `rowSeries` |
| [Bump Chart](https://hamza928505.github.io/OpenCharts/studio.html?chart=bump-chart) | Rank over time on a reversed axis, so first place sits on top and crossings are overtakes. | Chart.js | `labelSeries` |
| [Bar + Line](https://hamza928505.github.io/OpenCharts/studio.html?chart=mixed-bar-line) | A magnitude on the left axis and a rate on the right. Two units, one frame. | Chart.js | `labelSeries` |
| [Stacked Bar + Total Line](https://hamza928505.github.io/OpenCharts/studio.html?chart=mixed-stacked-line) | Composition in the stack, total on the line — the figure the stack makes hard to read. | Chart.js | `labelSeries` |
| [Dumbbell](https://hamza928505.github.io/OpenCharts/studio.html?chart=dumbbell) | Two dots joined by a rule. The gap is the point, which is exactly what a paired bar chart buries. | Canvas 2D | `pairs` |
| [Pareto Chart](https://hamza928505.github.io/OpenCharts/studio.html?chart=pareto) | Sorted bars with a cumulative curve. Finds the few causes behind most of the effect. | Chart.js | `items` |
| [Span Chart](https://hamza928505.github.io/OpenCharts/studio.html?chart=span-chart) | Range only — the minimum and maximum, with the body of the bar removed. Emphasises spread, not size. | Canvas 2D | `pairs` |
| [Bar with Error Bars](https://hamza928505.github.io/OpenCharts/studio.html?chart=error-bars) | Means with their uncertainty drawn on. A bar without this is a claim without a confidence interval. | Canvas 2D | `items` |
| [Timeline](https://hamza928505.github.io/OpenCharts/studio.html?chart=timeline) | Priestley’s chart: one bar per span of time, stacked into lanes. Duration and overlap at a glance. | Canvas 2D | `items` |
| [Calendar Heatmap](https://hamza928505.github.io/OpenCharts/studio.html?chart=calendar-heatmap) | A year as a grid of weeks. Made famous by contribution graphs; good for any daily count. | Canvas 2D | `labelValue` |
| [Cycle Plot](https://hamza928505.github.io/OpenCharts/studio.html?chart=cycle-plot) | A small trend line inside each season, against that season's own mean. Separates "Julys are high" from "Julys are rising". | Canvas 2D | `labelSeries` |
| [Dot Plot](https://hamza928505.github.io/OpenCharts/studio.html?chart=dot-plot) | One row per category, a dot per series on a shared axis. Reads more series than a grouped bar without the clutter of bars. | Canvas 2D | `labelSeries` |
| [Time Table](https://hamza928505.github.io/OpenCharts/studio.html?chart=time-table) | A schedule grid: rows against time slots, filled only where something happens. The empty cells are half the message. | Canvas 2D | `matrix` |

## Finance

4 charts.

| Chart | What it is for | Engine | Data |
|---|---|---|---|
| [OHLC Bar](https://hamza928505.github.io/OpenCharts/studio.html?chart=ohlc) | The candlestick’s older sibling: a vertical range with ticks left for open and right for close. | Canvas 2D | `ohlc` |
| [Renko](https://hamza928505.github.io/OpenCharts/studio.html?chart=renko) | A brick is laid only when price moves a fixed amount. Time disappears; noise goes with it. | Canvas 2D | `ohlc` |
| [Point & Figure](https://hamza928505.github.io/OpenCharts/studio.html?chart=point-figure) | Columns of X and O. A new column starts only when price reverses by a set number of boxes. | Canvas 2D | `ohlc` |
| [Kagi](https://hamza928505.github.io/OpenCharts/studio.html?chart=kagi) | A line that thickens on a break to a new high and thins on a break to a new low. Direction, not duration. | Canvas 2D | `ohlc` |

## Geo

8 charts.

| Chart | What it is for | Engine | Data |
|---|---|---|---|
| [Choropleth Map](https://hamza928505.github.io/OpenCharts/studio.html?chart=choropleth) | Regions shaded by value. Only ever for rates and ratios — shade a raw count and you have drawn a population map. | D3 | `regions` |
| [Globe](https://hamza928505.github.io/OpenCharts/studio.html?chart=globe) | The world as a sphere, shaded by value. Drag to spin it. Honest 3D — no extrusion, no occlusion, no distorted areas. | D3 | `regions` |
| [City Map](https://hamza928505.github.io/OpenCharts/studio.html?chart=city-map) | One country, with a value at each city. The common case when the statistic you have is local, not national. | D3 | `places` |
| [Proportional Symbol Map](https://hamza928505.github.io/OpenCharts/studio.html?chart=proportional-symbol-map) | Circles sized by value at each location. The right chart for counts, where a choropleth would mislead. | D3 | `places` |
| [Dot Density Map](https://hamza928505.github.io/OpenCharts/studio.html?chart=dot-density-map) | One dot per n units, scattered inside each region. Shows where things are without shading whole areas. | D3 | `regions` |
| [Flow Map](https://hamza928505.github.io/OpenCharts/studio.html?chart=flow-map) | Movement between places, drawn as arcs whose width is the volume. Origin, destination and size in one mark. | D3 | `places` |
| [Tile Grid Map](https://hamza928505.github.io/OpenCharts/studio.html?chart=tile-map) | Every region an equal square in roughly the right place. Gives Luxembourg the same room as France — deliberately. | Canvas 2D | `items` |
| [Cartogram (Non-contiguous)](https://hamza928505.github.io/OpenCharts/studio.html?chart=cartogram) | Each country shrunk about its own centre in proportion to its value. Keeps the shapes; abandons the adjacency. | D3 | `regions` |

## KPI & Micro

3 charts.

| Chart | What it is for | Engine | Data |
|---|---|---|---|
| [Sparkline](https://hamza928505.github.io/OpenCharts/studio.html?chart=sparkline) | Tufte’s word-sized graphic: shape only, no axes. Meant to sit inline with text or in a table cell. | Canvas 2D | `rowSeries` |
| [Bullet Chart](https://hamza928505.github.io/OpenCharts/studio.html?chart=bullet-chart) | Stephen Few’s replacement for the dashboard gauge: actual, target and qualitative bands in one row. | Canvas 2D | `items` |
| [Radial Bar](https://hamza928505.github.io/OpenCharts/studio.html?chart=radial-bar) | Bars bent into concentric arcs. Compact and popular, though the outer ring always looks longer than it is. | Canvas 2D | `items` |

## Custom Engine

5 charts.

| Chart | What it is for | Engine | Data |
|---|---|---|---|
| [Line — Custom Engine](https://hamza928505.github.io/OpenCharts/studio.html?chart=engine-line) | The same line chart with no Chart.js on the page. Canvas, DPR-aware, ~12KB of engine. | OpenCharts | `labelSeries` |
| [Area — Custom Engine](https://hamza928505.github.io/OpenCharts/studio.html?chart=engine-area) | The engine has no separate area class — it is the line chart with the fill switched on. | OpenCharts | `labelSeries` |
| [Bar — Custom Engine](https://hamza928505.github.io/OpenCharts/studio.html?chart=engine-bar) | Grouped, stacked or horizontal from one config key, drawn straight to canvas. | OpenCharts | `labelSeries` |
| [Pie / Doughnut — Custom Engine](https://hamza928505.github.io/OpenCharts/studio.html?chart=engine-pie) | One class covers both, with a centre-text slot the doughnut hole was made for. | OpenCharts | `items` |
| [Scatter — Custom Engine](https://hamza928505.github.io/OpenCharts/studio.html?chart=engine-scatter) | Points, optional bubble sizing, and a least-squares trend line the engine computes itself. | OpenCharts | `xyGroups` |

---

*Generated from the registry by `tools/build-wiki.mjs`. Do not edit by hand — regenerate.*
