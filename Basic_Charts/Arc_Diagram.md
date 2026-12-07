{:index 1}
# Arc Diagram

## Overview

An Arc diagram shows connections between items. Each item is a node: a shape on one shared line, the node line. Each link between two nodes is drawn as an arc on one side of the node line.

The height of a link depends on the distance between its two nodes. The thickness of a link shows its weight. The size of a node shows the total flow through it.

An Arc diagram is a compact alternative to the [Network Graph](Network_Graph). Use it when the connections matter more than the overall shape of the network. It is easiest to read when the nodes are in a good order (see [Sorting](#sorting)).

This article shows how to create a basic Arc diagram. It also explains the settings that are special to this type. The table below gives a quick overview of the Arc diagram's features:

<table border="1" class="seriesTABLE">
<tr><td>Modules</td><td>[Core](../Quick_Start/Modules#core) + [Arc Diagram](../Quick_Start/Modules#arc_diagram)</td></tr>
<tr><th colspan=2>API</th></tr>
<tr><td>Class</td><td>{api:anychart.charts.ArcDiagram}anychart.charts.ArcDiagram{api}</td></tr>
<tr><th colspan=2>DATA</th></tr>
<tr><td>Data Fields</td><td>[from, to, weight, group](../Working_with_Data/Overview)</td></tr>
<tr><td>Multiple Series</td><td>N/A</td></tr>
<tr><th colspan=2>OPTIONS</th></tr>
<tr><td>Stacked</td><td>N/A</td></tr>
<tr><td>Vertical</td><td>[layout("vertical")](#layout)</td></tr>
<tr><td>3D</td><td>N/A</td></tr>
<tr><td>Error Bars</td><td>N/A</td></tr>
<tr><th colspan=2>SUPPORTED CHART PLOTS</th></tr>
<tr><td>Polar</td><td>N/A</td></tr>
<tr><td>Radar</td><td>N/A</td></tr>
<tr><td>Scatter</td><td>N/A</td></tr>
<tr><td>Stock</td><td>N/A</td></tr>
<tr><th colspan=2>RELATED TYPES</th></tr>
<tr><td></td><td>[Dependency Wheel](Dependency_Wheel)</td></tr>
<tr><td></td><td>[Sankey Diagram](Sankey_Diagram)</td></tr>
<tr><td></td><td>[Network Graph](Network_Graph)</td></tr>
<tr><th colspan=2>SEE ALSO</th></tr>
<tr><td></td><td>[Chartopedia: Arc Diagram](https://www.anychart.com/chartopedia/chart-types/arc-diagram/)</td></tr>
<tr><td></td><td>[General Settings](General_Settings)</td></tr>
</table>

## Modules

The Arc diagram needs the [Core](../Quick_Start/Modules#core) and [Arc Diagram](../Quick_Start/Modules#arc_diagram) modules:

```
<script src="https://cdn.anychart.com/releases/{{branch-name}}/js/anychart-core.min.js"></script>
```

```
<script src="https://cdn.anychart.com/releases/{{branch-name}}/js/anychart-arc.min.js"></script>
```

Learn more: [Modules](../Quick_Start/Modules).

## Quick Start

To create an Arc diagram, use the {api:anychart#arcDiagram}anychart.arcDiagram(){api} chart constructor. Each data row is a link between two nodes. The nodes are created on their own from the `from` and `to` fields:

```
// create data: requests between the departments of a company
var data = [
  {from: "Sales", to: "Marketing", weight: 9},
  {from: "Sales", to: "Finance", weight: 16},
  {from: "Finance", to: "HR", weight: 5},
  {from: "Support", to: "Sales", weight: 14},
  {from: "Support", to: "Marketing", weight: 6},
  {from: "Marketing", to: "HR", weight: 3}
];

// create an arc diagram and set the data
var chart = anychart.arcDiagram(data);

// set the chart title
chart.title("Arc Diagram: Basic Sample");

// set the container id
chart.container("container");
// initiate drawing the chart
chart.draw();
```

In the sample below, the data rows are drawn as links above the row of department nodes:

{sample}BCT\_Arc\_Diagram\_01{sample}

## General Settings

AnyChart has many settings that work the same way for all chart types. This includes the Arc diagram, for example its legend and interactivity settings.

Read the overview of general settings: [General Settings](General_Settings).

## Special Settings

### Data

Pass data to the {api:anychart#arcDiagram}anychart.arcDiagram(){api} chart constructor or to the {api:anychart.charts.ArcDiagram#data}data(){api} method. Each row describes one link with these data fields:

* `from` — the name of the source node
* `to` — the name of the target node
* `weight` — the weight of the link (sets its thickness)
* `group` — optional; a named group for the link's nodes
* `labelPosition` — optional; the place of the link label (see [Link Labels](#link_labels))

Pass the links as objects, or map the columns of an {api:anychart.data#set}anychart.data.set(){api} with {api:anychart.data.Set#mapAs}mapAs(){api}:

```
// create data: requests between the departments of a company, with a group column
var dataSet = anychart.data.set([
  ["Sales", "Marketing", 9, "Commercial"],
  ["Sales", "Finance", 16, "Corporate"],
  ["Finance", "HR", 5, "Corporate"],
  ["Support", "Sales", 14, "Service"],
  ["Support", "Marketing", 6, "Service"],
  ["Marketing", "HR", 3, "Commercial"]
]);
// map the columns the chart needs: from, to, weight and group
var mapping = dataSet.mapAs({from: 0, to: 1, weight: 2, group: 3});

var chart = anychart.arcDiagram(mapping);
```

In the sample below, the links come from a mapped data set, unlike the [Quick Start](#quick_start) sample, which passes them as objects:

{sample}BCT\_Arc\_Diagram\_02{sample}

### Nodes

A node is a circle on the node line; its size is set in [Node Size](#node_size). The chart creates one node for every distinct name in the `from` and `to` fields of the [data](#data), and the weight of a node is the sum of the weights of its links. Set the nodes with the {api:anychart.charts.ArcDiagram#node}node(){api} method.

A node has three [states](../Common_Settings/Interactivity/States): **normal**, **hovered** when you point at it (its links are highlighted too), and **selected** when you click it. Ctrl/Cmd + click or Shift + click adds a node to the selection, the same click removes it, and a click on the empty area clears the selection. The gestures come from the {api:anychart.charts.ArcDiagram#interactivity}interactivity(){api} settings of the chart (see [General Settings](General_Settings)).

#### Node Size

A node is drawn as a circle whose size follows its weight, so the heaviest node is the largest one. To keep the weighted sizes inside a range, call `minNodeSize()` and `maxNodeSize()`:

```
// keep the weighted sizes between the two bounds
chart.minNodeSize(4);
chart.maxNodeSize(24);
```

By default, the two bounds only limit the weighted sizes: a size that is already inside the range stays as it is. To spread the sizes over the whole range, call {api:anychart.charts.ArcDiagram#scaleNodeSizes}scaleNodeSizes(){api} with `true`. The lightest node is then drawn at the minimum size, the heaviest node at the maximum size, and the other nodes lie between them by weight:

```
// map the node weights into the range between the two bounds
chart.scaleNodeSizes(true);
```

A bound that is not set is 6 pixels for the minimum and 20 pixels for the maximum.

When the row of nodes does not fit the node line, the nodes are drawn smaller to keep the gaps between them (see [Placement](#placement)).

In the sample below, the sliders set the two bounds, and the checkbox switches between spreading the sizes over the range and only limiting them:

{sample}BCT\_Arc\_Diagram\_13{sample}

#### Node Labels

Node [labels](../Common_Settings/Labels) show the node name. Set them with the {api:anychart.core.StateSettings#labels}labels(){api} method of the normal state; the hovered and selected states override the settings you give them and inherit the rest. Pointing at a link highlights the labels of both nodes it connects.

A label acts as its node: pointing at the label or clicking it highlights or selects the node, and the label dims together with its node. To make the labels ignore the pointer, call {api:anychart.core.ui.LabelsFactory#disablePointerEvents}disablePointerEvents(){api} with `true`.

To turn the labels, call {api:anychart.core.ui.LabelsFactory#rotation}rotation(){api} with an angle. Font settings apply per state:

```
// node labels: blue
chart.node().normal().labels().fontColor("#1976d2");

// the label of the node under the pointer, and of a selected node
chart.node().hovered().labels().fontColor("#0b1220");
chart.node().selected().labels().fontColor("#d32f2f");
```

When two labels would collide, the chart moves one of them into a further lane and draws a connector line to its node. To style the connector lines, call {api:anychart.core.ui.LabelsFactory#connectorStroke}connectorStroke(){api}; `"none"` removes them. To cap how many labels the chart places, call `maxCount()`: the heaviest nodes keep theirs. Both settings belong to the layout, so they are set on the labels of the normal state:

```
// cap how many node labels the chart places
chart.node().labels().maxCount(24);
// draw the connector lines in the label color
chart.node().normal().labels().connectorStroke("#1976d2", 1);
```

In the sample below, the node labels and their connector lines are blue; one slider caps how many labels the chart places, the other turns them:

{sample}BCT\_Arc\_Diagram\_03{sample}

#### Node Colors

A node takes its color from the chart [palette](../Appearance_Settings/Palettes). To set your own palette, use the {api:anychart.charts.ArcDiagram#palette}palette(){api} method. To style the states, use the {api:anychart.core.StateSettings#fill}fill(){api} and {api:anychart.core.StateSettings#stroke}stroke(){api} methods:

```
// states of the nodes
chart.node().normal().fill("#5b8ff9");
chart.node().normal().stroke("#ffffff", 1);
chart.node().hovered().stroke("#1b2740", 2);
chart.node().selected().stroke("#0b1220", 3);

// select two nodes in code
chart.select(["Sales", "Finance"]);
```

In the sample below, the nodes are blue with a white outline, and the Sales and Finance nodes are selected from code:

{sample}BCT\_Arc\_Diagram\_04{sample}

#### Node Hatch Fill

To draw a hatch pattern over the nodes, use the {api:anychart.core.StateSettings#hatchFill}hatchFill(){api} method of a node state. With `true`, the nodes take the patterns of the {api:anychart.charts.ArcDiagram#hatchFillPalette}hatchFillPalette(){api} in turn:

```
// hatch the nodes: each node takes the next pattern of the palette
chart.hatchFillPalette(["horizontal", "vertical", "grid", "diagonal-cross", "percent50"]);
chart.node().normal().hatchFill(true);
```

In the sample below, the nodes are drawn larger, and each one carries a pattern of its own:

{sample}BCT\_Arc\_Diagram\_15{sample}

#### Node Tooltip

To set the [tooltip](../Common_Settings/Tooltip) of the nodes, use `node().tooltip()`:

```
// the tooltip of a node: its requests and connections
chart.node().tooltip().titleFormat("Department: {%name}");
chart.node().tooltip().format("Requests: {%weight}\nConnections: {%connections}");
```

In the sample below, hover over a node to see its requests and connections in the tooltip:

{sample}BCT\_Arc\_Diagram\_05{sample}

### Links

A link connects two nodes. Each row of the [data](#data) makes one link, from the `from` node to the `to` node, and the `weight` of the row sets its thickness (see [Link Thickness](#link_thickness)). Set the links with the {api:anychart.charts.ArcDiagram#link}link(){api} method.

A link has the same three states as a [node](#nodes). Selecting a link also highlights its two nodes and fades the other links.

#### Link Thickness

By default, the thickness of a link is proportional to its weight. To set the thickness, use the `thickness()` method of the normal, hovered, or selected state of `link()`. It accepts a number, which gives every link the same thickness, or `null`, which returns to the weight. The hovered and selected states inherit the thickness of the normal state unless you set their own.

To set the thickness from the data, pass a function: it is called for each link and returns the thickness of that link.

```
// the same thickness for every link, thicker under the pointer and when selected
chart.link().normal().thickness(2);
chart.link().hovered().thickness(6);
chart.link().selected().thickness(4);
```

```
// a thickness of its own for every link, from its weight
function thicknessFromWeight() {
  return this.value / 4;
}
```

In the sample below, the radios switch the thickness between a number, the weight, and a function; hover over a link or click it to see the thickness of the hovered and selected states:

{sample}BCT\_Arc\_Diagram\_14{sample}

#### Link Labels

By default, link [labels](../Common_Settings/Labels) are hidden, and the link under the pointer shows its weight in a label. To hide that label too, call `link().hovered().labels().enabled(false)`.

To show the labels of every link, enable the labels of the normal state and set their format:

```
// show the weight of each link
chart.link().normal().labels().enabled(true);
chart.link().normal().labels().format("{%value}");
```

To place the labels along their links, pass one of these values to the {api:anychart.core.ui.LabelsFactory#position}position(){api} method of the labels:

* `"start"` — by the source node
* `"middle"` (default) — at the apex of the arc
* `"end"` — by the target node

```
// place each label by the target node of its link
chart.link().normal().labels().position("end");
```

The hovered and selected states can set a position of their own. The `labelPosition` field of a data row places the label of its link and overrides the labels settings.

A label acts as its link: pointing at the label or clicking it highlights or selects the link, and the label dims together with its link.

In the sample below, each link carries its weight, and the controls move the labels along the links:

{sample}BCT\_Arc\_Diagram\_06{sample}

#### Link Colors

The {api:anychart.charts.ArcDiagram#colorMode}colorMode(){api} method sets the base color of the links:

* `"source"` (default) — a link takes the color of its source (`from`) node
* `"target"` — a link takes the color of its target (`to`) node
* `"gradient"` — the link blends from the source color to the target color. The {api:anychart.charts.ArcDiagram#reverseGradient}reverseGradient(){api} method flips the blend direction

In the gradient mode the nodes take a gradient fill too. The mode can be changed on a chart that is already drawn:

```
// blend each link from the color of its source node to the color of its target node
chart.colorMode("gradient");
```

By default, a link takes the fill its node is painted with, including a color set with `node().fill()`:

```
// paint one node: its links take this color too
chart.node("Sales").normal().fill("#e8684a");
```

To color the links by the palette colors of the nodes instead, call {api:anychart.charts.ArcDiagram#linkColorFromNode}linkColorFromNode(){api} with `false`.

To style the states of the links, use the {api:anychart.core.StateSettings#fill}fill(){api} method. A function receives `sourceColor`, the base color of the link:

```
// link states: a link keeps its own color and only becomes darker
chart.link().hovered().fill(function () {
  return anychart.color.darken(this.sourceColor, 0.2);
});
chart.link().selected().fill(function () {
  return anychart.color.darken(this.sourceColor, 0.4);
});
```

In the sample below, the Sales node is painted, the controls switch the color mode and the source of the link colors; hover over a link or click it to see its state color:

{sample}BCT\_Arc\_Diagram\_07{sample}

#### Link Tooltip

Links have a [tooltip](../Common_Settings/Tooltip) of their own: by default, the title is the two node names and the text is the weight. To set the text, use `link().tooltip()`:

```
// the tooltip of a link: a sentence built from its tokens
chart.link().tooltip().titleFormat("{%from} -> {%to}");
chart.link().tooltip().format("{%value} requests from {%from} to {%to}");
```

In the sample below, the link tooltip puts the weight and the two departments into a sentence:

{sample}BCT\_Arc\_Diagram\_08{sample}

#### Data Volume

When the data holds more links than {api:anychart.charts.ArcDiagram#maxLinksRendered}maxLinksRendered(){api} allows, the chart draws the heaviest ones and leaves the rest out; every node keeps at least one link, and a selected link is never left out. The data and the node weights are untouched.

To read the result back, use {api:anychart.charts.ArcDiagram#isSimplified}isSimplified(){api} and {api:anychart.charts.ArcDiagram#getRenderedLinksCount}getRenderedLinksCount(){api}; pass `0` to draw every link:

```
// draw only the heaviest links
chart.maxLinksRendered(50);
```

In the sample below, the slider sets the limit and the readout shows how many links the chart draws:

{sample}BCT\_Arc\_Diagram\_09{sample}

### Layout

By default, the nodes sit in a row at the bottom of the chart and the links curve upward. To place the nodes in a column with the links curving to the right, pass `"vertical"` to the {api:anychart.charts.ArcDiagram#layout}layout(){api} method.

To flip the links to the other side of the node line, call {api:anychart.charts.ArcDiagram#reverseArcs}reverseArcs(){api} with `true`: the links curve down in the horizontal layout and to the left in the vertical one.

```
// place the nodes in a column; the links curve to the right
chart.layout("vertical");

// apply the chosen layout: the chart redraws itself
function setLayout(layout, reverse) {
  chart.layout(layout);
  chart.reverseArcs(reverse);
}
```

Both methods work on a chart that is already drawn. In the sample below, the controls rotate the layout and flip the links:

{sample}BCT\_Arc\_Diagram\_10{sample}

### Placement

The {api:anychart.charts.ArcDiagram#nodesSpan}nodesSpan(){api} method sets how much of the node line the row of nodes takes: a number is a length in pixels, a string such as `"60%"` is a share of the line (`"85%"` by default). The rest of the line widens the gaps between the nodes.

The {api:anychart.charts.ArcDiagram#nodeSpacing}nodeSpacing(){api} method sets the gap between neighboring nodes: a number or a string such as `"40px"` is a length in pixels, a string such as `"10%"` is a share of the node line (30 pixels by default). When the nodes and the gaps do not fit into the span, every gap stays at the node spacing and the nodes are drawn smaller. A row too dense for that is drawn with narrower gaps and stays inside the chart.

To shrink the gaps together with the nodes instead, call {api:anychart.charts.ArcDiagram#keepNodeSpacing}keepNodeSpacing(){api} with `false`.

The {api:anychart.charts.ArcDiagram#curvature}curvature(){api} method sets the height of the links: values below 1 flatten them, values above 1 make them taller (1 by default).

```
// give the row of nodes most of the node line
chart.nodesSpan("85%");
// set the gap between neighboring nodes as a share of the node line
chart.nodeSpacing("10%");

// set the height of the links and curve them below the node line
chart.curvature(0.8);
chart.reverseArcs(true);

// spread the nodes over more or less of the node line: the chart redraws itself
function changeNodesSpan(value) {
  chart.nodesSpan(value + "%");
  document.getElementById("nodesSpanValue").value = value + "%";
}
```

These methods work on a chart that is already drawn. In the sample below, the sliders set the span, the curvature, and the node spacing, and the checkbox keeps the spacing or lets it shrink; the links stay below the node line:

{sample}BCT\_Arc\_Diagram\_11{sample}

### Sorting

The {api:anychart.charts.ArcDiagram#sortOrder}sortOrder(){api} method arranges the nodes along the node line, from its left end (its top in the vertical [layout](#layout)):

* `"name"` (default) — alphabetically by node name
* `"weight"` — by the total flow through the node, the largest first
* `"group"` — by the `group` field of the [data](#data), in alphabetical order of the group names

Nodes with the same weight, or in the same group, are placed alphabetically by name.

Instead of a string, pass a compare function, as for `Array.sort()`: it receives two node objects with the `id`, `weight`, and `group` fields.

```
// order the nodes by their total flow instead of by name
chart.sortOrder("weight");

// keep the nodes in the order they appear in the data: a comparator
function byDataOrder(node1, node2) {
  return dataOrder[node1.id] - dataOrder[node2.id];
}

// apply the chosen order: the chart redraws itself
function changeSortOrder(value) {
  chart.sortOrder(value == "data" ? byDataOrder : value);
}
```

Every order works on a chart that is already drawn. In the sample below, the controls switch the order; the node colors follow the `group` field:

{sample}BCT\_Arc\_Diagram\_12{sample}

### Events

Nodes and links dispatch point events when you point at them or click them: `pointClick`, `pointDblClick`, `pointMouseDown`, `pointMouseUp`, `pointMouseOver`, `pointMouseOut`, and `pointMouseMove`. To handle an event, add an [event listener](../Common_Settings/Event_Listeners) with the {api:anychart.charts.ArcDiagram#listen}listen(){api} method. The `elementType` field of the event is `"node"` or `"link"`; a node event carries `nodeId`, a link event carries `from`, `to`, and `weight`:

```
// show the clicked node or link
chart.listen("pointClick", function (e) {
  var text = e.elementType == "node" ? e.nodeId : e.from + " -> " + e.to + ": " + e.weight;
  document.getElementById("clickedValue").value = text;
});
```

A label dispatches the events of its node or link. A `pointClick` listener that returns `false` cancels the selection of the clicked node or link.

After a click changes the selection, the chart dispatches `pointsSelect`. To read the selection, use {api:anychart.charts.ArcDiagram#getSelectedPoints}getSelectedPoints(){api}: it returns the selected links as points, and a selected node is represented by its links. The {api:anychart.core.Point#getIndex}getIndex(){api} method of a point returns the index of the link's data row:

```
// list the data rows of the selected links
chart.listen("pointsSelect", function () {
  var points = chart.getSelectedPoints();
  var rows = [];
  for (var i = 0; i < points.length; i++) {
    rows.push(points[i].getIndex());
  }
  document.getElementById("selectedValue").value = rows.length ? rows.join(", ") : "none";
});
```

In the sample below, click a node or a link to see it and the data rows of the selected links above the chart:

{sample}BCT\_Arc\_Diagram\_16{sample}
