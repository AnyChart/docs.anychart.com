# Performance Boost

## Overview

Large datasets make a chart slow in two different ways, and AnyChart answers each with its own mechanism.

**Decimation** reduces how many points are *drawn*. The data stays intact - the chart selects a representative subset and renders that, so an 80,000-point line still looks like the same line but costs a fraction of the DOM.

**Boost** changes *how* points are drawn. Instead of one SVG element per point, the series is rasterized onto a single Canvas (or WebGL) layer, which removes the per-element cost entirely.

The two are configured separately, but they are not independent at runtime: as soon as boost engages for a series, decimation is skipped for it, because boost is meant to render every point cheaply and there would be nothing to gain. The two never combine. Whether the Canvas renderer has a way to draw the series shape at all is part of that same decision and is made before either mechanism runs, so a series boost turns down keeps its decimation - see [When Boost is Skipped](#when_boost_is_skipped).

Both are controlled by four settings, available on the chart and on individual series:

* {api:anychart.charts.Cartesian#maxPointsRendered}maxPointsRendered(){api}
* {api:anychart.charts.Cartesian#decimationAlgorithm}decimationAlgorithm(){api}
* {api:anychart.charts.Cartesian#boostThreshold}boostThreshold(){api}
* {api:anychart.charts.Cartesian#boostEnabled}boostEnabled(){api}

## Supported Chart Types

The settings are defined on the chart base that owns orthogonal scales, so they are available on:

* all Cartesian charts - line, area, column, bar, spline, step line, marker and the rest
* [Cartesian 3D](../Basic_Charts/3D/Overview), [Heat Map](../Basic_Charts/Heat_Map_Chart), [Pareto](../Basic_Charts/Pareto_Chart), [Waterfall](../Basic_Charts/Waterfall_Chart), [Mekko](../Basic_Charts/Marimekko_Chart/Mekko_Chart) and [Stream Graph](../Basic_Charts/Stream_Graph), which are built on the same base
* [Scatter](../Basic_Charts/Scatter_Plot/Overview), [Radar](../Basic_Charts/Radar_Plot/Overview) and [Polar](../Basic_Charts/Polar_Plot/Overview)

Decimation gives up on stacked series, and three of those chart types stack by default:

* [Waterfall](../Basic_Charts/Waterfall_Chart) and [Stream Graph](../Basic_Charts/Stream_Graph) always stack, so their series are never decimated. They are drawn in boost mode only with `boostEnabled(true)`.
* [Mekko](../Basic_Charts/Marimekko_Chart/Mekko_Chart), Mosaic and Barmekko stack through their theme. They are drawn in boost mode only with `boostEnabled(true)`, and decimation applies only if you turn stacking off with `chart.yScale().stackMode("none")`.

[Cartesian 3D](../Basic_Charts/3D/Overview) column, bar, area and line series are drawn in boost mode only with {api:anychart.charts.Cartesian3d#boostEnabled}boostEnabled(true){api}. A stacked 3D series is always drawn in SVG. Decimation applies to the series that are not stacked.

On [Stock](../Stock_Charts/Overview), {api:anychart.charts.Stock#boostEnabled}boostEnabled(){api}, {api:anychart.charts.Stock#boostThreshold}boostThreshold(){api} and {api:anychart.charts.Stock#boostSeriesThreshold}boostSeriesThreshold(){api} are available on the chart and on each plot:

* {api:anychart.charts.Stock#boostEnabled}boostEnabled(true){api} on the chart draws the series of every plot in boost mode, and {api:anychart.core.stock.Plot#boostEnabled}boostEnabled(true){api} on a plot does it for that plot only.
* A value set on a series overrides the value of its plot, and the value of a plot overrides the value of the chart.
* A stock chart does not switch boost on by itself: the point count and series count rules apply only after you set a boost option.

On a stock series, `maxPointsRendered()` and `decimationAlgorithm()` set on the series thin the drawn points after [data grouping](../Stock_Charts/Data_Grouping). Without them, stock series are not decimated.

[Timeline](../Basic_Charts/Timeline_Chart) has its own {api:anychart.charts.Timeline#boostEnabled}boostEnabled(){api}, and its moment and range series take `boostEnabled()` as well. They are drawn in boost mode only with `boostEnabled(true)`: no point count switches them on.

[Gantt](../Gantt_Chart/Overview) has its own {api:anychart.charts.Gantt#boostEnabled}boostEnabled(){api} and {api:anychart.charts.Gantt#boostThreshold}boostThreshold(){api} with different meaning: they count visible rows rather than data points, and the threshold defaults to 500.

[Maps](../Maps/Quick_Start) have their own {api:anychart.charts.Map#boostEnabled}boostEnabled(){api}: with `true` on the map or on a single series, marker, bubble, choropleth and connector series are drawn in boost mode. A value set on a series overrides the value of the map. A map series is not switched to boost mode by its point count.

Many charts without orthogonal scales have only `boostEnabled()`, which is disabled by default: [Pie](../Basic_Charts/Pie_Chart), [Funnel](../Basic_Charts/Funnel_Chart), [Pyramid](../Basic_Charts/Pyramid_Chart), [Treemap](../Basic_Charts/Treemap_Chart), [Sunburst](../Basic_Charts/Sunburst_Chart), [Circle Packing](../Basic_Charts/Circle_Packing_Chart), [Word Tree](../Basic_Charts/Word_Tree), [Waffle](../Basic_Charts/Waffle_Chart), [Sankey](../Basic_Charts/Sankey_Diagram), [Arc Diagram](../Basic_Charts/Arc_Diagram), [Dependency Wheel](../Basic_Charts/Dependency_Wheel), [Network Graph](../Basic_Charts/Network_Graph), [PERT](../PERT_Chart/Overview) and [Org Chart](../Basic_Charts/Org_Chart). Decimation and the thresholds do not apply to them. Gauges and similar types have none of these methods.

## Decimation

Decimation runs when a series has more points than {api:anychart.charts.Cartesian#maxPointsRendered}maxPointsRendered(){api}, which defaults to 1500.

```
// draw at most 2000 points per series
chart.maxPointsRendered(2000);
```

Setting it to `0` turns decimation off for the chart.

### Algorithms

To choose how points are thinned, use the {api:anychart.charts.Cartesian#decimationAlgorithm}decimationAlgorithm(){api} method. It accepts these values:

* `"auto"` - the default. Picks the algorithm from the series shape: `"min-max"` for discrete series, the ones whose drawer marks each point separately, and `"lttb"` for continuous ones such as line, area and spline.
* `"lttb"` - Largest Triangle Three Buckets. Preserves the visual *shape* of a curve, keeping the points that contribute most to its silhouette. The right choice for line-like series.
* `"min-max"` - keeps the minimum and maximum Y of each bucket. Preserves the *envelope*, so spikes are never lost. The right choice when outliers matter.
* `"m4"` - keeps the first, the last, the lowest and the highest point of every bucket.
* `"minmax-lttb"` - selects the extremes of the buckets first, then thins them out with `"lttb"`.
* a function - your own thinning: `function(rows, maxPoints, context)` receives the rows of the series in drawing order, the limit set by `maxPointsRendered()` and an object with the `xField`, `yField`, `yNames` and `series` fields, and returns the rows to draw. It is called only for a series that has more rows than the limit.

```
chart.maxPointsRendered(2000);
chart.decimationAlgorithm("lttb");
```

Names are accepted in any letter case. A name that is not in the list sets `"auto"` and logs a warning.

Series that have both a high and a low value - OHLC, candlestick, HiLo and range series - keep the highest high and the lowest low of every bucket, whatever algorithm is set. A custom function is not called for them.

This sample feeds 20000 points to a line chart and draws 2000 of them. It also switches boost off, because 20000 points is past the 5000-point boost threshold and a boosted series is never decimated. Switch the algorithm in the code to see the difference between preserving the shape and preserving the envelope:

{sample}CS\_Boost\_01{sample}

### When Decimation is Skipped

Decimation is deliberately not applied when dropping points would change what the chart means:

* **Stacked series** - removing a point from one series would break the stack alignment of the others.
* **Bubble and other size-encoded series** - every point is an independent mark whose size carries data, so subset selection built for line envelopes visibly removes bubbles and shrinks the cloud.
* **Series that boost has engaged for** - boost is supposed to draw all points cheaply, so there is nothing to gain.
* **Series grouped by time** - when [time grouping](#time_grouping) applies to a series, it replaces decimation.
* **Heat map series** - always, whatever boost is doing. Thinning selects points along one ordered axis, and a categorical matrix has no midpoint to collapse neighboring cells into, so both algorithms would delete most of the grid. A heat map is drawn in boost mode only with `boostEnabled(true)`.
* **Series at or below the limit**, and any series when {api:anychart.charts.Cartesian#maxPointsRendered}maxPointsRendered(){api} is `0`.

The boost rule is narrower than it sounds. Boost only engages for a series it can actually draw, and the series shape is settled before the canvas is attached - so a series boost refuses keeps its decimation instead of losing it on the way in. Heat map is the exception, and for the reason above: it is left undecimated either way. Which shapes boost refuses is in [When Boost is Skipped](#when_boost_is_skipped).

### Time Grouping

A series on a date-time X scale can be drawn with one point per time interval instead of every point. To enable it, use the {api:anychart.charts.Cartesian#dateTimeGrouping}dateTimeGrouping(){api} method:

```
chart.xScale("date-time");
chart.dateTimeGrouping(true);
```

The length of the interval depends on the plot width and the visible range of the X scale, so zooming changes it. With `true`, a value is averaged, open and close take the first and the last value, high and low take the highest and the lowest value. To combine the values in another way, pass `"sum"`, `"first"`, `"last"`, `"min"`, `"max"` or `"average"`, or a function that returns the row of an interval.

By default, the grouping is disabled. A series with no more points than the plot can show, and a series on an ordinal or linear X scale, are drawn unchanged. A value set on a series overrides the value of the chart.

A series with `boostEnabled(true)` is drawn with every point and is not grouped. The automatic boost threshold does not switch a grouped series to boost mode.

In the sample below, a line of points one minute apart is drawn with one point per time interval:

{sample}CS\_Boost\_03{sample}

## Boost

Boost rasterizes a series onto a Canvas layer instead of building SVG elements.

By default {api:anychart.charts.Cartesian#boostEnabled}boostEnabled(){api} is `null`, meaning *automatic*: boost engages once a series exceeds {api:anychart.charts.Cartesian#boostThreshold}boostThreshold(){api}, which defaults to 5000 points.

```
// engage boost above 10000 points instead of the default 5000
chart.boostThreshold(10000);
```

Set {api:anychart.charts.Cartesian#boostEnabled}boostEnabled(){api} explicitly to force the decision:

```
// always boost, regardless of point count
chart.boostEnabled(true);

// never boost
chart.boostEnabled(false);
```

### Switching On by Series Count

A chart with many series can switch boost mode on by the number of its series. To set that number, use the {api:anychart.charts.Cartesian#boostSeriesThreshold}boostSeriesThreshold(){api} method:

```
// boost the series once the chart has 20 of them
chart.boostSeriesThreshold(20);
```

When the number of series that can be boosted reaches the value, line, column, bar and marker series are drawn in boost mode, regardless of their point count. Area, stacked and 3D series are not switched to boost mode this way.

By default, the value is `0`, which disables the rule. A series with its own `boostEnabled()` or `boostThreshold()` follows its own value, and `boostThreshold(0)` or `boostEnabled(false)` on the chart disables the rule.

### When Boost is Skipped

These conditions are checked up front, before anything is drawn and before {api:anychart.charts.Cartesian#boostEnabled}boostEnabled(true){api} is honored, so they apply in **every** mode:

* **Stacked series that boost cannot draw as a stack** - for example, stacked line and stick series, every stacked 3D series and every stacked series of a Polar or Radar chart. Stacked column, bar and area series of a Cartesian chart, as well as Mekko and Waterfall series, are drawn in boost mode.
* **A polygon series of a Polar chart and an area series of a Radar chart** when the chart has an inner radius.
* **Environments without Canvas or WebGL.**

An explicit {api:anychart.charts.Cartesian#boostEnabled}boostEnabled(true){api} on such a series draws nothing differently - it prints a console warning naming the series type and leaves the series on the SVG path. The warning is de-duplicated, so redrawing the same chart does not repeat it.

Many series types are drawn in boost mode only with `boostEnabled(true)`: area, range, OHLC, candlestick, box, stick, jump line, lollipop, 3D, stacked, polar column, heat map and timeline series. Automatic mode switches line, column, bar and marker series, and two more conditions apply to it; {api:anychart.charts.Cartesian#boostEnabled}boostEnabled(true){api} bypasses both:

* **The point count is at or below {api:anychart.charts.Cartesian#boostThreshold}boostThreshold(){api}**, or the threshold is `0`.
* **The plot has more than one enabled series**, unless the [series count](#switching_on_by_series_count) is reached. The boost canvas is composited above the SVG stage, so in a multi-series plot it would cover the SVG-rendered siblings and silently change their visible order.

Forcing boost on a multi-series plot is supported, as long as you accept that the boosted series are drawn above their SVG siblings. With `boostEnabled(true)` on several series of one chart, every one of them is drawn.

A series that boost skips draws through SVG and is decimated exactly as it would be with boost off.

### What Boost Draws

In boost mode, the series are drawn on one Canvas layer, or on a WebGL layer when the [WebGL renderer](#webgl_renderer) is loaded. The shapes are the ones the SVG drawing has: columns and bars, markers and bubbles, lines, areas and their bands, OHLC bars and candlesticks, boxes, sticks, lollipops, 3D faces, polar sectors, heat map cells, and timeline moments and ranges. The charts that have only `boostEnabled()` draw their own elements on the layer: slices, tiles, sectors, circles, nodes, links, cards and map regions.

Some parts of a chart stay SVG or are not drawn in boost mode:

* Point labels and point markers are not part of the layer.
* Settings given to individual points in the data are not read, and a hatch fill is not drawn.
* Axes, titles, legends and other chart elements remain SVG.
* The layer lies above the SVG series of the chart.

Series drawn in boost mode are included when the chart is exported to SVG or an image.

When the series of an ordinal X scale are drawn in boost mode, the scale has at most 10 automatic ticks by default. A {api:anychart.scales.OrdinalTicks#maxCount}maxCount(){api} other than `100`, `interval()` and `set()` on the ticks override this.

This sample draws 40000 markers on a single Canvas layer - a marker series is one of the shapes the renderer draws faithfully. Set {api:anychart.charts.Cartesian#boostEnabled}boostEnabled(false){api} in the code to compare: the series falls back to SVG, and decimation - no longer pre-empted by boost - trims it to the default 1500 points:

{sample}CS\_Boost\_02{sample}

## WebGL Renderer

The Canvas part of boost is the separate module file `anychart-boost-canvas.min.js`. The library requests it from the folder of its other files when a chart first needs boost, so a self-hosted copy of the library needs this file in the same folder. The first chart in boost mode on a page is drawn in SVG until the module arrives, then it is drawn again in boost mode. To get boost mode in the first frame, add the module with a script tag after the main file or load it before the chart is drawn:

```
anychart.loadModule("boost-canvas").then(function () {
  chart.draw();
});
```

A WebGL renderer is available as a separate opt-in module for the heaviest datasets, `anychart-boost-webgl.min.js`. Loading it with `loadModule()` loads the Canvas module as well. It can be added with a script tag like any other [module](../Quick_Start/Modules#boost_webgl_renderer), or loaded on demand:

```
// returns a promise; boost falls back to Canvas until it resolves
anychart.loadModule("boost-webgl").then(function () {
  chart.boostEnabled(true);
  chart.draw();
});
```

You can also warm it up ahead of time without waiting on the result:

```
anychart.preload("boost-webgl");
```

When the module is not loaded, boost uses Canvas - nothing breaks and no configuration changes are needed.

## Choosing a Renderer

The table shows how long one chart takes to draw, from `draw()` to the second animation frame after it, in headless Chromium on a desktop machine. The absolute numbers depend on the machine and the browser; what carries over is how each mode grows with the point count. Every mode was set explicitly: SVG is `boostEnabled(false)` with `maxPointsRendered()` equal to the point count, decimated SVG is `boostEnabled(false)` with the default 1500 points, Canvas is `boostEnabled(true)`, WebGL is `boostEnabled(true)` after `anychart.loadModule("boost-webgl")`.

| Series | Points | SVG, all points | SVG, decimated | Canvas | WebGL |
|--------|-------:|----------------:|---------------:|-------:|------:|
| Marker | 10000 | 408 ms | 184 ms | 198 ms | 190 ms |
| Marker | 20000 | 881 ms | 211 ms | 319 ms | 252 ms |
| Marker | 40000 | 1750 ms | 258 ms | 509 ms | 348 ms |
| Line | 10000 | 187 ms | 159 ms | 173 ms | 180 ms |
| Line | 40000 | 470 ms | 223 ms | 301 ms | 320 ms |
| Column | 10000 | 532 ms | 198 ms | 252 ms | 229 ms |
| Column | 20000 | 974 ms | 211 ms | 382 ms | 287 ms |
| Column | 40000 | 1877 ms | 280 ms | 611 ms | 415 ms |

Which mode to use:

* **Up to about 5000 points** - plain SVG. It is the default below the boost threshold, keeps every SVG feature and costs little.
* **When every point must be drawn** - Canvas boost from about 10000 points on markers and columns: 40000 markers draw about 3.5 times faster than in SVG.
* **When the shape matters more than individual points** - decimated SVG: it draws 1500 points whatever the input size, so it stays flat, but it drops points by design (see [Decimation](#decimation)).
* **The heaviest datasets and dashboards with many large charts** - WebGL. It grows the slowest; load the module only where it is needed.

## Chart-Level and Series-Level Settings

All four settings exist on both the chart and the individual series. A series resolves each setting from its own value first, then the chart's, then the built-in default:

```
// chart-wide policy
chart.maxPointsRendered(2000);
chart.boostThreshold(10000);

// this one series keeps every point it has
var detail = chart.line(detailData);
detail.maxPointsRendered(50000);
```

Note that the built-in defaults below are what the engine *behaves* like, not necessarily what the getter returns. On Cartesian charts they come from the theme, so {api:anychart.charts.Cartesian#boostThreshold}chart.boostThreshold(){api} reads back 5000. On Scatter, Radar and Polar they are applied by the series as a fallback, so the getter returns `undefined` until the setting is assigned.

## Drawing in Portions

A chart can draw a large series in portions, one animation frame after another, instead of in one long task. To set the point count above which a series is drawn in portions, use the {api:anychart.charts.Cartesian#progressiveThreshold}progressiveThreshold(){api} method:

```
chart.progressiveThreshold(10000);
```

By default, the option is not set, and `draw()` draws every series before it returns. With the option set:

* A series with more points than the value is drawn in portions; `0` draws every series in portions.
* A series drawn in boost mode or thinned by decimation is drawn in one pass.
* The `chartDraw` event is dispatched once, after the last portion of all series.
* `toSvg()`, `saveAs*()` and `print()` draw the remaining portions inside the call, so the result contains every point.

## Batched Redraw

A drawn chart redraws itself after every change. To redraw it once after a block of changes, use the {api:anychart.charts.Cartesian#coalesceRedraw}coalesceRedraw(){api} method:

```
chart.coalesceRedraw(true);
// the three changes below redraw the chart once
chart.title("Sales");
chart.xAxis().title("Month");
chart.yAxis().title("Revenue");
```

With `true`, the first change to a drawn chart schedules one redraw for the end of the current synchronous block, and later changes in the block add nothing. By default, the option is disabled. The method is available on charts of every type, including stock charts, maps and Gantt charts. The data sheet does not take it.

While the redraw is pending, the chart in the page still shows the state before the block. The methods that read the drawn chart, such as `toSvg()`, `saveAsPng()`, `print()` and `getPixelBounds()`, run the pending redraw first. To redraw at once, call the {api:anychart.charts.Cartesian#flushRedraw}flushRedraw(){api} method.

## Defaults

<table>
<tbody>
<tr>
<th width="220">Name</th>
<th width="120">Default</th>
<th>Description</th>
</tr>
<tr>
<td>{api:anychart.charts.Cartesian#maxPointsRendered}maxPointsRendered(){api}</td>
<td>1500</td>
<td>Decimation starts above this many points per series; 0 disables it</td>
</tr>
<tr>
<td>{api:anychart.charts.Cartesian#decimationAlgorithm}decimationAlgorithm(){api}</td>
<td>"auto"</td>
<td>"min-max" for discrete series, "lttb" for continuous ones</td>
</tr>
<tr>
<td>{api:anychart.charts.Cartesian#boostThreshold}boostThreshold(){api}</td>
<td>5000</td>
<td>Automatic boost starts above this many points per series</td>
</tr>
<tr>
<td>{api:anychart.charts.Cartesian#boostEnabled}boostEnabled(){api}</td>
<td>null</td>
<td>Automatic - decided by {api:anychart.charts.Cartesian#boostThreshold}boostThreshold(){api} and the rules above</td>
</tr>
<tr>
<td>{api:anychart.charts.Cartesian#boostSeriesThreshold}boostSeriesThreshold(){api}</td>
<td>0</td>
<td>Boost by the number of series is disabled</td>
</tr>
<tr>
<td>{api:anychart.charts.Cartesian#progressiveThreshold}progressiveThreshold(){api}</td>
<td>not set</td>
<td>Every series is drawn in one pass</td>
</tr>
</tbody>
</table>
