# DOM Access and CSS Classes

## Overview

A chart, its title, its legend and its series give access to their DOM elements.
They also accept CSS class names, so the style sheet of a page can address them.
By default, the elements of a chart have no class attribute.

## DOM Elements

To get the DOM element of a chart, use the {api:anychart.charts.Cartesian#getDomElement}getDomElement(){api} method.
The title, the legend and the series have the same method.
The element is the root SVG group (`g`) of the component, and you can style or query it directly:

```
var seriesElement = series1.getDomElement();
seriesElement.style.filter = "drop-shadow(4px 4px 3px rgba(0, 0, 0, 0.5))";
```

The method returns `null` until the chart is drawn on the page and after the chart is disposed.
After a redraw, it returns the same element, so the styles set on it remain.

In the sample below, the DOM element of the first series is given a shadow:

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

A class added before the chart is drawn is applied when the chart is drawn.
On a chart that is already drawn, the class is added or removed at once, with no redraw.
The component takes the CSS rules the page defines for the class.

In the sample below, the second series is given a class that the style sheet of the page makes semi-transparent, and a checkbox adds and removes it:

{sample}CMN\_DOM\_Access\_02{sample}
