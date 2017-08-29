You can use the new `png` option when building your chart. Just include the `png => true` option as such:
```
$lava->LineChart('MyChart', $myDataTable, [
    'png' => true
]);
```

### Note
Not all charts support PNG output, so a browse through the chart classes, [such as AreaCharts](https://github.com/kevinkhill/lavacharts/blob/3.1/src/Charts/AreaChart.php) will show if they `use \Khill\Lavacharts\Support\Traits\PngRenderableTrait`