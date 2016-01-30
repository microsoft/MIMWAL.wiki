### WAL Function Listing in Alphabetical Order


Function `Syntax`|Description|
-----------------|-----------|
[Add][AddFunction]`int Add(value:int, value:int)`|Adds two numbers.|
[After][AfterFunction]`bool After(value:datetime, comparison:datetime)`|Returns a Boolean value indicating whether the first date is later than the second.|
[And][AndFunction]`bool And(condition:bool, condition:bool)`|Returns a Boolean value indicating whether or not both conditions are true.|
[Before][BeforeFunction]`bool Before(value:datetime, comparison:datetime)`|Returns a Boolean value indicating whether the first date is earlier than the second.|
[BitAnd][BitAndFunction]`int BitAnd(mask:int, value:flag)`|Applies a bitmask on a flag to 0.|
[BitNot][BitNotFunction]`int BitNot(value:flag)`|Inverses each bit.|
[BitOr][BitOrFunction]`int BitOr(mask:int, value:flag)`|Applies a bitmask on a flag to 1.|
[Concatenate][ConcatenateFunction]`string Concatenate(string1:string, string2:string, ....)`|Concatenates two or more strings.|
[ConcatenateMultivaluedString][ConcatenateMultivaluedStringFunction]`string ConcatenateMultivaluedString(values:List<string>, delimiter:string)`|Concatenates the values in a multi-valued string.|
[Contains][ContainsFunction]`bool Contains(values:List<object>, value:object)`|Returns a Boolean value indicating whether the value exists in the list of values. Comparisons for strings are performed without case sensitivity.|
[ConvertFromBase64][ConvertFromBase64Function]`bin ConvertFromBase64(base64string:string)`|Converts a base64 string to a byte array.|
[ConvertSIDToString][ConvertSIDToStringFunction]`string ConvertSidToString(sid:bin)`|Converts a byte array containing a security identifier to a string.|
[ConvertStringToGUID][ConvertStringToGUIDFunction] / [ConvertToGUID][ConvertStringToGUIDFunction]`bin ConvertStringToGuid(value:string)`|Converts the string representation of a GUID to a binary representation of the GUID.|
[ConvertToBase64][ConvertToBase64Function]`base64string ConvertToBase64(input:bin)`|Converts a byte array to a base64 encoded string.|
[ConvertToBoolean][ConvertToBooleanFunction]`bool ConvertToBoolean(value:string) / bool ConvertToBoolean(value:integer)`|Converts a string or a number to a boolean value.|
[ConvertToNumber][ConvertToNumberFunction]`int ConvertToNumber(value:string) / int ConvertToNumber(value:boolean)`|Converts a string or a boolean value to a number.|
[ConvertToString][ConvertToStringFunction]`string ConvertToString(value:integer) / string ConvertToString(value:boolean)`|Converts a value to its string representation.|
[ConvertToUniqueIdentifier][ConvertToUniqueIdentifierFunction]`object ConvertToUniqueIdentifier(guid(s):[list or object])`|Converts all supplied GUIDs to unique identifiers so they can be used in native FIM activities such as the Approval activity.|
[Count][CountFunction]`int Count(values:[list or object])`|Returns the number of entries in a list. If an object is passed (single string or resource ID, for example), the count will be 1. If a null value is supplied, the count will be 0.|
[CRLF][CRLFFunction]`string CRLF()`|Generates a Carriage Return/Line Feed.|
[DateTimeAdd][DateTimeAddFunction]`DateTime? DateTimeAdd(date:datetime, timespan:string) / DateTime? DateTimeAdd(date:datetime, timespan:timespan)`|Adds (or Subtracts) a timespan to/from the supplied date/time.|
[DateTimeFormat][DateTimeFormatFunction]`string DateTimeFormat(date:datetime, format:string)`|Formats the value of the first DateTime parameter in the format specified in the second string parameter.|
[DateTimeFromFileTimeUTC][DateTimeFromFileTimeUTCFunction]`DateTime? DateTimeFromFileTimeUtc(long:filetime)`|Converts the specified Windows file time to an equivalent UTC time.|
[DateTimeNow][DateTimeNowFunction]`DateTime DateTimeNow()`|Returns the current date/time in UTC.|
[DateTimeSubtract][DateTimeSubtractFunction]`TimeSpan? DateTimeSubtract(date:DateTimeEndDate, date:DatetimeStartDate)`|Returns the timespan between the two dates.|
[DateTimeToFileTimeUTC][DateTimeToFileTimeUTCFunction]`int? DateTimeToFileTimeUtc(date:DateTime)`|Converts a date in the Windows file time format.|
[Eq][EqFunction]`bool Eq(value:object, value:object, [boolean:CompareCase])`|Determines the equivalence between two objects or values and returns true if they are equal.|
[EscapeDNComponent][EscapeDNComponentFunction]`string EscapeDNComponent(dnComponent:string)`|Escapes the DN component of a distinguished name specified in LDAP format.|
[EvaluateExpression][EvaluateExpressionFunction]`object EvaluateExpression(expression:string)`|Evaluates the specified expression. The caller activity must read the all lookups used in the expression separately.|
[First][FirstFunction]`object First(values:[list or object])`|Returns the first value in a list.|
[FormatMultivaluedList][FormatMultivaluedListFunction]`string FormatMultivaluedList(format:string, values:List<string>)`|Formats the multivalued list as per the specified format string.|                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         [GenerateRandomPassword][GenerateRandomPasswordFunction]`string GenerateRandomPassword(length:int)`|Generates an alphanumeric password of the specified length.|
[GreaterThan][GreaterThanFunction]`bool GreaterThan(value:int, comparison:int)`|Returns a Boolean value indicating whether the first integer is greater than the second.|
[IIF][IIFFunction]`object IIF(condition:bool, trueReturn:object, falseReturn:object)`|Returns the second or third parameter based on the evaluation of the condition specified as first parameter.|
[InsertValues][InsertValuesFunction]`List<object> InsertValues(value(s):[list or object])`|Inserts the specified values in the target list. Typically used inconjuction with the Update Resources / Create Resource activity to specify that a value or list of values should be inserted into a multivalued target attribute.|
[IsPresent][IsPresentFunction]`bool IsPresent(value:object)`|Returns false if the supplied value is null. Returns true if it is not.|
[Last][LastFunction]`object Last(values:[list or object])`|Returns the last value in a list.|
[Left][LeftFunction]`string Left(value:string, length:int)`|Returns the leading substring of specified length. If the specified length is greater than the input string, the entire input string is returned.|
[LeftPad][LeftPadFunction]`string LeftPad(value:string, length:int, padding:char)`|Returns a new string that is equivalent to string specified in the first input parameter, but right-aligned and padded on the left with as many padding characters as needed to create the specified length.|
[Length][LengthFunction]`int Length(value:string)`|Returns the length of the string.|
[LessThan][LessThanFunction]`bool LessThan(value:int, comparison:int)`|Returns a Boolean value indicating whether the first integer is less than the second.|
[LowerCase][LowerCaseFunction]`string LowerCase(value:string)`|Converts all characters in a string to the lower case based on current culture.|
[LTrim][LTrimFunction]`string LTrim(value:string,[trimChars:string])`|Removes leading white spaces or specified characters from a string.|
[Mid][MidFunction]`string Mid(value:string, start:int, length:int)`|Returns a specified number of characters from a specified position in a string.|
[NormalizeString][NormalizeStringFunction]`string NormalizeString(value:string, [substitutions:string])`|Normalizes the first string, first by replacing the character substitutions specified in the second string and then removing all diacritics using the .NET string normalization function.|
[Not][NotFunction]`bool Not(condition:bool)`|Flips the Boolean value of the supplied condition.|
[Null][NullFunction]`void Null()`|Returns a null value. Typically used in Update Resources activity with the "Allow Null" checkbox to clear the value of an attribute.|
[Or][OrFunction]`bool Or(condition:bool, condition:bool)`|Returns a Boolean value indicating if either condition is true.|
[ParametersContain][ParametersContainFunction]`bool ParametersContain(requestparameters:List<RequestParameter>, attribute:string)`|When supplied the request parameters for a request (for example, [//Request/RequestParameter]) and an attribute name, returns a Boolean value indicating if the attribute was modified by the request.|
[ParametersList][ParametersListFunction]`List<string> ParametersList(requestparameters:List<RequestParameter>)`|Returns the list of attribute names in the request parameters of an arbitrary request.|
[ParametersTable][ParametersTableFunction]`string ParametersTable(requestparameters:List<RequestParameter>)`|Returns a table of attribute name, modification type and modified values in the request parameters of an arbitrary request|
[ParameterValue][ParameterValueFunction]`object ParameterValue(requestparameters:List<RequestParameter>, attribute:string)`|Returns the value of a request parameter of an arbitrary request. When the request is for an update of a multi-valued attribute, ParameterValueAdded() and ParameterValueRemoved() must be used.|
[ParameterValueAdded][ParameterValueAddedFunction]`object ParameterValueAdded(requestparameters:List<RequestParameter>, attribute:string)`|Returns the added values of a multi-valued request parameter of an arbitrary request.|
[ParameterValueRemoved][ParameterValueRemovedFunction]`object ParameterValueRemoved(requestparameters:List<RequestParameter>, attribute:string)`|Returns the removed values of a multi-valued request parameter of an arbitrary request.|
[ProperCase][ProperCaseFunction]`string ProperCase(input:string)`|Converts the first character of each space-delimited word in a string to upper case and all other characters are converted to lower case.|
[RandomNum][RandomNumFunction]`int RandomNum(start:int, end:int)`|Returns a random number within the specified interval.|
[RegexMatch][RegexMatchFunction]`bool RegexMatch(input:string, pattern:string)`|Returns a Boolean value indicating if the string matches the regex pattern.|
[RegexReplace][RegexReplaceFunction]`string RegexReplace(input:string, pattern:string, with:string)`|Replaces the Regex pattern with the specified string.|
[RemoveDuplicates][RemoveDuplicatesFunction]`List<string> RemoveDuplicates(input:list of string)`|Removes duplicate values from a list of items.|
[RemoveValues][RemoveValuesFunction]`List<object> RemoveValues(value(s):[list or object])`|Inserts the specified values in the target list. Typically used inconjuction with the Update Resources / Create Resource activity to specify that a value or list of values should be removed from a multivalued target attribute.|
[ReplaceString][ReplaceStringFunction]`string ReplaceString(input:string, replace:string, with:string)`|Replaces all occurrences of a string to another string.|
[Right][RightFunction]`string Right(input:string, length:int)`|Returns a trailing substring of specified length. If the specified length is greater than the input string, the entire input string is returned.|
[RightPad][RightPadFunction]`string RightPad(input:string, length:int, padding:char)`|Returns a new string that is equivalent to string specified in the first input parameter, but left-aligned and padded on the right with as many padding characters as needed to create the specified length.|
[RTrim][RTrimFunction]`string RTrim(input:string, [trimChars:string])`|Removes trailing white spaces or specified characters from a string.|
[SortList][SortListFunction]`object SortList(values:[list or object])`|Sorts the specified List.|
[SplitString][SplitStringFunction]`List<string> SplitString(input:string, separator:string, [count:integer])`|Splits the string into substring delimited by the specified separator.|
[Subtract][SubtractFunction]`int Subtract(value:int, value:int)`|Subtracts the second integer value from the first.|
[TitleCase][TitleCaseFunction]`string TitleCase(input:string)`|Converts the specified string to title case (except for words that are entirely in uppercase, which are considered to be acronyms).|
[Trim][TrimFunction]`string Trim(input:string, [trimChars:string])`|Removes leading and trailing white spaces or specified characters from a string.|
[UpperCase][UpperCaseFunction]`string UpperCase(input:string)`|Converts all characters in a string to the upper case based on current culture.|
[ValueByIndex][ValueByIndexFunction]`object ValueByIndex(values:[list or object], index:int)`|Returns the value which exists at the specified index.|
[ValueType][ValueTypeFunction]`string ValueType(value:object)`|Returns the type of the supplied input object|
[Word][WordFunction]`string Word(input:string, index:int, delimiter:char)`|Returns a word contained within a string, based on parameters describing the delimiter character to use and the word index to return.|
[WrapXPathFilter][WrapXPathFilterFunction]`string WrapXPathFilter(filter:string)`|Wraps the supplied XPath filter in the necessary XML to prepare for use in a criteria-based group or set definition.|




[AddFunction]: https://github.com/Microsoft/MIMWAL/wiki/Add-Function
[AfterFunction]: https://github.com/Microsoft/MIMWAL/wiki/After-Function
[AndFunction]: https://github.com/Microsoft/MIMWAL/wiki/And-Function
[BeforeFunction]: https://github.com/Microsoft/MIMWAL/wiki/Before-Function
[BitAndFunction]: https://github.com/Microsoft/MIMWAL/wiki/BitAnd-Function
[BitNotFunction]: https://github.com/Microsoft/MIMWAL/wiki/BitNot-Function
[BitOrFunction]: https://github.com/Microsoft/MIMWAL/wiki/BitOr-Function
[ConcatenateFunction]: https://github.com/Microsoft/MIMWAL/wiki/Concatenate-Function
[ConcatenateMultivaluedStringFunction]: https://github.com/Microsoft/MIMWAL/wiki/ConcatenateMultivaluedString-Function
[ContainsFunction]: https://github.com/Microsoft/MIMWAL/wiki/Contains-Function
[ConvertFromBase64Function]: https://github.com/Microsoft/MIMWAL/wiki/ConvertFromBase64-Function
[ConvertSIDToStringFunction]: https://github.com/Microsoft/MIMWAL/wiki/ConvertSIDToString-Function
[ConvertStringToGUIDFunction]: https://github.com/Microsoft/MIMWAL/wiki/ConvertStringToGUID-Function
[ConvertToBase64Function]: https://github.com/Microsoft/MIMWAL/wiki/ConvertToBase64-Function
[ConvertToBooleanFunction]: https://github.com/Microsoft/MIMWAL/wiki/ConvertToBoolean-Function
[ConvertToNumberFunction]: https://github.com/Microsoft/MIMWAL/wiki/ConvertToNumber-Function
[ConvertToStringFunction]: https://github.com/Microsoft/MIMWAL/wiki/ConvertToString-Function
[ConvertToUniqueIdentifierFunction]: https://github.com/Microsoft/MIMWAL/wiki/ConvertToUniqueIdentifier-Function
[CountFunction]: https://github.com/Microsoft/MIMWAL/wiki/Count-Function
[CRLFFunction]: https://github.com/Microsoft/MIMWAL/wiki/CRLF-Function
[DateTimeAddFunction]: https://github.com/Microsoft/MIMWAL/wiki/DateTimeAdd-Function
[DateTimeFormatFunction]: https://github.com/Microsoft/MIMWAL/wiki/DateTimeFormat-Function
[DateTimeFromFileTimeUTCFunction]: https://github.com/Microsoft/MIMWAL/wiki/DateTimeFromFileTimeUTC-Function
[DateTimeNowFunction]: https://github.com/Microsoft/MIMWAL/wiki/DateTimeNow-Function
[DateTimeSubtractFunction]: https://github.com/Microsoft/MIMWAL/wiki/DateTimeSubtract-Function
[DateTimeToFileTimeUTCFunction]: https://github.com/Microsoft/MIMWAL/wiki/DateTimeToFileTimeUTC-Function
[EqFunction]: https://github.com/Microsoft/MIMWAL/wiki/Eq-Function
[EscapeDNComponentFunction]: https://github.com/Microsoft/MIMWAL/wiki/EscapeDNComponent-Function
[EvaluateExpressionFunction]: https://github.com/Microsoft/MIMWAL/wiki/EvaluateExpression-Function
[FirstFunction]: https://github.com/Microsoft/MIMWAL/wiki/First-Function
[FormatMultivaluedListFunction]: https://github.com/Microsoft/MIMWAL/wiki/FormatMultivaluedList-Function
[GenerateRandomPasswordFunction]: https://github.com/Microsoft/MIMWAL/wiki/GenerateRandomPassword-Function
[GreaterThanFunction]: https://github.com/Microsoft/MIMWAL/wiki/GreaterThan-Function
[IIFFunction]: https://github.com/Microsoft/MIMWAL/wiki/IIF-Function
[InsertValuesFunction]: https://github.com/Microsoft/MIMWAL/wiki/InsertValues-Function
[IsPresentFunction]: https://github.com/Microsoft/MIMWAL/wiki/IsPresent-Function
[LastFunction]: https://github.com/Microsoft/MIMWAL/wiki/Last-Function
[LeftFunction]: https://github.com/Microsoft/MIMWAL/wiki/Left-Function
[LeftPadFunction]: https://github.com/Microsoft/MIMWAL/wiki/LeftPad-Function
[LengthFunction]: https://github.com/Microsoft/MIMWAL/wiki/Length-Function
[LessThanFunction]: https://github.com/Microsoft/MIMWAL/wiki/LessThan-Function
[LowerCaseFunction]: https://github.com/Microsoft/MIMWAL/wiki/LowerCase-Function
[LTrimFunction]: https://github.com/Microsoft/MIMWAL/wiki/LTrim-Function
[MidFunction]: https://github.com/Microsoft/MIMWAL/wiki/Mid-Function
[NormalizeStringFunction]: https://github.com/Microsoft/MIMWAL/wiki/NormalizeString-Function
[NotFunction]: https://github.com/Microsoft/MIMWAL/wiki/Not-Function
[NullFunction]: https://github.com/Microsoft/MIMWAL/wiki/Null-Function
[OrFunction]: https://github.com/Microsoft/MIMWAL/wiki/Or-Function
[ParametersContainFunction]: https://github.com/Microsoft/MIMWAL/wiki/ParametersContain-Function
[ParametersListFunction]: https://github.com/Microsoft/MIMWAL/wiki/ParametersList-Function
[ParametersTableFunction]: https://github.com/Microsoft/MIMWAL/wiki/ParametersTable-Function
[ParameterValueFunction]: https://github.com/Microsoft/MIMWAL/wiki/ParameterValue-Function
[ParameterValueAddedFunction]: https://github.com/Microsoft/MIMWAL/wiki/ParameterValueAdded-Function
[ParameterValueRemovedFunction]: https://github.com/Microsoft/MIMWAL/wiki/ParameterValueRemoved-Function
[ProperCaseFunction]: https://github.com/Microsoft/MIMWAL/wiki/ProperCase-Function
[RandomNumFunction]: https://github.com/Microsoft/MIMWAL/wiki/RandomNum-Function
[RegexMatchFunction]: https://github.com/Microsoft/MIMWAL/wiki/RegexMatch-Function
[RegexReplaceFunction]: https://github.com/Microsoft/MIMWAL/wiki/RegexReplace-Function
[RemoveDuplicatesFunction]: https://github.com/Microsoft/MIMWAL/wiki/RemoveDuplicates-Function
[RemoveValuesFunction]: https://github.com/Microsoft/MIMWAL/wiki/RemoveValues-Function
[ReplaceStringFunction]: https://github.com/Microsoft/MIMWAL/wiki/ReplaceString-Function
[RightFunction]: https://github.com/Microsoft/MIMWAL/wiki/Right-Function
[RightPadFunction]: https://github.com/Microsoft/MIMWAL/wiki/RightPad-Function
[RTrimFunction]: https://github.com/Microsoft/MIMWAL/wiki/RTrim-Function
[SortListFunction]: https://github.com/Microsoft/MIMWAL/wiki/SortList-Function
[SplitStringFunction]: https://github.com/Microsoft/MIMWAL/wiki/SplitString-Function
[SubtractFunction]: https://github.com/Microsoft/MIMWAL/wiki/Subtract-Function
[TitleCaseFunction]: https://github.com/Microsoft/MIMWAL/wiki/TitleCase-Function
[TrimFunction]: https://github.com/Microsoft/MIMWAL/wiki/Trim-Function
[UpperCaseFunction]: https://github.com/Microsoft/MIMWAL/wiki/UpperCase-Function
[ValueByIndexFunction]: https://github.com/Microsoft/MIMWAL/wiki/ValueByIndex-Function
[ValueTypeFunction]: https://github.com/Microsoft/MIMWAL/wiki/ValueType-Function
[WordFunction]: https://github.com/Microsoft/MIMWAL/wiki/Word-Function
[WrapXPathFilterFunction]: https://github.com/Microsoft/MIMWAL/wiki/WrapXPathFilter-Function
[MIMWalFunctionsTable]: https://github.com/Microsoft/MIMWAL/wiki/Functions-Table
