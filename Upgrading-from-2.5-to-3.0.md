# Important Changes

## Chart Constructors
In an effort to keep chart creation terse, the chart constructor has been extended. Charts now set the DataTable with the second parameter, and options if needed with the third.  

Old 2.5.x syntax:
```
   $data = Lava::DataTable();

   Lava::LineChart('StockPrices')->datatable($data)->setOptions(array('title'=>'Github Stock Price'));
```

New 3.0.x syntax:
```
   $data = Lava::DataTable();

   Lava::LineChart('StockPrices', $data, ['title'=>'Github Stock Price']);
```
