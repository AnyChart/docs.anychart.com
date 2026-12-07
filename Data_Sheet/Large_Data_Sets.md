{:index 11}
# Large Data Sets

Virtual scrolling is on by default in the grid. Only the rows in the visible part of the grid exist in the page HTML. The grid also keeps a few extra rows above and below them. Those extra rows are called the buffer. So a grid of 5,000 rows keeps only a few dozen row elements, and more if you raise the buffer.

That is why the grid stays fast with a large data set: the first `draw()` of 5,000 rows takes a few tens of milliseconds. It also means your own code finds far fewer rows in the page than the data holds. This article shows how to size the buffer, how to render every row instead, and how to count rows correctly.

## Buffer Size and Full Rendering

To change how virtual scrolling works, call {api:anychart.charts.DataSheet#virtualScroll}virtualScroll(){api}. It returns the controller, which has three settings:

* {api:anychart.core.dataSheet.VirtualScroll#bufferSize}bufferSize(){api} - the number of extra rows kept on each side, 10 by default. A bigger buffer makes fast scrolling smoother and keeps more rows in the page
* {api:anychart.core.dataSheet.VirtualScroll#enabled}enabled(false){api} - renders every row at once. Use it only for small grids, or when you need the whole table in the page for printing or testing
* {api:anychart.core.dataSheet.VirtualScroll#columns}columns(true){api} - keeps in the page only the columns in the horizontal view, the same buffer of columns on each side, the pinned columns and the checkbox column. Use it for grids with many columns. By default, every column is rendered

With `columns(true)`, the columns left out keep their width in the horizontal scroll range and are rendered as you scroll to them. Columns also keep their configured width instead of narrowing when the row overflows. The setting has no effect while header groups are defined.

To show the first rows of a big render at once, use the {api:anychart.charts.DataSheet#progressiveRowThreshold}progressiveRowThreshold(){api} method. When more rows than the threshold are rendered at the same time, the first rows appear immediately and the rest in the following animation frames. The rows counted are the rows of the visible window, or every row when virtual scrolling is disabled. By default, the threshold is `null` and all rows are rendered in a single pass.

To fill the gap while those rows are drawn, use the {api:anychart.charts.DataSheet#skeleton}skeleton(true){api} method. The rows not drawn yet are shown as empty placeholder rows of the row height, about as many as fit the visible height of the grid. They disappear as the real rows are drawn. Without a progressive row threshold, no placeholder rows appear.

The code below builds 5,000 rows and sets the buffer to 25:

```
// build 5,000 rows
var names = ["Laptop", "Chair", "Monitor", "Desk", "Keyboard", "Lamp", "Headset", "Cabinet", "Shelf", "Webcam"];
var categories = ["Tech", "Office", "Storage"];
var rows = [];
for (var i = 1; i <= 5000; i++) {
  rows.push({
    id: i,
    product: names[i % names.length] + " #" + i,
    category: categories[i % categories.length],
    price: 20 + ((i * 37) % 1500),
    stock: (i * 13) % 500
  });
}

// virtual scrolling is on by default: keep 25 extra rows above and below the visible rows
chart.virtualScroll().bufferSize(25);
```

## Container Height

Virtual scrolling needs a container with a real height - see the size rule in [Rules for Every Grid](Overview#rules_for_every_grid).

## Row Counts in the Page

Write your own code for the rows that exist, not for the whole data set. A CSS rule, a `querySelectorAll()` count or a UI test may look for every row. All of them get the wrong result.

The `aria-rowcount` attribute on the grid reports every row the current [filter](Filtering_and_Search) keeps, not the number of rows in the page - see [Accessibility](Accessibility). With no filter that is the whole data set, so for the sample below it reads 5000.

In the sample below, the line above the grid compares the number of rows in the data with the row elements that really exist in the page.

{sample}DS\_Data\_Sheet\_16{sample}
