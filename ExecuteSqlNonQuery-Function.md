### Syntax

`Dictionary<string, object> ExecuteSqlNonQuery(sqlConnectionStringConfigKey:string, sqlStatement:string [, parameter1:SqlParameter, parameter2:SqlParameter, ...])`

### Description

Executes a SQL stored procedure or insert, update, delete statements against a SQL database. Returns a dictionary of output parameter names and their values which can then be read by using [ValueByKey][ValueByKeyFunction] function. The dictionary also contains an  "@RowsAffected" item that stores the value of number of rows affected by the execution of non-query.


### Remarks

To use this function, first define a [Connection String](https://msdn.microsoft.com/en-us/library/ms254494%28v=vs.110%29.aspx) in the FIMService application config file (Microsoft.ResourceManagement.Service.exe.config). An example connection string is listed below: 

```xml
<configuration>
   <connectionStrings>
    <add name="AuxDB" connectionString="Data Source=IDSYS.CONTOSO.COM;Initial Catalog=FIMAuxiliaryDB;Integrated Security=SSPI;" providerName="System.Data.SqlClient" />
  </connectionStrings>
</configuration>
```

Use [CreateSqlParameter][CreateSqlParameterFunction] or [CreateSqlParameter2][CreateSqlParameter2Function] function to create parameters for the [ExecuteSqlScalar][ExecuteSqlScalarFunction] and [ExecuteSqlNonQuery][ExecuteSqlNonQueryFunction] functions.

### Supported Version

2.17.xxxx.x (to be supported in a future release)


### Examples

`ExecuteSqlNonQuery("AuxDB", "SP_GetLocationDetails", CreateSqlParameter("@LocationID", [//Target/xLocationID]), CreateSqlParameter("@LastName", [//Target/LastName]), CreateSqlParameter("@UniquenessKey", [//Value]))`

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
        <td>CreateSqlParameter("@LocationID", [//Target/xLocationID])</td>
        <td>$LocationID</td>
        <td></td>
    </tr>
    <tr>
        <td>CreateSqlParameter("@LocationOU", "Output", "NVarChar", 1000)</td>
        <td>$LocationOU</td>
        <td></td>
    </tr>
    <tr>
        <td>CreateSqlParameter("@HomeMDB", "Output", "NVarChar", 1000)</td>
        <td>$HomeMDB</td>
        <td></td>
    </tr>
    <tr>
        <td>CreateSqlParameter("@HomeServer", "Output", "NVarChar", 100)</td>
        <td>$HomeServer</td>
        <td></td>
    </tr>
    <tr>
        <td>ExecuteSqlNonQuery("AuxDB", "SP_GetLocationDetails", $LocationID, $LocationOU, $HomeMDB, $HomeServer)</td>
        <td>[//WorkflowData/LocationDetails]</td>
        <td></td>
    </tr>
</table>

<table>
    <tr>
        <td><b>Activity Display Name</b></td>
        <td colspan="2">Read Location Details</td>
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
        <td>ValueByKey([//WorkflowData/LocationDetails], "@LocationOU")</td>
        <td>[//Target/xOU]</td>
        <td></td>
    </tr>
    <tr>
        <td>ValueByKey([//WorkflowData/LocationDetails], "@HomeMDB")</td>
        <td>[//Target/xHomeMDB]</td>
        <td></td>
    </tr>
    <tr>
        <td>ValueByKey([//WorkflowData/LocationDetails], "@HomeServer")</td>
        <td>[//Target/xHomeServer]</td>
        <td></td>
    </tr>
</table>

[CreateSqlParameterFunction]: https://github.com/Microsoft/MIMWAL/wiki/CreateSqlParameter-Function
[CreateSqlParameter2Function]: https://github.com/Microsoft/MIMWAL/wiki/CreateSqlParameter2-Function
[ExecuteSqlScalarFunction]: https://github.com/Microsoft/MIMWAL/wiki/ExecuteSqlScalar-Function
[ExecuteSqlNonQueryFunction]: https://github.com/Microsoft/MIMWAL/wiki/ExecuteSqlNonQuery-Function
[ValueByKeyFunction]: https://github.com/Microsoft/MIMWAL/wiki/ExecuteSqlNonQuery-Function