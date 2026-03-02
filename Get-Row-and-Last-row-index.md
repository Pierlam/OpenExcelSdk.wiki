# Get a row

It's possible to get a row by index from a sheet.
If the row is wrong or if there is no row, the function return null.

```
// get the row at index 1, the first one
ExcelRow excelRow = proc.GetRowAt(excelSheet, 1);
if (!res)
	Console.WriteLine("ERROR, unable to read the row");
```

# Get the last row index

A very interesting function to scan all rows of a sheet one by one.
The first row can be found at the index 0.

```
// get the index of the last row containing cells
int lastRowIdx = proc.GetLastRowIndex(excelSheet);
Console.WriteLine("last row idx: " + lastRowIdx);

// scan each row
for(int i=0; i<lastRowIdx; i++)
{ 
  // get the current row
  ExcelRow excelRow = = proc.GetRowAt(excelSheet, i);

  // do something with cells in the row
}

```


 