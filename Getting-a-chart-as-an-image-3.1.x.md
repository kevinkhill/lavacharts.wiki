You can use the new `png` option when building your chart. Just include the `png => true` option as such:
```
$lava->LineChart('MyChart', $myDataTable, [
    'png' => true
]);
```

### Note
Not all charts support PNG output, so a browse through the chart classes, [such as AreaChart](https://github.com/kevinkhill/lavacharts/blob/3.1/src/Charts/AreaChart.php) will show if they `use \Khill\Lavacharts\Support\Traits\PngRenderableTrait`

## Disclaimer
This does not actually create a PNG and output it to the page. This is just a convenience option to not have to [setup a callback and retrieve the base64 manually](https://github.com/kevinkhill/lavacharts/wiki/Getting-a-chart-as-an-image-3.0.x). 