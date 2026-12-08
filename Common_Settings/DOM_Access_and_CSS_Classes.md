# DOM Access and CSS Classes

## Overview

A chart, its title, its legend and its series give access to their DOM elements.
They also accept CSS class names, so the style sheet of a page can address them.

## DOM Elements

To get the DOM element of a chart, use the {api:anychart.charts.Cartesian#getDomElement}getDomElement(){api} method.
The title, the legend and the series have the same method.
The element is the root SVG group (`g`) of the component, and you can style or query it directly:

```
chart.getDomElement().style.cursor = "crosshair";
chart.title().getDomElement().style.transform = "skewX(-12deg)";
series1.getDomElement().style.animation = "pulse 1.5s ease-in-out infinite";
legendElement.style.opacity = "0.4";
```

The method returns `null` until the chart is drawn on the page and after the chart is disposed.
A redraw keeps the element and the styles set on it.

In the sample below, the chart gets a crosshair cursor, the title is slanted, the first series pulses with a CSS animation defined in the style sheet of the page, and the legend is dimmed until the pointer is over it:

{sample}CMN\_DOM\_Access\_01{sample}

## CSS Classes

To add a CSS class to a chart, use the {api:anychart.charts.Cartesian#addClass}addClass(){api} method.
To remove it, use the {api:anychart.charts.Cartesian#removeClass}removeClass(){api} method.
The title, the legend and the series have the same methods.
Both methods accept several class names separated by spaces.

```
series2.addClass("dimmed");
series2.removeClass("dimmed");
```

A class added before the chart is drawn is applied when the chart is drawn; on a drawn chart, the class is added or removed at once, with no redraw.
The component takes the CSS rules the page defines for the class.

In the sample below, the second series is given a class that the style sheet of the page makes semi-transparent, and a checkbox adds and removes it:

{sample}CMN\_DOM\_Access\_02{sample}
