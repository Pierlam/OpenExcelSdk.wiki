# Set Cell value currency - accounting

Same as in Excel, you can set a currency value with specifing these information:

-The value

-The format: Currency, Accounting, CurrencyRedNegative, CurrencyRedNegativeNoSign, CurrencyLeftSpace

-The name: Euro, UsDollar, BritishPound, ... and more ...

-The number of displayed decimal


Example:

```
// -62,00 €
proc.SetCellValueCurrency(excelSheet, "B6", -62, CurrencyFormat.CurrencyRedNegative, CurrencyName.Euro, 2);
```
