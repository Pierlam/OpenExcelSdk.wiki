# Get a sheet in an excel file

After creating or opening an excel file, the next action is to get a sheet. There are 3 ways to get a sheet.

```
//-case1: get the first sheet of the excel file
proc.GetFirstSheet(excelFile, out ExcelSheet excelSheet, out error);

//-case 2: Get a sheet at an index, starting from 0
proc.GetSheetAt(excelFile, 0, out ExcelSheet excelSheet, out error);

//-case 3: Get a sheet by the name
proc.GetSheetByName(excelFile, "Sheet1", out ExcelSheet excelSheet, out error);
```


# Create a new sheet in an excel file

In an excel file, create a new sheet, it will added after the las sheet.

```
res = proc.CreateSheet(excelFile, "mysheet", out ExcelSheet excelSheet, out error);
```
