# Get a cell from a sheet

There are 2 methods to get a cell from a sheet; by address name e.g. "A2" or by col and row index. 

```
// 1-By address name: get cell at B7
proc.GetCellAt(excelSheet, "B7", out ExcelCell excelCell, out error);

// 2-By col and row index: get cell at B7: row: B/2, col:7
proc.GetCellAt(excelSheet, 2, 7, out ExcelCell excelCell, out error);
```

If the cell doesn't exists, excelCell is null.

And it's not an error, The function, will return true.

The function will return an error only if an internal problem occurs to get the cell.


# Create a cell in a sheet

This method below create a new cell in a sheet at the defined column and row.

```
// create a cell at B2 position 
res = proc.CreateCell(excelSheet, 2, 2, out excelCell, out error);
```

If the cell already exists, return it.


# Get the type, the value and the data format from a cell



