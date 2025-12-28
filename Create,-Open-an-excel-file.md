# Open an existing excel file

ExcelProcessor is the main object to work with excel content.
Open an Excel is very simple. Call the method Open,  then it will return an ExcelFile object.

```
ExcelError error;
ExcelProcessor proc = new ExcelProcessor();

string filename = "C:\Files\mydata.xlsx";
bool res = proc.Open(filename, out ExcelFile excelFile, out error);
```

If the file does not exists, an error will occured, the method will return false.

# Create an existing excel file

```
res = proc.CreateExcelFile(filename, out ExcelFile excelFile, out error);
```

