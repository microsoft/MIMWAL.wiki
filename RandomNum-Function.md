### Syntax

`int RandomNum(start:int, end:int)`


### Description

Returns a random number within the specified interval. The random number returned is greater than or equal to **start** and _less_ than **end**. This behaviour is same as the .Net [Random.Next()](https://msdn.microsoft.com/en-us/library/2dx6wyd4(v=vs.90).aspx) method, but not same as the FIM [RandomNum](https://technet.microsoft.com/en-us/library/ff800820(v=ws.10).aspx) function which can return the **end** number.

### Remarks

If any input parameter is null, an exception is thrown.


### Supported Version

1.0.0.0 and later


### Examples

`RandomNum(300,400)`


