# Install the library into your solution

In Visual Studio, install the nuget:

https://www.nuget.org/packages/OpenExcelSdk

## Use the functions of the library

In each source code you use the library, add this line:

```
using OpenExcelSdk;
```

This the only one using to add to your code.

# The main class to use

The main class to use is named ExcelProcessor.
Create an instance and start use it.

```
ExcelError error;
ExcelProcessor proc = new ExcelProcessor();
```

Then you can use all functions available in this object.

# next, open or create an excel file

Using the ExcelProcessor object you have created, next action is to create an excel file:

```
// example: open an existing file
ExcelFile excelFile = proc.OpenExcelFile("mydata.xlsx");
```

[More details> Create or open an excel file](https://github.com/Pierlam/OpenExcelSdk/wiki/Create,-Open-an-excel-file)




