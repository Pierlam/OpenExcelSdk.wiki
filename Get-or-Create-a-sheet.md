# Get a sheet in an excel file

After creating or opening an excel file, the next action is to get a sheet. There are 3 ways to get a sheet.

```
//-case1: get the first sheet of the excel file
ExcelSheet excelSheet= proc.GetFirstSheet(excelFile);

//-case 2: Get a sheet at an index, starting from 0
ExcelSheet excelSheet= proc.GetSheetAt(excelFile, 0);

//-case 3: Get a sheet by the name
ExcelSheet excelSheet = proc.GetSheetByName(excelFile, "Sheet1");
```


# Create a new sheet in an excel file

In an excel file, create a new sheet, it will added after the last existing sheet.

```
ExcelSheet excelSheet = proc.CreateSheet(excelFile, "mysheet");
```
