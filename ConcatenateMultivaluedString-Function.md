### Syntax

`string ConcatenateMultivaluedString(values:List<string>, delimiter:string)`


### Description

Concatenates the values in a multi-valued string.


### Remarks

The first input parameter can be a list of strings or a single string. If the second input parameter (delimiter) is null, an exception is thrown.


### Supported Version

1.0.0.0 and later


### Examples

`ConcatenateMultivaluedString([//Target/ExplicitMember/Email],";")`


