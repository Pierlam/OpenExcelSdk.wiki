There are There ways to scan cells of a datatable, row by row.

## 1. Scan only existing rows and cells
Based on OpenXML SDK, this is the default way to scan cells of a datatable, row by row. Only existing rows and cells are scanned.

```
// get the index of the last row containing cells
int lastRowIdx = proc.GetLastRowIndex(excelSheet);

for (int r = 1; r <= lastRowIdx; r++)
{
    // get the row by index, if the row doesn't exists, row is null, it's not an error
    ExcelRow excelRow = proc.GetRowAtIndex(excelSheet, r);

    // get cells of the row
    List<ExcelCell> listCells = proc.GetRowCells(excelSheet, excelRow);

    // scan each cell of the row
    foreach (ExcelCell cell in listCells) 
    {
            Console.WriteLine($"Cell addr: {cell.Cell.CellReference} has a value");
    }
}
```

## 2. Scan all rows but only existing cells
Here is the way to scan all rows of a datatable, even empty rows, but only existing cells are scanned.

```
int lastRowAddr = proc.GetLastRowAddress(excelSheet);

//--scan each existing row
for (int r = 1; r <= lastRowAddr; r++)
{
    // get cells of the row
    List<ExcelCell> listCells = proc.GetRowCellsAtAddress(excelSheet, r);

    // scan each cell of the row
    foreach (ExcelCell cell in listCells)
    {
        Console.WriteLine($"Cell addr: {cell.Cell.CellReference}");
    }
}
```

## 3. Scan all rows and all cells

Here is the way to scan all rows of a datatable, even empty rows, and also all cells of each row, even empty cells.

```
int lastRowAddr = proc.GetLastRowAddress(excelSheet);

//--scan each existing row
for (int r = 1; r <= lastRowAddr; r++)
{
    int lastColAddr = proc.GetLastColAddress(excelSheet, r);

    for(int c = 1; c <= lastColAddr; c++)
    {
        ExcelCell cell = proc.GetCellAt(excelSheet, c, r);
        if (cell == null)
        {
            Console.WriteLine($"Cell addr: Col:{c}, Row{r}: cell is empty");
        }
        else
        {
            Console.WriteLine($"Cell addr: {cell.Cell.CellReference}: Cell has a value");
        }
    }
}
```