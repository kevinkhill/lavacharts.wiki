# Important Changes

## DataTables
DataTables are now assigned in the constructor, after the title:
```
   $data = Lava::DataTable();

   Lava::LineChart('MyChart', $data)->setOptions([]);
```