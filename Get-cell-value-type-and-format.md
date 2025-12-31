# Get a cell from a sheet

There are 2 methods to get a cell from a sheet; by address name e.g. "A2" or by col and row index. 

```
// 1-By address name: get cell at B7
ExcelCell excelCell= proc.GetCellAt(excelSheet, "B7");

// 2-By col and row index: get cell at B7: row: B/2, col:7
ExcelCell excelCell= proc.GetCellAt(excelSheet, 2, 7);
```

If the cell doesn't exists, excelCell is null.

And it's not an error, The function, will return true.

The function will return an error only if an internal problem occurs to get the cell.


# Create a cell in a sheet

This method below create a new cell in a sheet at the defined column and row.

```
// create a cell at B2 position 
ExcelCell excelCell = proc.CreateCell(excelSheet, "B2");
```

If the cell already exists, return it.


# Get the type, the value and the data format from a cell

There is one important function to get in one call, the value, the type, and the data format from a cell.

There are 3 versions of this function, depending on the way to find the cell.

```
//1- get the type and the value, by cell reference 
ExcelCellValue excelCellValue= proc.GetCellValue(excelSheet, "A2);

//2- get the type, the format and the value, by column and row indexes
ExcelCellValue excelCellValue= proc.GetCellValue(excelSheet, 1, 2);

//3- get the type, the format and the value, by cell object
ExcelCell excelCell= proc.GetCellAt(excelSheet, 2, 7);
ExcelCellValue excelCellValue= proc.GetCellValue(excelSheet, excelCell);

```
## Get the type

These functions returns the object ExcelCellValue  which contains the type, the value and the data format.

General cases:

```
if(cellValue.CellType == ExcelCellType.String) -> do something
if(cellValue.CellType == ExcelCellType.Integer) -> do something
if(cellValue.CellType == ExcelCellType.Double) -> do something
if(cellValue.CellType == ExcelCellType.DateOnly) -> do something
if(cellValue.CellType == ExcelCellType.DateTime) -> do something
if(cellValue.CellType == ExcelCellType.TimeOnly) -> do something
```

Error case:
It was not possible to get the information from the cell.

```
if(cellValue.CellType == ExcelCellType.Error) -> do something
```

Sepcific case:
It was not possible to get the type of the cell.
It happends when the cell value is empty.

```
if(cellValue.CellType == ExcelCellType.Undefined) -> do something
```

Cell value is empty:

In Excel it's possible to have a cell set to a type, having colors, borders, ..
but without any value. The cell is empty (or is blank).


```
if(cellValue.IsEmpty) -> do something
```

In this case, in some situation, the type can be Undefined as explained just above.

## Get the value

According to the type you can get the value.


```
if(cellValue.CellType == ExcelCellType.String) 
{ 
  Console.WriteLine("value is a string: "+ cellValue.StringValue);
}

if(cellValue.CellType == ExcelCellType.Integer) 
{ 
  Console.WriteLine("value is an integer: "+ cellValue.IntegerValue);
}

if(cellValueMulti.CellType == ExcelCellType.Double) 
{ 
  Console.WriteLine("value is a double: "+ cellValueMulti.DoubleValue);
}

if(cellValue.CellType == ExcelCellType.DateOnly) 
{ 
  Console.WriteLine("value is a DateOnly: "+ cellValue.DateOnlyValue);
}

if(cellValue.CellType == ExcelCellType.DateTime) 
{ 
  Console.WriteLine("value is a DateTime: "+ cellValue.DateTimeValue);
}

if(cellValue.CellType == ExcelCellType.TimeOnly) 
{ 
  Console.WriteLine("value is a TimeOnly: "+ cellValue.TimeOnlyValue);
}
```


## Get the number format

For some kind of Number (integer and double), all date and also currency, a number format is set.

```
int format= cellValue.NumberFormatId;

string format= cellValue.NumberFormat;
```

If there is no format defined for the value of the cell, it will return null.


