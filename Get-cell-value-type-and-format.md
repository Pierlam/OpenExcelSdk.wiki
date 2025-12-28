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

There is one important function to get in one call, the value, the type, and the data format from a cell.

There are 3 versions of this function, depending on the way to find the cell.

```
//1- get the type, the format and the value
proc.GetCellTypeAndValue(excelSheet, "A2, out ExcelCellValueMulti excelCellValueMulti, out error);

//2- get the type, the format and the value
proc.GetCellTypeAndValue(excelSheet, 1, 2, out ExcelCellValueMulti excelCellValueMulti, out error);

//3- get the type, the format and the value
proc.GetCellTypeAndValue(excelSheet, excelCell, out ExcelCellValueMulti excelCellValueMulti, out error);

```
## Get the type

These functions returns the object ExcelCellValueMulti  which contains the type, the value and the data format.

General cases:

```
if(cellValueMulti.CellType == ExcelCellType.String) -> do something
if(cellValueMulti.CellType == ExcelCellType.Integer) -> do something
if(cellValueMulti.CellType == ExcelCellType.Double) -> do something
if(cellValueMulti.CellType == ExcelCellType.DateOnly) -> do something
if(cellValueMulti.CellType == ExcelCellType.DateTime) -> do something
if(cellValueMulti.CellType == ExcelCellType.TimeOnly) -> do something
```

Error case:
It was not possible to get the information from the cell.

```
if(cellValueMulti.CellType == ExcelCellType.Error) -> do something
```

Sepcific case:
It was not possible to get the type of the cell.
It happends when the cell value is empty.

```
if(cellValueMulti.CellType == ExcelCellType.Undefined) -> do something
```

Cell value is empty:

In Excel it's possible to have a cell set to a type, having colors, borders, ..
but without any value. The cell is empty (or is blank).


```
if(cellValueMulti.IsEmpty) -> do something
```

In this case, in some situation, the type can be Undefined as explained just above.

## Get the value

According to the type you can get the value.


```
if(cellValueMulti.CellType == ExcelCellType.String) 
{ 
  Console.WriteLine("value is a string: "+ cellValueMulti.StringValue);
}

if(cellValueMulti.CellType == ExcelCellType.Integer) 
{ 
  Console.WriteLine("value is an integer: "+ cellValueMulti.IntegerValue);
}

if(cellValueMulti.CellType == ExcelCellType.Double) 
{ 
  Console.WriteLine("value is a double: "+ cellValueMulti.DoubleValue);
}

if(cellValueMulti.CellType == ExcelCellType.DateOnly) 
{ 
  Console.WriteLine("value is a DateOnly: "+ cellValueMulti.DateOnlyValue);
}

if(cellValueMulti.CellType == ExcelCellType.DateTime) 
{ 
  Console.WriteLine("value is a DateTime: "+ cellValueMulti.DateTimeValue);
}

if(cellValueMulti.CellType == ExcelCellType.TimeOnly) 
{ 
  Console.WriteLine("value is a TimeOnly: "+ cellValueMulti.TimeOnlyValue);
}
```


## Get the data format

For some kind of Number (integer and double), all date and also currency, a data format is set.

```
string format= cellValueMulti.GetFormat();
```

If there is no format defined for the value of the cell, it will return null.


