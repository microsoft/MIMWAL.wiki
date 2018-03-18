### Syntax

`Dictionary<string, object> ExecuteSqlNonQuery(sqlConnectionStringConfigKey:string, sqlStatement:string [, parameter1:SqlParameter, parameter2:SqlParameter, ...])`

### Description

Executes a SQL stored procedure or insert, update, delete statements against a SQL Server database or an ODBC data source. Returns a dictionary of output parameter names and their values which can then be read by using [ValueByKey][ValueByKeyFunction] function. The dictionary also contains an  "@RowsAffected" item that stores the value of number of rows affected by the execution of non-query.


### Remarks

To use this function, first define a [Connection String](https://msdn.microsoft.com/en-us/library/ms254494%28v=vs.110%29.aspx) in the FIMService application config file (Microsoft.ResourceManagement.Service.exe.config) and restart the FIMService. Only Native SQL Server and ODBC .Net Framework data providers are supported. An example of Native SQL Server and ODBC connection strings is listed below: 

```xml
<configuration>
   <connectionStrings>
    <add name="AuxDB" connectionString="Data Source=IDSYS.CONTOSO.COM;Initial Catalog=FIMAuxiliaryDB;Integrated Security=SSPI;Application Name=MIMWAL;Connection Timeout=15;" providerName="System.Data.SqlClient" />

    <add name="AuxDB_ODBC" connectionString="DRIVER={SQL Server Native Client 11.0};SERVER=IDSYS.CONTOSO.COM;DATABASE=FIMAuxiliaryDB;Trusted_Connection=Yes;APP=MIMWAL;Connection Timeout=15;" providerName="System.Data.Odbc" />
  </connectionStrings>
</configuration>
```
You can control the connection timeout by specifying it in your connection string. It is 15 sec by default for SQL Server. The command timeout has been coded to default to 30 seconds. Increasing the connection or command timeout values to a much larger value is not recommended.

If the connection strings contain SQL User's password, it is highly recommended that you do not leave them unencrypted. The connection strings section can be encrypted using the helper script `EncryptConnectionString.ps1` included in the project source code.

Please be aware that your workflows may run in parallel, so it will be your responsibility to make sure that the SQL queries you execute don't cause DB locks leading to workflow failures or performance issues.

Use [CreateSqlParameter][CreateSqlParameterFunction] or [CreateSqlParameter2][CreateSqlParameter2Function] function to create parameters for the [ExecuteSqlScalar][ExecuteSqlScalarFunction] and [ExecuteSqlNonQuery][ExecuteSqlNonQueryFunction] functions.

### Supported Version

2.17.0414.0


### Examples

<table>
    <tr>
        <td><b>Activity Display Name</b></td>
        <td colspan="2">Query Location Details</td>
    </tr>
    <tr>
        <td colspan="3"><b>Updates</b></td>
    </tr>
    <tr>
        <td><b>Value Expression</b></td>
        <td><b>Target</b></td>
        <td><b>Allow Null</b></td>
    </tr>
    <tr>
        <td>CreateSqlParameter2("AuxDB", "@LocationID", [//Target/xLocationID])</td>
        <td>$LocationID</td>
        <td></td>
    </tr>
    <tr>
        <td>CreateSqlParameter2("AuxDB", "@LocationOU", "Output", "NVarChar", 1000)</td>
        <td>$LocationOU</td>
        <td></td>
    </tr>
    <tr>
        <td>CreateSqlParameter2("AuxDB", "@HomeMDB", "Output", "NVarChar", 1000)</td>
        <td>$HomeMDB</td>
        <td></td>
    </tr>
    <tr>
        <td>CreateSqlParameter2("AuxDB", "@HomeServer", "Output", "NVarChar", 100)</td>
        <td>$HomeServer</td>
        <td></td>
    </tr>
    <tr>
        <td>ExecuteSqlNonQuery("AuxDB", "SP_GetLocationDetails", $LocationID, $LocationOU, $HomeMDB, $HomeServer)</td>
        <td>$LocationDetails</td>
        <td></td>
    </tr>
    <tr>
        <td>ValueByKey($LocationDetails, "@LocationOU")</td>
        <td>[//Target/xOU]</td>
        <td></td>
    </tr>
    <tr>
        <td>ValueByKey($LocationDetails, "@HomeMDB")</td>
        <td>[//Target/xHomeMDB]</td>
        <td></td>
    </tr>
    <tr>
        <td>ValueByKey($LocationDetails, "@HomeServer")</td>
        <td>[//Target/xHomeServer]</td>
        <td></td>
    </tr>
</table>

[CreateSqlParameterFunction]: https://github.com/Microsoft/MIMWAL/wiki/CreateSqlParameter-Function
[CreateSqlParameter2Function]: https://github.com/Microsoft/MIMWAL/wiki/CreateSqlParameter2-Function
[ExecuteSqlScalarFunction]: https://github.com/Microsoft/MIMWAL/wiki/ExecuteSqlScalar-Function
[ExecuteSqlNonQueryFunction]: https://github.com/Microsoft/MIMWAL/wiki/ExecuteSqlNonQuery-Function
[ValueByKeyFunction]: https://github.com/Microsoft/MIMWAL/wiki/ExecuteSqlNonQuery-Function