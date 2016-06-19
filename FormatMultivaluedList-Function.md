### Syntax

`List<string> FormatMultivaluedList(format:string, values:List<string>)`


### Description

Formats the multivalued list as per the specified format string.


### Remarks

If any input parameter is null, an exception is thrown.


### Supported Version

2.16.0130.0 and later


### Examples

`/FormatMultivaluedString("/Person[Email='{0}']", [//WorkflowData/Emails])`


