### Syntax

`SqlParameter CreateSqlParameter2(parameterName:string, parameterValue:object [, parameterDirection:string])`

### Description

Creates a `SqlParameter` object.


### Remarks

The parameter name must start with an "@".

If the optional direction parameter is omitted, the direction is assumed to be "Input". Possible values for the parameter direction are "Input", "Output", "InputOutput" and "ReturnValue".

Use [CreateSqlParameter][CreateSqlParameterFunction] or [CreateSqlParameter2][CreateSqlParameter2Function] function to create parameters for the [ExecuteSqlScalar][ExecuteSqlScalarFunction] and [ExecuteSqlNonQuery][ExecuteSqlNonQueryFunction] functions.

### Supported Version

2.17.xxxx.x (to be supported in a future release)


### Examples

`CreateSqlParameter("@FirstName", [//Target/FirstName])`

`CreateSqlParameter("@UniquenessKey", [//Value])`

[CreateSqlParameterFunction]: https://github.com/Microsoft/MIMWAL/wiki/CreateSqlParameter-Function
[CreateSqlParameter2Function]: https://github.com/Microsoft/MIMWAL/wiki/CreateSqlParameter2-Function
[ExecuteSqlScalarFunction]: https://github.com/Microsoft/MIMWAL/wiki/ExecuteSqlScalar-Function
[ExecuteSqlNonQueryFunction]: https://github.com/Microsoft/MIMWAL/wiki/ExecuteSqlNonQuery-Function