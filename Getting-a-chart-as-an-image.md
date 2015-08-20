You can use the $lava->Ready event in combination with google's getChartURI() method, to retrieve the imgae URI of the chart.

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
    function getImage (event, chart) {
        console.log(chart.getImageURI());
    }
</script>
```