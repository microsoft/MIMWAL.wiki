### Syntax
    IsPresent(value:object)
### Return Type
Boolean
### Description
Returns false if the supplied value is null. Returns true if it is not.
### Usage Scenarios
### Notes
### Supported Version
### Examples
    IIF(And(IsPresent([//Target/MiddleName]),GreaterThan(Length([//Target/MiddleName]),2)),$firstname+" "+[//Target/MiddleName],$firstname)