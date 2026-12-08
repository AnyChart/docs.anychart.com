# DOM Access and CSS Classes

## Overview

Every visual component of a chart, from the chart itself to its series, title, legend, axes, grids and labels, gives access to its DOM element and accepts CSS class names, so the style sheet of a page can address it.

## DOM Elements

To get the DOM element of a component, use its {api:anychart.core.VisualBase#getDomElement}getDomElement(){api} method.
The element is the root SVG group (`g`) of the component, and you can style or query it directly:

```
var seriesElement = series1.getDomElement();
seriesElement.style.animation = "pulse 1.5s ease-in-out infinite";
```

The method returns `null` until the chart is drawn on the page and after the chart is disposed.
A redraw keeps the element and the styles set on it.

In the sample below, the first series pulses with a CSS animation defined in the style sheet of the page:

{sample}CMN\_DOM\_Access\_01{sample}

## CSS Classes

To add a CSS class to a component, use its {api:anychart.core.VisualBase#addClass}addClass(){api} method; to remove it, use {api:anychart.core.VisualBase#removeClass}removeClass(){api}.
Both methods accept several class names separated by spaces.

```
series2.addClass("dimmed");
series2.removeClass("dimmed");
```

A class added before the chart is drawn is applied when the chart is drawn; on a drawn chart, the class is added or removed at once, with no redraw.
The component takes the CSS rules the page defines for the class.

In the sample below, the second series is given a class that the style sheet of the page makes semi-transparent, and a checkbox adds and removes it:

{sample}CMN\_DOM\_Access\_02{sample}
