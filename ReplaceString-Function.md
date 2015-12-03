### Syntax
    ReplaceString(value:string, replace:string, with:string)
### Return Type
Value
### Description
Replaces all occurrences of a string to another string.
### Usage Scenarios
### Notes

* When trying to remove an existing string value, use an empty string ("") to and not Null(), which is not a String.

### Supported Version
### Examples

#### Replacing whitespaces with periods

    ReplaceString([//Target/LastName]," ",".")

#### Removing spaces from string

    ReplaceString([//Target/LastName]," ","")
