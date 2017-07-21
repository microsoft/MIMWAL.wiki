### Syntax

`DateTime? DateTimeFromString(string:dateTime [, culture:cultureName])`


### Description

Converts the specified string representation an equivalent UTC datetime.


### Remarks

If the first input parameter (dateTime) is null, the function returns a null value.
If the second input parameter (cultureName) is null, the `invariant` culture is assumed.


### Supported Version

2.17.0721.0 and later


### Examples

`DateTimeFromString("7/21/2017")`

`DateTimeFromString("21/7/2017", "en-GB")`

`DateTimeFromString("2017-07-20 4:00 PM -8")`


