# What is OpenExcelSdk ?

OpenExcelSdk is an open-source backend .NET library to use Excel (xlsx) very easily.

It's written in C#/NET8.

The only dependency is OpenXML SDK, the official Microsoft library to work with Excel files. The last available version 3.3.0 is used.

OpenXML SDK is a big library to manage Excel, Word and Power-Point documents. OpenExcelSdk is focus only on Excel documents.

This Microsoft library is not easy to use, so OpenExcelSdk propose a simple way to use Excel rows and cells values. Main use cases are to get/read or set a type, define a format and set a value into a new cell or an existing one.

OpenExcelSdk is a kind of wrapper around OpenXML SDK library. OpenExcelSdk offers light and basic framework, main classes are : ExcelFile, ExcelSheet, ExcelRow, ExcelCell. OpenXML SDK classes are always available in each of these classes: SpreadsheetDocument, Sheet, WorkbookPart, Sheet, Row, Cell, ...

## Install and configure the library

[This page explains how to install the lib from nuget.](https://github.com/Pierlam/OpenExcelSdk/wiki/Install-and-configure-the-library-OpenExcelSdk)

## Open or Create an Open excel file

[This page explains how to open or create an excel file.](https://github.com/Pierlam/OpenExcelSdk/wiki/Open-or-create-an-excel-file)

## Get or create a sheet

[This page explains how to create or get a sheet in an excel file.](https://github.com/Pierlam/OpenExcelSdk/wiki/Get-or-Create-a-sheet)

## Index vs Address
[This page explains the difference between Index and Address](https://github.com/Pierlam/OpenExcelSdk/wiki/Index-vs-Address)

## Scan cells of a datatable, row by row

[This page explains how to scan cells of a datatable, row by row.](https://github.com/Pierlam/OpenExcelSdk/wiki/Scan-cells-of-a-datatable,-row-by-row)


## Get cell value type and format

[This page explains how to get cell, value type and data format.](https://github.com/Pierlam/OpenExcelSdk/wiki/Get-cell-value-type-and-format)

## Get cell currency

[This page explains how to get cell currency.](https://github.com/Pierlam/OpenExcelSdk/wiki/Get-cell-currency)

## Set a value into a cell

[This page explains how to set a value into a cell.](https://github.com/Pierlam/OpenExcelSdk/wiki/Set-cell-value)

## Copy cell value

[This page explains how to Copy the value of cell to another Exlce file.](https://github.com/Pierlam/OpenExcelSdk/wiki/Copy-Cell-Value)

## Set a value currency into a cell

[This page explains how to set a currency value into a cell.](https://github.com/Pierlam/OpenExcelSdk/wiki/Set-Cell-Value-Currency)

## What is NumberFormat

[This page explains what is Number format.](https://github.com/Pierlam/OpenExcelSdk/wiki/Cell-value-number-format)

## OpenExcelExport tool

[This page talk about the OpenExcelExport tool, useful application to extract main content from an Excel File.](https://github.com/Pierlam/OpenExcelSdk/wiki/OpenExcelExport-tool)

