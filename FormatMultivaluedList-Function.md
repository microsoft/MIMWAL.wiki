### Syntax

`List<string> FormatMultivaluedList(format:string, value1:List<string>[, value2:List<string>,.... )`


### Description

Formats the multivalued list as per the specified format string.


### Remarks

If any input parameter is null, an exception is thrown. If more than one value lists are supplied, all must be of the same length.


### Supported Version

2.16.0130.0 and later


### Examples

`/FormatMultivaluedString("/Person[Email='{0}']", [//WorkflowData/Emails])`


