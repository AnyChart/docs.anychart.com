# Performance Boost

## Overview

A chart with a large data set has two ways to stay fast:

* **Decimation** draws fewer points: the data stays as it is, and the chart selects a subset of points that keeps the shape of the series.
* **Boost** draws the points differently: instead of one SVG element per point, a series is drawn on a single Canvas or WebGL layer.

A series drawn in boost mode is not decimated. The settings of both are available on the chart and on individual series; a value set on a series overrides the value of the chart.

## Decimation

A series with more points than {api:anychart.charts.Cartesian#maxPointsRendered}maxPointsRendered(){api} is thinned to that number of points. The default is 1500; `0` turns decimation off:

```
// draw at most 2000 points per series
chart.maxPointsRendered(2000);
```

The {api:anychart.charts.Cartesian#decimationAlgorithm}decimationAlgorithm(){api} method chooses how the points are selected:

* `"auto"` (default) - `"min-max"` for series that mark each point separately, `"lttb"` for continuous series such as line, area and spline
* `"lttb"` - keeps the points that shape the curve
* `"min-max"` - keeps the lowest and the highest point of each bucket, so spikes are kept
* `"m4"` - keeps the first, the last, the lowest and the highest point of each bucket
* `"minmax-lttb"` - selects the extremes of the buckets first, then thins them with `"lttb"`
* a function `function(rows, maxPoints, context)` - your own selection; it receives the rows of the series, the limit and an object with the `xField`, `yField`, `yNames` and `series` fields, and returns the rows to draw

Series with a high and a low value, such as OHLC, candlestick and range series, keep the highest high and the lowest low of each bucket with every algorithm. Stacked series, bubble series, heat maps, series drawn in boost mode and series grouped by time are not decimated.

In the sample below, 20000 points are drawn as 2000:

```
chart.maxPointsRendered(2000);
chart.decimationAlgorithm("lttb");
```

{sample}CS\_Boost\_01{sample}

### Time Grouping

A series on a date-time X scale can be drawn with one point per time interval. To enable it, use the {api:anychart.charts.Cartesian#dateTimeGrouping}dateTimeGrouping(){api} method; the interval follows the plot width and the visible range, so zooming changes it. With `true`, a value is averaged, open and close take the first and the last value, high and low take the highest and the lowest value; to combine the values in another way, pass `"sum"`, `"first"`, `"last"`, `"min"`, `"max"` or `"average"`, or a function that returns the row of an interval. By default, the grouping is disabled. The grouping turns off automatic boost for the series, and `boostEnabled(true)` turns off the grouping.

In the sample below, a line of points one minute apart is drawn with one point per time interval:

```
chart.xScale("date-time");
chart.dateTimeGrouping(true);
```

{sample}CS\_Boost\_03{sample}

## Boost

To draw a series in boost mode, call {api:anychart.charts.Cartesian#boostEnabled}boostEnabled(){api} with `true`; `false` keeps it in SVG.

Without this call, boost mode switches on by itself for a line, column, bar or marker series that has more points than {api:anychart.charts.Cartesian#boostThreshold}boostThreshold(){api} sets (5000 by default) and is the only series on its plot. Series of other types are drawn in boost mode only when you enable it.

```
// always boost, regardless of point count
chart.boostEnabled(true);

// engage boost above 10000 points instead of the default 5000
chart.boostThreshold(10000);
```

A chart with many series can switch to boost mode by their number: {api:anychart.charts.Cartesian#boostSeriesThreshold}boostSeriesThreshold(){api} sets the number of line, column, bar and marker series at which they are all drawn in boost mode, whatever their point count. By default, the value is `0`, and the rule is off.

Boost cannot draw a stack of stick or lollipop series, a stacked 3D series, a stacked series of a Polar or Radar chart, or a chart in a browser without Canvas; such a series is drawn in SVG, and `boostEnabled(true)` on it logs a warning.

In boost mode:

* the series are drawn on one Canvas layer, which takes the place of the series in the chart: above the grid, under the axes and their labels;
* point labels and point markers are not drawn on the layer, and settings given to individual points in the data and hatch fills are not applied;
* axes, titles, legends and the other elements of the chart stay SVG;
* an ordinal X scale has at most 10 automatic ticks, unless its ticks are set with `maxCount()`, `interval()` or `set()`.

In the sample below, 40000 markers are drawn on a single Canvas layer:

```
chart.boostEnabled(true);
```

{sample}CS\_Boost\_02{sample}

## Chart Types

The settings above are available on every chart with X and Y scales: [Cartesian](../Basic_Charts/Overview) charts, [Cartesian 3D](../Basic_Charts/3D/Overview), [Scatter](../Basic_Charts/Scatter_Plot/Overview), [Radar](../Basic_Charts/Radar_Plot/Overview), [Polar](../Basic_Charts/Polar_Plot/Overview), [Heat Map](../Basic_Charts/Heat_Map_Chart), [Mekko](../Basic_Charts/Marimekko_Chart/Mekko_Chart), [Waterfall](../Basic_Charts/Waterfall_Chart) and [Stream Graph](../Basic_Charts/Stream_Graph). Charts that stack their series by nature, such as Waterfall and Stream Graph, are drawn in boost mode only with `boostEnabled(true)`.

On a [Stock](../Stock_Charts/Overview) chart, {api:anychart.charts.Stock#boostEnabled}boostEnabled(){api} is available on the chart, on a plot and on a series, each level overriding the one above; a stock chart does not switch to boost mode by itself. `maxPointsRendered()` and `decimationAlgorithm()` set on a stock series thin its points after [data grouping](../Stock_Charts/Data_Grouping).

[Maps](../Maps/Quick_Start) draw their marker, bubble, choropleth and connector series in boost mode with {api:anychart.charts.Map#boostEnabled}boostEnabled(true){api} on the map or on a series. [Gantt](../Gantt_Chart/Overview) counts visible rows instead of points, with a threshold of 500. [Timeline](../Basic_Charts/Timeline_Chart) and the charts without scales, such as Pie, Treemap, Sankey or Network Graph, have `boostEnabled()` only, disabled by default.

## Canvas and WebGL Modules

The Canvas part of boost is the module file `anychart-boost-canvas.min.js`. A chart loads it by itself from the folder of the other modules the first time it needs boost; until then, the chart is drawn in SVG, and it is redrawn in boost mode when the module arrives. To draw in boost mode from the first frame, add the module with a script tag after the main file, or load it before the chart is drawn:

```
anychart.loadModule("boost-canvas").then(function () {
  chart.draw();
});
```

For the heaviest data sets there is a WebGL renderer, the module `anychart-boost-webgl.min.js`; when it is loaded, boost draws on a WebGL layer instead of Canvas. Add it with a script tag like any other [module](../Quick_Start/Modules#boost_webgl_renderer), or load it on demand:

```
// returns a promise; boost falls back to Canvas until it resolves
anychart.loadModule("boost-webgl").then(function () {
  chart.boostEnabled(true);
  chart.draw();
});
```

As a rule of thumb: up to a few thousand points, plain SVG; when every point of a large series must be drawn, boost; when the shape matters more than the individual points, decimation; for the heaviest data sets and dashboards with many large charts, WebGL.

## Drawing in Portions

To draw a large series over several animation frames instead of one long task, set the point count above which a series is drawn in portions with the {api:anychart.charts.Cartesian#progressiveThreshold}progressiveThreshold(){api} method:

```
chart.progressiveThreshold(10000);
```

By default, the option is not set and `draw()` draws every series before it returns. With the option set, `0` draws every series in portions, a series in boost mode or thinned by decimation is drawn in one pass, the `chartDraw` event is dispatched once after the last portion, and `toSvg()`, `saveAs*()` and `print()` draw the remaining portions inside the call.

## Batched Redraw

A drawn chart redraws itself after every change. To redraw it once after a block of changes, call the {api:anychart.charts.Cartesian#coalesceRedraw}coalesceRedraw(){api} method with `true`:

```
chart.coalesceRedraw(true);
// the three changes below redraw the chart once
chart.title("Sales");
chart.xAxis().title("Month");
chart.yAxis().title("Revenue");
```

The redraw happens at the end of the current synchronous block; until then, the page shows the chart as it was. The methods that read the drawn chart, such as `toSvg()`, `saveAsPng()`, `print()` and `getPixelBounds()`, run the pending redraw first, and {api:anychart.charts.Cartesian#flushRedraw}flushRedraw(){api} runs it at once. The method is available on charts of every type, including stock charts, maps and Gantt charts; the data sheet does not take it.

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
<td>{api:anychart.charts.Cartesian#dateTimeGrouping}dateTimeGrouping(){api}</td>
<td>undefined</td>
<td>Points are not grouped by time interval</td>
</tr>
<tr>
<td>{api:anychart.charts.Cartesian#progressiveThreshold}progressiveThreshold(){api}</td>
<td>not set</td>
<td>Every series is drawn in one pass</td>
</tr>
<tr>
<td>{api:anychart.charts.Cartesian#coalesceRedraw}coalesceRedraw(){api}</td>
<td>false</td>
<td>The chart redraws after every change</td>
</tr>
</tbody>
</table>
