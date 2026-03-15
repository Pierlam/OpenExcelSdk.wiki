# Copy Cell Value to another Excel file

You can copy a cell a source Excel file to another file.
The format of the value will be copied too: date, currency, ... 

```
string filename ="CopyCellValue.xlsx";
ExcelFile excelFile = proc.OpenExcelFile(filename);
ExcelSheet excelSheet = proc.GetSheetAt(excelFile, 0);

string filenameDest = "CopyCellValueDest.xlsx";
ExcelFile excelFileDest = proc.OpenExcelFile(filenameDest);
ExcelSheet excelSheetDest = proc.GetSheetAt(excelFileDest, 0);

ExcelCell cell;
ExcelCellValue excelCellValue;

//--A2 -> B2: text, target cell is empty
res = proc.CopyCellValue(excelSheet, "A2", excelSheetDest, "B2");
```
