A few users have ran into this problem in the past, so it seemed like a good piece of info to have in the wiki.

When a chart is in a tab, that is not visible, it will no be rendered to the incorrect size. Setting a static width is bad for responsive design, so [vietmh](https://github.com/vietmh) and I came up with this simple solution. It is [bootstrap specific](https://github.com/kevinkhill/lavacharts/issues/97#issuecomment-353390902), but also a proof of concept.

It's as simple as hooking to the tab shown even, and redrawing the chart.
```
$('a[data-toggle="tab"]').on('shown.bs.tab', function (e) {
  if (e.target.id === "chartA") {
    lava.getChart('chartA-title', function (chart) {
      chart.redraw();
    });
  }
});
```