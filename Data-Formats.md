# Data Formats

Every chart takes a table. There are 15 layouts between them.

Paste, type or upload a table in the studio and the chart redraws on it. Commas, tabs
and semicolons all work; a header row is detected, and `1,234`, `$99` and `42%` all
read as numbers. A title row above the table is skipped, and the editor says how many
it dropped. The gallery can also go the other way — paste a table into it and it
narrows itself to the charts that can read it, offering the columns of your table a
chart can take where it cannot take all of them.

## At a glance

| Layout | Charts | In one line |
|---|---|---|
| [`labelSeries`](#labelseries) | 25 | The first column names each row; every column after it becomes its own series. |
| [`items`](#items) | 21 | One row per item: a name and the number beside it. |
| [`labelValue`](#labelvalue) | 17 | A label and a single value per row. |
| [`observations`](#observations) | 9 | Raw measurements, one per row, as a group name and a value — or one column per group. |
| [`pairs`](#pairs) | 6 | A fixed set of columns per row, usually a label and two values set against each other. |
| [`ohlc`](#ohlc) | 5 | Open, high, low and close, in that order. |
| [`tree`](#tree) | 5 | A hierarchy: one level per column, a `Parent > Child` path in a single cell, or both in the same table. |
| [`edges`](#edges) | 4 | A source and a target, and nothing else. |
| [`places`](#places) | 4 | A place and where it sits: a name, a longitude, a latitude and a value. |
| [`regions`](#regions) | 4 | A country name and its value. |
| [`rowSeries`](#rowseries) | 4 | The transpose: each *row* is one series and every column after the name is a point along it. |
| [`xyGroups`](#xygroups) | 4 | A group name and an x/y position per row — or just x and y where there is one group. |
| [`links`](#links) | 3 | A row is a whole path, not one hop. |
| [`matrix`](#matrix) | 2 | A grid: the first column labels the row, every column after it is one cell. |
| [`dimensions`](#dimensions) | 1 | One column per dimension, named by its heading, then the count. |

---

## labelSeries

The first column names each row; every column after it becomes its own series. The ordinary spreadsheet layout.

An example, as [Basic Line](https://hamza928505.github.io/OpenCharts/studio.html?chart=line-basic) opens:

```
region,2023,2024
North,520,680
South,440,575
East,610,720
West,380,495
```

**25 charts read this layout:**

| Chart | Columns it expects |
|---|---|
| [Basic Line](https://hamza928505.github.io/OpenCharts/studio.html?chart=line-basic) | `region`, `2023`, `2024` |
| [Multi-Series Line](https://hamza928505.github.io/OpenCharts/studio.html?chart=line-multi) | `region`, `2023`, `2024` |
| [Stepped Line](https://hamza928505.github.io/OpenCharts/studio.html?chart=line-stepped) | `region`, `2023`, `2024` |
| [Stepped Line — Multi](https://hamza928505.github.io/OpenCharts/studio.html?chart=line-stepped-multi) | `region`, `2023`, `2024` |
| [Area](https://hamza928505.github.io/OpenCharts/studio.html?chart=area-basic) | `region`, `2023`, `2024` |
| [Stacked Area](https://hamza928505.github.io/OpenCharts/studio.html?chart=area-stacked) | `region`, `2023`, `2024` |
| [100% Stacked Area](https://hamza928505.github.io/OpenCharts/studio.html?chart=area-100stacked) | `region`, `2023`, `2024` |
| [Step Area](https://hamza928505.github.io/OpenCharts/studio.html?chart=step-area) | `region`, `2023`, `2024` |
| [Vertical Bar](https://hamza928505.github.io/OpenCharts/studio.html?chart=bar-vertical) | `region`, `2023`, `2024` |
| [Stacked Bar](https://hamza928505.github.io/OpenCharts/studio.html?chart=bar-stacked) | `region`, `2023`, `2024` |
| [100% Stacked Bar](https://hamza928505.github.io/OpenCharts/studio.html?chart=bar-100stacked) | `region`, `2023`, `2024` |
| [Radar](https://hamza928505.github.io/OpenCharts/studio.html?chart=radar-single) | `axis`, `Score` |
| [Radar — Comparison](https://hamza928505.github.io/OpenCharts/studio.html?chart=radar-multi) | `axis`, `Us`, `Them` |
| [Radar — Filled](https://hamza928505.github.io/OpenCharts/studio.html?chart=radar-filled) | `axis`, `Team` |
| [Scatterplot Matrix](https://hamza928505.github.io/OpenCharts/studio.html?chart=splom) | `item`, `Price`, `Rating`, `Reviews` |
| [Radial Line](https://hamza928505.github.io/OpenCharts/studio.html?chart=radial-line) | `month`, `2024`, `2025` |
| [Stream Graph](https://hamza928505.github.io/OpenCharts/studio.html?chart=stream-graph) | `region`, `2023`, `2024` |
| [Bump Chart](https://hamza928505.github.io/OpenCharts/studio.html?chart=bump-chart) | `region`, `2023`, `2024` |
| [Bar + Line](https://hamza928505.github.io/OpenCharts/studio.html?chart=mixed-bar-line) | `quarter`, `Revenue`, `Growth` |
| [Stacked Bar + Total Line](https://hamza928505.github.io/OpenCharts/studio.html?chart=mixed-stacked-line) | `region`, `2023`, `2024` |
| [Cycle Plot](https://hamza928505.github.io/OpenCharts/studio.html?chart=cycle-plot) | `month`, `2023`, `2024`, `2025` |
| [Dot Plot](https://hamza928505.github.io/OpenCharts/studio.html?chart=dot-plot) | `role`, `Berlin`, `London` |
| [Line — Custom Engine](https://hamza928505.github.io/OpenCharts/studio.html?chart=engine-line) | `region`, `2023`, `2024` |
| [Area — Custom Engine](https://hamza928505.github.io/OpenCharts/studio.html?chart=engine-area) | `region`, `2023`, `2024` |
| [Bar — Custom Engine](https://hamza928505.github.io/OpenCharts/studio.html?chart=engine-bar) | `region`, `2023`, `2024` |

---

## items

One row per item: a name and the number beside it. What that number means differs by chart — the columns below say which.

An example, as [Waterfall](https://hamza928505.github.io/OpenCharts/studio.html?chart=bar-waterfall) opens:

```
step,change
FY2023,0
New sales,2.1
Churn,-0.5
FY2024,0
```

**21 charts read this layout:**

| Chart | Columns it expects |
|---|---|
| [Waterfall](https://hamza928505.github.io/OpenCharts/studio.html?chart=bar-waterfall) | `step`, `change` |
| [Lollipop](https://hamza928505.github.io/OpenCharts/studio.html?chart=bar-lollipop) | `category`, `value` |
| [Waffle](https://hamza928505.github.io/OpenCharts/studio.html?chart=waffle) | `browser`, `share` |
| [Word Cloud](https://hamza928505.github.io/OpenCharts/studio.html?chart=word-cloud) | `term`, `count` |
| [Dot Matrix](https://hamza928505.github.io/OpenCharts/studio.html?chart=dot-matrix) | `category`, `value` |
| [Tally Chart](https://hamza928505.github.io/OpenCharts/studio.html?chart=tally-chart) | `category`, `value` |
| [Circle Pack](https://hamza928505.github.io/OpenCharts/studio.html?chart=bubble-pack) | `name`, `value` |
| [Proportional Area](https://hamza928505.github.io/OpenCharts/studio.html?chart=proportional-area) | `scope`, `value` |
| [Nested Proportional Area](https://hamza928505.github.io/OpenCharts/studio.html?chart=nested-area) | `source`, `value` |
| [Venn Diagram](https://hamza928505.github.io/OpenCharts/studio.html?chart=venn) | `set`, `size` |
| [Funnel](https://hamza928505.github.io/OpenCharts/studio.html?chart=funnel) | `stage`, `count` |
| [Marimekko](https://hamza928505.github.io/OpenCharts/studio.html?chart=marimekko) | `segment`, `share` |
| [Pareto Chart](https://hamza928505.github.io/OpenCharts/studio.html?chart=pareto) | `cause`, `count` |
| [Bar with Error Bars](https://hamza928505.github.io/OpenCharts/studio.html?chart=error-bars) | `group`, `mean`, `error` |
| [Quadrant Chart](https://hamza928505.github.io/OpenCharts/studio.html?chart=quadrant-chart) | `item`, `x`, `y` |
| [Timeline](https://hamza928505.github.io/OpenCharts/studio.html?chart=timeline) | `event`, `start`, `end`, `lane` |
| [Tile Grid Map](https://hamza928505.github.io/OpenCharts/studio.html?chart=tile-map) | `code`, `value`, `row`, `col` |
| [Bullet Chart](https://hamza928505.github.io/OpenCharts/studio.html?chart=bullet-chart) | `measure`, `actual`, `target`, `max` |
| [Radial Bar](https://hamza928505.github.io/OpenCharts/studio.html?chart=radial-bar) | `device`, `value` |
| [Pictogram (Isotype)](https://hamza928505.github.io/OpenCharts/studio.html?chart=pictogram) | `mode`, `percent` |
| [Pie / Doughnut — Custom Engine](https://hamza928505.github.io/OpenCharts/studio.html?chart=engine-pie) | `category`, `value` |

---

## labelValue

A label and a single value per row. The narrowest layout there is.

An example, as [Confidence Band](https://hamza928505.github.io/OpenCharts/studio.html?chart=area-band) opens:

```
day,mean
Day 1,18
Day 2,19
Day 3,21
Day 4,22
```

**17 charts read this layout:**

| Chart | Columns it expects |
|---|---|
| [Confidence Band](https://hamza928505.github.io/OpenCharts/studio.html?chart=area-band) | `day`, `mean` |
| [Fan Chart](https://hamza928505.github.io/OpenCharts/studio.html?chart=fan-chart) | `year`, `value` |
| [Spiral Plot](https://hamza928505.github.io/OpenCharts/studio.html?chart=spiral-plot) | `period`, `value` |
| [Surplus / Deficit Line](https://hamza928505.github.io/OpenCharts/studio.html?chart=surplus-deficit-line) | `month`, `value` |
| [Horizontal Bar](https://hamza928505.github.io/OpenCharts/studio.html?chart=bar-horizontal) | `category`, `value` |
| [Diverging Bar](https://hamza928505.github.io/OpenCharts/studio.html?chart=bar-diverging) | `category`, `value` |
| [Pie](https://hamza928505.github.io/OpenCharts/studio.html?chart=pie) | `category`, `value` |
| [Doughnut](https://hamza928505.github.io/OpenCharts/studio.html?chart=doughnut) | `category`, `value` |
| [Gauge](https://hamza928505.github.io/OpenCharts/studio.html?chart=doughnut-gauge) | `label`, `value` |
| [Polar Area](https://hamza928505.github.io/OpenCharts/studio.html?chart=polar-area) | `category`, `value` |
| [Nightingale Rose](https://hamza928505.github.io/OpenCharts/studio.html?chart=nightingale-rose) | `category`, `value` |
| [Scatter](https://hamza928505.github.io/OpenCharts/studio.html?chart=scatter-basic) | `x`, `y` |
| [Hexagonal Binning](https://hamza928505.github.io/OpenCharts/studio.html?chart=hexbin) | `x`, `y` |
| [2D Density Contour](https://hamza928505.github.io/OpenCharts/studio.html?chart=density-contour) | `x`, `y` |
| [Radial Histogram](https://hamza928505.github.io/OpenCharts/studio.html?chart=radial-histogram) | `direction`, `count` |
| [Radial Column](https://hamza928505.github.io/OpenCharts/studio.html?chart=radial-column) | `direction`, `speed` |
| [Calendar Heatmap](https://hamza928505.github.io/OpenCharts/studio.html?chart=calendar-heatmap) | `date`, `count` |

---

## observations

Raw measurements, one per row, as a group name and a value — or one column per group. Repeated group names are the point: they are what gives the chart a distribution.

An example, as [Histogram](https://hamza928505.github.io/OpenCharts/studio.html?chart=histogram) opens:

```
group,value
Control,52
Control,48
Control,61
Treatment,64
Treatment,71
Treatment,58
```

**9 charts read this layout:**

| Chart | Columns it expects |
|---|---|
| [Histogram](https://hamza928505.github.io/OpenCharts/studio.html?chart=histogram) | `group`, `value` |
| [Box Plot](https://hamza928505.github.io/OpenCharts/studio.html?chart=box-plot) | `group`, `value` |
| [Violin](https://hamza928505.github.io/OpenCharts/studio.html?chart=violin) | `group`, `value` |
| [Density Plot](https://hamza928505.github.io/OpenCharts/studio.html?chart=density-plot) | `group`, `value` |
| [Ridgeline Plot](https://hamza928505.github.io/OpenCharts/studio.html?chart=ridgeline) | `group`, `value` |
| [Cumulative Curve (ECDF)](https://hamza928505.github.io/OpenCharts/studio.html?chart=ecdf) | `group`, `value` |
| [Beeswarm](https://hamza928505.github.io/OpenCharts/studio.html?chart=beeswarm) | `group`, `value` |
| [Barcode Plot](https://hamza928505.github.io/OpenCharts/studio.html?chart=barcode-plot) | `group`, `value` |
| [Stem & Leaf Plot](https://hamza928505.github.io/OpenCharts/studio.html?chart=stem-leaf) | `group`, `value` |

---

## pairs

A fixed set of columns per row, usually a label and two values set against each other.

An example, as [Spine Chart](https://hamza928505.github.io/OpenCharts/studio.html?chart=spine-chart) opens:

```
band,Desktop,Mobile
Under 25,34,66
25-34,48,52
```

**6 charts read this layout:**

| Chart | Columns it expects |
|---|---|
| [Spine Chart](https://hamza928505.github.io/OpenCharts/studio.html?chart=spine-chart) | `band`, `Desktop`, `Mobile` |
| [Floating Bar (Gantt)](https://hamza928505.github.io/OpenCharts/studio.html?chart=bar-floating) | `task`, `start`, `end` |
| [Butterfly (Population Pyramid)](https://hamza928505.github.io/OpenCharts/studio.html?chart=bar-butterfly) | `band`, `Male`, `Female` |
| [Slope Chart](https://hamza928505.github.io/OpenCharts/studio.html?chart=slope-chart) | `label`, `2015`, `2025` |
| [Dumbbell](https://hamza928505.github.io/OpenCharts/studio.html?chart=dumbbell) | `label`, `2015`, `2025` |
| [Span Chart](https://hamza928505.github.io/OpenCharts/studio.html?chart=span-chart) | `city`, `min`, `max` |

---

## ohlc

Open, high, low and close, in that order. A leading date column is ignored, so it is safe to keep one.

An example, as [Candlestick](https://hamza928505.github.io/OpenCharts/studio.html?chart=candlestick) opens:

```
open,high,low,close
148.2,151.0,147.1,150.4
150.4,152.8,149.9,151.2
151.2,151.9,148.0,148.6
```

**5 charts read this layout:**

| Chart | Columns it expects |
|---|---|
| [Candlestick](https://hamza928505.github.io/OpenCharts/studio.html?chart=candlestick) | `open`, `high`, `low`, `close` |
| [OHLC Bar](https://hamza928505.github.io/OpenCharts/studio.html?chart=ohlc) | `open`, `high`, `low`, `close` |
| [Renko](https://hamza928505.github.io/OpenCharts/studio.html?chart=renko) | `open`, `high`, `low`, `close` |
| [Point & Figure](https://hamza928505.github.io/OpenCharts/studio.html?chart=point-figure) | `open`, `high`, `low`, `close` |
| [Kagi](https://hamza928505.github.io/OpenCharts/studio.html?chart=kagi) | `open`, `high`, `low`, `close` |

---

## tree

A hierarchy: one level per column, a `Parent > Child` path in a single cell, or both in the same table.

An example, as [Treemap](https://hamza928505.github.io/OpenCharts/studio.html?chart=treemap) opens:

```
path,value
Women > Dresses > Silk,180
Women > Tops > Tees,75
Men > Shirts > Oxford,95
```

**5 charts read this layout:**

| Chart | Columns it expects |
|---|---|
| [Treemap](https://hamza928505.github.io/OpenCharts/studio.html?chart=treemap) | `path`, `value` |
| [Sunburst](https://hamza928505.github.io/OpenCharts/studio.html?chart=sunburst) | `path`, `value` |
| [Icicle](https://hamza928505.github.io/OpenCharts/studio.html?chart=icicle) | `path`, `value` |
| [Dendrogram](https://hamza928505.github.io/OpenCharts/studio.html?chart=dendrogram) | `path`, `value` |
| [Radial Dendrogram](https://hamza928505.github.io/OpenCharts/studio.html?chart=dendrogram-radial) | `path`, `value` |

---

## edges

A source and a target, and nothing else. The nodes are whatever names appear.

An example, as [Network Graph](https://hamza928505.github.io/OpenCharts/studio.html?chart=network) opens:

```
source,target
Web,Gateway
Mobile,Gateway
Gateway,API
API,Postgres
```

**4 charts read this layout:**

| Chart | Columns it expects |
|---|---|
| [Network Graph](https://hamza928505.github.io/OpenCharts/studio.html?chart=network) | `source`, `target` |
| [Arc Diagram](https://hamza928505.github.io/OpenCharts/studio.html?chart=arc-diagram) | `source`, `target` |
| [Adjacency Matrix](https://hamza928505.github.io/OpenCharts/studio.html?chart=adjacency-matrix) | `source`, `target` |
| [Non-ribbon Chord](https://hamza928505.github.io/OpenCharts/studio.html?chart=chord-nonribbon) | `source`, `target` |

---

## places

A place and where it sits: a name, a longitude, a latitude and a value. Longitude first — swapping the pair puts every mark in the sea.

An example, as [Voronoi Diagram](https://hamza928505.github.io/OpenCharts/studio.html?chart=voronoi) opens:

```
name,x,y
Depot N,22,18
Depot E,78,26
Depot S,62,82
```

**4 charts read this layout:**

| Chart | Columns it expects |
|---|---|
| [Voronoi Diagram](https://hamza928505.github.io/OpenCharts/studio.html?chart=voronoi) | `name`, `x`, `y` |
| [City Map](https://hamza928505.github.io/OpenCharts/studio.html?chart=city-map) | `city`, `lon`, `lat`, `value` |
| [Proportional Symbol Map](https://hamza928505.github.io/OpenCharts/studio.html?chart=proportional-symbol-map) | `name`, `lon`, `lat`, `value` |
| [Flow Map](https://hamza928505.github.io/OpenCharts/studio.html?chart=flow-map) | `name`, `lon`, `lat`, `value` |

---

## regions

A country name and its value. Spell countries out in full.

An example, as [Choropleth Map](https://hamza928505.github.io/OpenCharts/studio.html?chart=choropleth) opens:

```
country,value
France,64
Germany,71
Spain,52
Italy,58
```

**4 charts read this layout:**

| Chart | Columns it expects |
|---|---|
| [Choropleth Map](https://hamza928505.github.io/OpenCharts/studio.html?chart=choropleth) | `country`, `value` |
| [Globe](https://hamza928505.github.io/OpenCharts/studio.html?chart=globe) | `country`, `value` |
| [Dot Density Map](https://hamza928505.github.io/OpenCharts/studio.html?chart=dot-density-map) | `country`, `value` |
| [Cartogram (Non-contiguous)](https://hamza928505.github.io/OpenCharts/studio.html?chart=cartogram) | `country`, `value` |

---

## rowSeries

The transpose: each *row* is one series and every column after the name is a point along it. Sparklines, horizon bands and Likert scales are written this way, and choosing the wrong one of these two silently transposes the chart.

An example, as [Horizon Chart](https://hamza928505.github.io/OpenCharts/studio.html?chart=horizon-chart) opens:

```
metric,t1,t2,t3,t4,t5
CPU,0.2,0.5,-0.3,0.8,0.1
Memory,0.4,0.2,0.6,-0.1,0.3
```

**4 charts read this layout:**

| Chart | Columns it expects |
|---|---|
| [Horizon Chart](https://hamza928505.github.io/OpenCharts/studio.html?chart=horizon-chart) | `metric`, `t1`, `t2`, `t3`, `t4`, `t5` |
| [Sparkline](https://hamza928505.github.io/OpenCharts/studio.html?chart=sparkline) | `metric`, `Jan`, `Feb`, `Mar`, `Apr`, `May` |
| [Diverging Stacked Bar (Likert)](https://hamza928505.github.io/OpenCharts/studio.html?chart=bar-diverging-stacked) | `question`, `Strongly disagree`, `Disagree`, `Neutral`, `Agree`, `Strongly agree` |
| [Parallel Coordinates](https://hamza928505.github.io/OpenCharts/studio.html?chart=parallel-coords) | `item`, `Price`, `Rating`, `Reviews` |

---

## xyGroups

A group name and an x/y position per row — or just x and y where there is one group.

An example, as [Scatter — Clusters](https://hamza928505.github.io/OpenCharts/studio.html?chart=scatter-clusters) opens:

```
group,x,y
High value,75,82
High value,80,78
Regular,45,48
Regular,50,42
```

**4 charts read this layout:**

| Chart | Columns it expects |
|---|---|
| [Scatter — Clusters](https://hamza928505.github.io/OpenCharts/studio.html?chart=scatter-clusters) | `group`, `x`, `y` |
| [Bubble](https://hamza928505.github.io/OpenCharts/studio.html?chart=bubble) | `group`, `x`, `y` |
| [Connected Scatter](https://hamza928505.github.io/OpenCharts/studio.html?chart=connected-scatter) | `group`, `x`, `y` |
| [Scatter — Custom Engine](https://hamza928505.github.io/OpenCharts/studio.html?chart=engine-scatter) | `group`, `x`, `y` |

---

## links

A row is a whole path, not one hop. `Ad, Visit, Checkout, 320` is 320 flowing Ad → Visit *and* Visit → Checkout. A hop appearing in two paths is summed into one ribbon.

An example, as [Sankey](https://hamza928505.github.io/OpenCharts/studio.html?chart=sankey) opens:

```
from,to,value
Organic,Visit,4200
Paid,Visit,2800
Visit,Checkout,3800
Visit,Bounce,6500
```

**3 charts read this layout:**

| Chart | Columns it expects |
|---|---|
| [Sankey](https://hamza928505.github.io/OpenCharts/studio.html?chart=sankey) | `from`, `to`, `value` |
| [Chord Diagram](https://hamza928505.github.io/OpenCharts/studio.html?chart=chord) | `from`, `to`, `value` |
| [Alluvial Diagram](https://hamza928505.github.io/OpenCharts/studio.html?chart=alluvial) | `from`, `to`, `value` |

---

## matrix

A grid: the first column labels the row, every column after it is one cell.

An example, as [Heatmap](https://hamza928505.github.io/OpenCharts/studio.html?chart=heatmap) opens:

```
day,0,1,2,3
Mon,4,8,12,6
Tue,3,9,14,7
```

**2 charts read this layout:**

| Chart | Columns it expects |
|---|---|
| [Heatmap](https://hamza928505.github.io/OpenCharts/studio.html?chart=heatmap) | `day`, `0`, `1`, `2`, `3` |
| [Time Table](https://hamza928505.github.io/OpenCharts/studio.html?chart=time-table) | `room`, `09`, `10`, `11`, `12` |

---

## dimensions

One column per dimension, named by its heading, then the count. The headings are part of the data here.

An example, as [Parallel Sets](https://hamza928505.github.io/OpenCharts/studio.html?chart=parallel-sets) opens:

```
Channel,Device,Outcome,value
Organic,Desktop,Purchase,320
Organic,Mobile,Bounce,480
Paid,Mobile,Purchase,180
Email,Desktop,Purchase,160
```

**1 chart reads this layout:**

| Chart | Columns it expects |
|---|---|
| [Parallel Sets](https://hamza928505.github.io/OpenCharts/studio.html?chart=parallel-sets) | `Channel`, `Device`, `Outcome`, `value` |

---

*Generated from the registry by `tools/build-wiki.mjs`. Do not edit by hand — regenerate.*
