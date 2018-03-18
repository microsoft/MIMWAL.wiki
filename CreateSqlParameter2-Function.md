### Syntax

`DbParameter CreateSqlParameter2(sqlConnectionStringConfigKey:string, parameterName:string, parameterDirection:string, parameterType:string [, parameterSize:integer, parameterValue:object])`


### Description

Creates a `SqlParameter` or `OdbcParameter` or `DbParameter` object. While this function provides more control over defining a `SqlParameter`, the [CreateSqlParameter][CreateSqlParameterFunction] function is expected to be sufficient for most typical need of creating an "Input" parameter.


### Remarks

To use this function, first define a [Connection String](https://msdn.microsoft.com/en-us/library/ms254494%28v=vs.110%29.aspx) in the FIMService application config file (Microsoft.ResourceManagement.Service.exe.config) and restart the FIMService. Only Native SQL Server and ODBC .Net Framework data providers are supported. An example of Native SQL Server and ODBC connection strings is listed below: 

```xml
<configuration>
   <connectionStrings>
    <add name="AuxDB" connectionString="Data Source=IDSYS.CONTOSO.COM;Initial Catalog=FIMAuxiliaryDB;Integrated Security=SSPI;" providerName="System.Data.SqlClient" />

    <add name="AuxDB_ODBC" connectionString="DRIVER={SQL Server Native Client 11.0};SERVER=IDSYS.CONTOSO.COM;DATABASE=FIMAuxiliaryDB;Trusted_Connection=Yes;APP=MIMWAL;" providerName="System.Data.Odbc" />
  </connectionStrings>
</configuration>
```
If the connection strings contain SQL User's password, it is highly recommended that you do not leave them unencrypted. The connection strings section can be encrypted using the helper script `EncryptConnectionString.ps1` included in the project source code.

The parameter names must start with an "@".

Possible values for the parameter direction are "Input", "Output", "InputOutput" and "ReturnValue".

Possible values for the parameter type are "Int", "NVarChar", "Bit" or any other [SqlDBType](https://msdn.microsoft.com/en-us/library/system.data.sqldbtype(v=vs.110).aspx) or [OdbcType](https://msdn.microsoft.com/en-us/library/system.data.odbc.odbctype(v=vs.110).aspx) or [DbType](https://msdn.microsoft.com/en-us/library/system.data.dbtype%28v=vs.110%29.aspx) enumeration values. Check [Configuring Parameters and Parameter Data Types](https://msdn.microsoft.com/en-us/library/yy6y35y8(v=vs.110).aspx) for a comparison of DbType, SqlDBType and OdbcType

Use [CreateSqlParameter][CreateSqlParameterFunction] or [CreateSqlParameter2][CreateSqlParameter2Function] function to create parameters for the [ExecuteSqlScalar][ExecuteSqlScalarFunction] and [ExecuteSqlNonQuery][ExecuteSqlNonQueryFunction] functions.

### Supported Version

2.17.0414.0

### Examples

`CreateSqlParameter2("AuxDB","@AccountName", "Output", "NVarChar", 20)`

`CreateSqlParameter2("AuxDB","@EmployeeID", "Output", "Int")`


[CreateSqlParameterFunction]: https://github.com/Microsoft/MIMWAL/wiki/CreateSqlParameter-Function
[CreateSqlParameter2Function]: https://github.com/Microsoft/MIMWAL/wiki/CreateSqlParameter2-Function
[ExecuteSqlScalarFunction]: https://github.com/Microsoft/MIMWAL/wiki/ExecuteSqlScalar-Function
[ExecuteSqlNonQueryFunction]: https://github.com/Microsoft/MIMWAL/wiki/ExecuteSqlNonQuery-Function