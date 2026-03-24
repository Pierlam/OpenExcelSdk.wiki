# Get a row 

It's possible to get a row by index from a sheet.
If the row is wrong or if there is no row, the function return null.

```
// get the row at index 1, the first one
ExcelRow excelRow = proc.GetRowAt(excelSheet, 1);
if (excelRow==null)
	Console.WriteLine("No row at index 1");
```

# Get the last row index

A very interesting function to scan all rows of a sheet one by one.
The first row can be found at the index 1.

```
// get the index of the last row containing cells
int lastRowIdx = proc.GetLastRowIndex(excelSheet);
Console.WriteLine("last row idx: " + lastRowIdx);

// scan each row
for(int i=1; i =< lastRowIdx; i++)
{ 
  // get the current row
  ExcelRow excelRow = proc.GetRowAt(excelSheet, i);

  // get cells from the row and do somethings

}

```

# Get cells of a row

There are 2 ways to get/read cells from a row, by row index or by ExcelRow object.

```
// get cells of the row #1 by row index
List<ExcelCell> listCells= proc.GetRowCells(excelSheet, 1);
```

```
// get cells of the row #1 by excelRow object
ExcelRow excelRow= proc.GetRowAt(excelSheet, 1);
List<ExcelCell> listCells= proc.GetRowCells(excelSheet, excelRow);
```

# Get cells count of a row

It's possible to get only the count of cells of a row.

```
// get count of cells of the row #1
int count = proc.GetRowCellsCount(excelSheet, 1);
```



 