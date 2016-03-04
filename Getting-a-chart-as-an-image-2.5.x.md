You can use the $lava->Ready event in combination with google's getChartURI() method, to retrieve the image URI of the chart.

When building your chart, include the Ready event as such (you can change the callback name):
```
$lava = new Khill\Lavacharts\Lavacharts;

$lava->LineChart('MyChart')
     ->datatable($myDataTable)
     ->setOptions([
         'events' => [
             $lava->Ready('getImageCallback')
         ]
     ]);
```

and then include the callback function in your view:
```
<script type="text/javascript">
    function getImageCallback (event, chart) {
        console.log(chart.getImageURI());
        // This will return in the form of "data:image/png;base64,iVBORw0KGgoAAAAUA..."
    }
</script>
```