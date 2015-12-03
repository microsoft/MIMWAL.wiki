## Functions Chart
| Function | Syntax | Description | Examples |
| --- | --- | --- | --- |
| Add | Add(value:int, value:int) | Adds two numbers. | Add([//Target/AccountExpires],86400) |
| After | After(value:datetime, comparison:datetime) | Returns Boolean value indicating whether the first date is later than the second. | After([//Target/EmployeeEndDate]),DateTimeNow()) |
| And | And(condition:bool, condition:bool) | Returns Boolean value indicating whether or not both conditions are true. | And([//WorkflowData/IsStoreWorker],[//Target/IsInAD)) |
| Before | Before(value:datetime, comparison:datetime) | Returns Boolean value indicating whether the first date is earlier than the second. | Before([//Effective/EmployeeStartDate],[//Effective/EmployeeEndDate]) |
| BitAnd | BitAnd(mask:integer, value:flag) | Applies a bitmask on a flag to 0. | BitAnd(9223372036854710271,[//Target/UserAccountControl]) |
| BitNot | BitNot(value:flag) | Inverses each bit. | BitNot([//WorkflowData/Mask]) |
| BitOr | BitOr(mask:integer, value:flag) | Applies a bitmask on a flag to 1. | BitOr(65536,BitAnd(33554397,[//Target/userAccountControl])) |
| Concatenate | Concatenate(string1:string, string2:string, ....) | Concatenates two or more strings. | Concatenate($x,$y,":",[//WorkflowData/LastName]) |
| ConcatenateMultivaluedString | ConcatenateMultivaluedString(values:List<string>, delimiter:string) | Used to generate a string which represents multiple string values. | ConcatinateMultivaluedString([//Target/ExplicitMember/Email],";") |
| Contains | Contains(values:List<>, value:object) | Returns Boolean value indicating whether the value exists in the list of values.  String comparisons will be performed without case sensitivity. | Contains([//Queries/AdminSet/ComputedMember],[//Target/ObjectID]) |
| ConvertFromBase64 | ConvertFromBase64(base64string:string) | Converts a base64 string to a byte array | ConvertFromBase64([//WorkflowData/Photo]) |
| ConvertSIDToString | ConvertSidToString(sid:binary) | Converts a byte array containing a security identifier to a string. | ConvertSIDToString([//Target/ObjectSID]) |
| ConvertStringToGUIDConvertToGUID | ConvertStringToGuid(value:string) | Converts the string representation of a GUID to a binary representation of the GUID. | ConvertStringToGUID(//WorkflowData/GUID]) |
| ConvertToBase64 | ConvertToBase64(input:binary) | Converts a byte array to a base64 encoded string. | ConvertToBase64([//Target/Photo]) |
| ConvertToBoolean | ConvertToBoolean(value:string) or ConvertToBoolean(value:integer) | Converts a string or a number to a boolean value. | And([//WorkFlowdata/IsAdmin],ConvertToBoolean([//Target/IsInAD])) |
| ConvertToNumber | ConvertToNumber(value:string) or ConvertToNumber(value:boolean) | Converts a string or a boolean value to a number. | "U"+Add([//WorkflowData/InitialSeed],ConvertToNumber([//UniquenessKey])) |
| ConvertToString | ConvertToString(value:integer) or ConvertToString(value:boolean) | Convert a value to its string representation. | ConvertToString([//Queries/country/\_lastUsedID]) |
| ConvertToUniqueIdentifier | ConvertToUniqueIdentifier(guid(s):[list or object]) | Converts all supplied guids to a unique identifiers so they can be used in native FIM activities such as the Approval activity. | ConvertToUniqueIdentifier([//Target/ComputedMember]) |
| Count | Count(values:[list or object]) | Returns the number of entries in a list.  If an object is passed (single string or resource ID, for example), the count will be 1.  If a null value is supplied, the count will be 0. | Count([//Effective/Roles]) |
| CRLF | CRLF() | Generates a Carriage Return/Line Feed. | "Hello, "+[//Target/DisplayName]+CRLF()+"Welcome…" |
| DateTimeAdd | DateTimeAdd(date:datetime, timespan:string) | This function can be used to add/subtract a timespan to/from the supplied date/time. | DateTimeAdd(DateTimeNow(),"365.00:00:00.0") |
| DateTimeFormat | DateTimeFormat(date:datetime, format:string) | Formats the value of the first DateTime parameter in the format specified in the second string parameter. | DateTimeFormat(DateTimeNow(),"dd/MM/YYYY HH:mm:ss.ffff") |
| DateTimeFromFileTimeUTC | DateTimeFromFileTimeUtc(long:fileTime) | Converts the specified Windows file time to an equivalent UTC time. | DateTimeFromFileTimeUTC([//Target/AccountExpires]) |
| DateTimeNow | DateTimeNow() | Returns the current date/time in UTC. | DateTimeNow() |
| DateTimeToFileTimeUTC | DateTimeToFileTimeUtc(date:DateTime) | Converts a date in the Windows file time format. | DateTimeToFileTimeUTC(DateTimeAdd([//Target/EmployeeEndDate],1)) |
| DateTimeSubtract | DateTimeSubtract(date:DateTimeEndDate, date:DatetimeStartDate) | Gets the timespan between the two dates. | DateTimeSubtract([//Target/EmployeeEndDate],[//Target/EmployeeStartDate]) |
| Eq | Eq(value:object, value:object) | Determines the equivalence between two objects or values and returns true if they are equal. | Eq([//WorkflowData/newMailNickname],[//Target/MailNickname]) |
| EscapeDNComponent | EscapeDNComponent(dnComponent:string) | Escape the DN component of a distinguished name specified in LDAP format. | EscapeDNComponent("CN="+[//Target/DisplayName]) |
| EvaluateExpression | EvaluateExpression(expression:string) | Evaluate the specified expression. The caller activity must read the all lookups used in the expression separately. | EvaluateExpression([//Target/walExpression]) |
| First | First(values:[list or object]) | Returns the first value in a list. | First(SortList([//WorkflowData/IDs])) |
| GenerateRandomPassword | GenerateRandomPassword(length:int) | Generates an alphanumeric password of the specified length. | GenerateRandomPassword(8) |
| GreaterThan | GreaterThan(value:int, comparison:int) | Returns Boolean value indicating whether the first integer is greater than the second. | GreaterThan(Count([//Target/ExplicitMember]), [//WorkflowData/MaxMembers]) |
| IIF | IIF(condition:bool, trueReturn:object, falseReturn:object) | Return the second or third parameter based on the evaluation of the condition specified as first parameter. | IIF(Eq([//Target/EmployeeType],"Contractor"),"OU=Vendors",[//WorkflowData/OrgOU]) |
| InsertValues | InsertValues(value(s):[list or object]) | Used with the Update Resources activity to specify that a value or list of values should be inserted into a multivalued target attribute. | InsertValues([//Delta/ExplicitMember/Added]) |
| IsPresent | IsPresent(value:object) | Returns false if the supplied value is null. Returns true if it is not. | IIF(And(IsPresent([//Target/MiddleName]),GreaterThan(Length([//Target/MiddleName]),2)),$firstname+" "+[//Target/MiddleName],$firstname) |
| Last | Last(values:[list or object]) | Returns the last value in a list. | Last(SortList([//WorkflowData/IDs])) |
| Left | Left(value:string, length:int) | Returns he leading substring of specified length. If the specified length is greater than the input string, the entire input string is returned. | Left([//Target/MiddleName],1) |
| LeftPad | LeftPad(value:string, length:int, padding:char) | Returns a new string that is equivalent to string specified in the first input parameter, but right-aligned and padded on the left with as many padding characters as needed to create the specified length. | LeftPad([//Target/EmployeeID],8,"0") |
| Length | Length(value:string) | Returns the length of the string. | IIF(And(IsPresent([//Target/MiddleName]),GreaterThan(Length([//Target/MiddleName]),2)),$firstname+" "+[//Target/MiddleName],$firstname) |
| LessThan | LessThan(value:int, comparison:int) | Returns Boolean value indicating whether the first integer is less than the second. | IIF(LessThan(Length([//Target/EmployeeID]),8)), LeftPad([//Target/EmployeeID],8,"0"),Null()) |
| LowerCase | LowerCase(value:string) | Converts all characters in a string to the lower case based on current culture. | LowerCase([//WorkflowData/MailNickname]) |
| LTrim | LTrim(value:string,[trimChars:string]) | remove leading white spaces or specified characters from a string. | LTrim([//Target/Department])LTrim([//Target/XPath], "/") |
| Mid | Mid(value:string, start:int, length:int) | Returns a specified number of characters from a specified position in a string. | Mid([//Target/DN],2,4) |
| NormalizeString | NormalizeString(value:string, substitutions:string) | Normalizes the first string, first by replacing the character substitutions specified in the second string and then removing all diacritics using the .NET string normalization function. | NormalizeString([//Target/LastName], "Å:AA|Ä:AE|Ö:OE|å:aa|ä:ae|ö:oe|ß:ss|æ:ae") |
| Not | Not(condition:bool) | Flips the Boolean value of the supplied condition. | Not(IsPresent([//Target/MiddleName])) |
| Null | Null() | Returns a null value.  You can use this function in Update Resources with the "Allow Null" checkbox to clear the value of an attribute. | IIF(LessThan(Length([//Target/EmployeeID]),8)), LeftPad([//Target/EmployeeID],8,"0"),Null()) |
| Or | Or(condition:bool, condition:bool) | Returns Boolean value indicating if either condition is true. | Or([//Target/IsAdmin],Contains([//WorkflowData/AdminMembers],[//Target/ObjectID])) |
| ParametersContain | ParametersContain(requestparameters:List<RequestParameter>, attribute:string) | When supplied the request parameters for a request (for example, [//Request/RequestParameter]) and an attribute name, returns a Boolean value indicating if the attribute was modified by the request. | ParametersContain([//Request/RequestParameter], "AccountName") |
| ParametersList | ParametersList(requestparameters:List<RequestParameter>) | Returns the list of attribute names in the request parameters of an arbitrary request | ParametersList([//Request/RequestParameter]) |
| ParametersTable | ParametersTable(requestparameters:List<RequestParameter>) | Returns a table of attribute name, modification type and modified values in the request parameters of an arbitrary request | ParametersTable([//Request/RequestParameter]) |
| ParameterValue | ParameterValue(requestparameters:List<RequestParameter>, attribute:string) | Returns the value of a request parameter of an arbitrary request. When the request is for an update of a multi-valued attribute, ParameterValueAdded() and ParameterValueRemoved() must be used. | ParameterValue([//Request/RequestParameter], "AccountName") |
| ParameterValueAdded | ParameterValueAdded(requestparameters:List<RequestParameter>, attribute:string) | Returns the added values of a multi-valued request parameter of an arbitrary request. | ParameterValueAdded([//Request/RequestParameter], "ExplicitMember") |
| ParameterValueRemoved | ParameterValueRemoved(requestparameters:List<RequestParameter>, attribute:string) | Returns the removed values of a multi-valued request parameter of an arbitrary request. | ParameterValueRemoved([//Request/RequestParameter], "ExplicitMember") |
| ProperCase | ProperCase(value:string) | Converts the first character of each space-delimited word in a string to upper case and all other characters are converted to lower case. | ProperCase([//Target/FirstName]) |
| SortList | SortList(values:[list or object]) | Sorts the specified List. | SortList([//Target/ComputedMember/EmployeeID]) |
| SplitString | SplitString(input:string, separator:string, [count:integer]) | Splits the string into substring delimited by the specified separator. | SplitString([//Target/ADDN],",OU=") |
| Subtract | Subtract(value:integer, value:integer) | Subtracts the second integer value from the first. | Subtract([//Target/Paylevel],10) |
| RandomNum | RandomNum(start:int, end:int) | Returns a random number within a specified interval. | RandomNum(300,400) |
| RegexMatch | RegexMatch(value:string, pattern:string) | Returns a Boolean value indicating if the string matches the regex pattern. |   |
| RegexReplace | RegexReplace(value:string, pattern:string, with:string) | Replaces the regex patter with the specified string. |   |
| RemoveDuplicates | RemoveDuplicates(input:list of string) | Removes duplicate values from a list of items. | RemoveDuplicates([//WorkflowData/ProxyAddresses]) |
| RemoveValues | RemoveValues(value(s):[list or object]) | Used with the Update Resources activity to specify that a value or list of values should be removed from a multivalued target attribute. | RemoveValues([//Requestor]) |
| ReplaceString | ReplaceString(value:string, replace:string, with:string) | Replaces all occurrences of a string to another string. | ReplaceString([//Target/LastName]," ",".") |
| Right | Right(value:string, length:int) | Returns a trailing substring of specified length. If the specified length is greater than the input string, the entire input string is returned. | Right([//Target/CostCenter],3) |
| RightPad | RightPad(value:string, length:int, padding:char) | Returns a new string that is equivalent to string specified in the first input parameter, but left-aligned and padded on the right with as many padding characters as needed to create the specified length. | RightPad([//Target/DepartmentID],8,"0") |
| RTrim | RTrim(value:string, [trimChars:string]) | Removes trailing white spaces or specified characters from a string. | RTrim([//WorkflowData/MailNickname])RTrim([//WorkflowData/MailNickname], "~ ; ,") |
| TitleCase | TitleCase(value:string) | Converts the specified string to title case (except for words that are entirely in uppercase, which are considered to be acronyms). | TitleCase([//Target/DisplayName]) |
| Trim | Trim(value:string, [trimChars:string]) | Removes leading and trailing white spaces or specified characters from a string. | Trim(TitleCase([//Target/DisplayName]))Trim([//Target/DisplayName], "-") |
| UpperCase | UpperCase(value:string) | Converts all characters in a string to the upper case based on current culture. | UpperCase([//Target/Department]) |
| ValueByIndex | ValueByIndex(values:[list or object], index:int) | Returns the value which exists at the specified index. | ValueByInde(SplitString([//Target/ADDN],"="),1) |
| ValueType | ValueType(value:object) | Returns the type of the supplied input object |   |
| Word | Word(value:string, index:int, delimeter:char) | Returns a word contained within a string, based on parameters describing the delimiters to use and the word number to return. |   |
| WrapXPathFilter | WrapXPathFilter(filter:string) | Wraps the supplied XPath filter in the necessary XML to prepare for use in a criteria-based group or set definition. | WrapXPathFilter("/Person[\_refRoles='"+[//Target/ObjectID]+"']") |