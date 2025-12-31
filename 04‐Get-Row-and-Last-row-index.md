# Get a row

It's possible to get a row by index from a sheet.

```
// get the row at index 0, the first one
res = proc.GetRowAt(excelSheet, 0, out ExcelRow row, out error);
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
  proc.GetRowAt(excelSheet, 0, out ExcelRow row, out error);

  // do something with cells in the row
}

```


 