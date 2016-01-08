### Syntax

`int? DateTimeToFileTimeUtc(date:DateTime)`


### Description

Converts a date in the Windows file time format.


### Remarks

If the first input parameter (date) is null, the function returns a null value.


### Supported Version

2.15.623.0 and later


### Examples

`DateTimeToFileTimeUTC(DateTimeAdd([//Target/EmployeeEndDate],1))`


