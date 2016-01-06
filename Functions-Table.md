### WAL Function Listing in Alphabetical Order

Function	|	 Description 	|
 --- 	|	 --- 	|
[Add][AddFunction] `Add(value:int, value:int)`	|	Adds two numbers.	|
[After][AfterFunction] `After(value:datetime, comparison:datetime)`	|	Returns Boolean value indicating whether the first date is later than the second.	|
[And][AndFunction] `And(condition:bool, condition:bool)`	|	Returns Boolean value indicating whether or not both conditions are true.	|
[Before][BeforeFunction] `Before(value:datetime, comparison:datetime)`	|	Returns Boolean value indicating whether the first date is earlier than the second.	|
[BitAnd][BitAndFunction] `BitAnd(mask:integer, value:flag)`	|	Applies a bitmask on a flag to 0.	|
[BitNot][BitNotFunction] `BitNot(value:flag)`	|	Inverses each bit.	|
[BitOr][BitOrFunction] `BitOr(mask:integer, value:flag)`	|	Applies a bitmask on a flag to 1.	|
[Concatenate][ConcatenateFunction] `Concatenate(string1:string, string2:string, ....)`	|	Concatenates two or more strings.	|
[ConcatenateMultivaluedString][ConcatenateMultivaluedStringFunction] `ConcatenateMultivaluedString(values:List<string>, delimiter:string)`	|	Used to generate a string which represents multiple string values.	|
[Contains][ContainsFunction] `Contains(values:List<>, value:object)`	|	Returns Boolean value indicating whether the value exists in the list of values. String comparisons will be performed without case sensitivity.	|
[ConvertFromBase64][ConvertFromBase64Function] `ConvertFromBase64(base64string:string)`	|	Converts a base64 string to a byte array	|
[ConvertSIDToString][ConvertSIDToStringFunction] `ConvertSidToString(sid:binary)`	|	Converts a byte array containing a security identifier to a string.	|
[ConvertStringToGUID / ConvertToGUID][ConvertStringToGUIDFunction] `ConvertStringToGuid(value:string)`	|	Converts the string representation of a GUID to a binary representation of the GUID.	|
[ConvertToBase64][ConvertToBase64Function] `ConvertToBase64(input:binary)`	|	Converts a byte array to a base64 encoded string.	|
[ConvertToBoolean][ConvertToBooleanFunction] `ConvertToBoolean(value:string) or ConvertToBoolean(value:integer)`	|	Converts a string or a number to a boolean value.	|
[ConvertToNumber][ConvertToNumberFunction] `ConvertToNumber(value:string) or ConvertToNumber(value:boolean)`	|	Converts a string or a boolean value to a number.	|
[ConvertToString][ConvertToStringFunction] `ConvertToString(value:integer) or ConvertToString(value:boolean)`	|	Convert a value to its string representation.	|
[ConvertToUniqueIdentifier][ConvertToUniqueIdentifierFunction] `ConvertToUniqueIdentifier(guid(s):[list or object])`	|	Converts all supplied guids to a unique identifiers so they can be used in native FIM activities such as the Approval activity.	|
[Count][CountFunction] `Count(values:[list or object])`	|	Returns the number of entries in a list. If an object is passed (single string or resource ID, for example), the count will be 1. If a null value is supplied, the count will be 0.	|
[CRLF][CRLFFunction] `CRLF()`	|	Generates a Carriage Return/Line Feed.	|
[DateTimeAdd][DateTimeAddFunction] `DateTimeAdd(date:datetime, timespan:string)`	|	This function can be used to add/subtract a timespan to/from the supplied date/time.	|
[DateTimeFormat][DateTimeFormatFunction] `DateTimeFormat(date:datetime, format:string)`	|	Formats the value of the first DateTime parameter in the format specified in the second string parameter.	|
[DateTimeFromFileTimeUTC][DateTimeFromFileTimeUTCFunction] `DateTimeFromFileTimeUtc(long:fileTime)`	|	Converts the specified Windows file time to an equivalent UTC time.	|
[DateTimeNow][DateTimeNowFunction] `DateTimeNow()`	|	Returns the current date/time in UTC.	|
[DateTimeSubtract][DateTimeSubtractFunction] `DateTimeToFileTimeUtc(date:DateTime)`	|	Converts a date in the Windows file time format.	|
[DateTimeToFileTimeUTC][DateTimeToFileTimeUTCFunction] `DateTimeSubtract(date:DateTimeEndDate, date:DatetimeStartDate)`	|	Gets the timespan between the two dates.	|
[Eq][EqFunction] `Eq(value:object, value:object)`	|	Determines the equivalence between two objects or values and returns true if they are equal.	|
[EscapeDNComponent][EscapeDNComponentFunction] `EscapeDNComponent(dnComponent:string)`	|	Escape the DN component of a distinguished name specified in LDAP format.	|
[EvaluateExpression][EvaluateExpressionFunction] `EvaluateExpression(expression:string)`	|	Evaluate the specified expression. The caller activity must read the all lookups used in the expression separately.	|
[First][FirstFunction] `First(values:[list or object])`	|	Returns the first value in a list.	|
[GenerateRandomPassword][GenerateRandomPasswordFunction] `GenerateRandomPassword(length:int)`	|	Generates an alphanumeric password of the specified length.	|
[GreaterThan][GreaterThanFunction] `GreaterThan(value:int, comparison:int)`	|	Returns Boolean value indicating whether the first integer is greater than the second.	|
[IIF][IIFFunction] `IIF(condition:bool, trueReturn:object, falseReturn:object)`	|	Return the second or third parameter based on the evaluation of the condition specified as first parameter.	|
[InsertValues][InsertValuesFunction] `InsertValues(value(s):[list or object])`	|	Used with the Update Resources activity to specify that a value or list of values should be inserted into a multivalued target attribute.	|
[IsPresent][IsPresentFunction] `IsPresent(value:object)`	|	Returns false if the supplied value is null. Returns true if it is not.	|
[Last][LastFunction] `Last(values:[list or object])`	|	Returns the last value in a list.	|
[Left][LeftFunction] `Left(value:string, length:int)`	|	Returns he leading substring of specified length. If the specified length is greater than the input string, the entire input string is returned.	|
[LeftPad][LeftPadFunction] `LeftPad(value:string, length:int, padding:char)`	|	Returns a new string that is equivalent to string specified in the first input parameter, but right-aligned and padded on the left with as many padding characters as needed to create the specified length.	|
[Length][LengthFunction] `Length(value:string)`	|	Returns the length of the string.	|
[LessThan][LessThanFunction] `LessThan(value:int, comparison:int)`	|	Returns Boolean value indicating whether the first integer is less than the second.	|
[LowerCase][LowerCaseFunction] `LowerCase(value:string)`	|	Converts all characters in a string to the lower case based on current culture.	|
[LTrim][LTrimFunction] `LTrim(value:string,[trimChars:string])`	|	remove leading white spaces or specified characters from a string.	|
[Mid][MidFunction] `Mid(value:string, start:int, length:int)`	|	Returns a specified number of characters from a specified position in a string.	|
[NormalizeString][NormalizeStringFunction] `NormalizeString(value:string, substitutions:string)`	|	Normalizes the first string, first by replacing the character substitutions specified in the second string and then removing all diacritics using the .NET string normalization function.	|
[Not][NotFunction] `Not(condition:bool)`	|	Flips the Boolean value of the supplied condition.	|
[Null][NullFunction] `Null()`	|	Returns a null value. You can use this function in Update Resources with the "Allow Null" checkbox to clear the value of an attribute.	|
[Or][OrFunction] `Or(condition:bool, condition:bool)`	|	Returns Boolean value indicating if either condition is true.	|
[ParametersList][ParametersListFunction] `ParametersContain(requestparameters:List<RequestParameter>, attribute:string)`	|	When supplied the request parameters for a request (for example, [//Request/RequestParameter]) and an attribute name, returns a Boolean value indicating if the attribute was modified by the request.	|
[ParametersContain][ParametersContainFunction] `ParametersList(requestparameters:List<RequestParameter>)`	|	Returns the list of attribute names in the request parameters of an arbitrary request	|
[ParametersTable][ParametersTableFunction] `ParametersTable(requestparameters:List<RequestParameter>)`	|	Returns a table of attribute name, modification type and modified values in the request parameters of an arbitrary request	|
[ParameterValue][ParameterValueFunction] `ParameterValue(requestparameters:List<RequestParameter>, attribute:string)`	|	Returns the value of a request parameter of an arbitrary request. When the request is for an update of a multi-valued attribute, ParameterValueAdded() and ParameterValueRemoved() must be used.	|
[ParameterValueAdded][ParameterValueAddedFunction] `ParameterValueAdded(requestparameters:List<RequestParameter>, attribute:string)`	|	Returns the added values of a multi-valued request parameter of an arbitrary request.	|
[ParameterValueRemoved][ParameterValueRemovedFunction] `ParameterValueRemoved(requestparameters:List<RequestParameter>, attribute:string)`	|	Returns the removed values of a multi-valued request parameter of an arbitrary request.	|
[ProperCase][ProperCaseFunction] `ProperCase(value:string)`	|	Converts the first character of each space-delimited word in a string to upper case and all other characters are converted to lower case.	|
[RandomNum][RandomNumFunction] `SortList(values:[list or object])`	|	Sorts the specified List.	|
[RegexMatch][RegexMatchFunction] `SplitString(input:string, separator:string, [count:integer])`	|	Splits the string into substring delimited by the specified separator.	|
[RegexReplace][RegexReplaceFunction] `Subtract(value:integer, value:integer)`	|	Subtracts the second integer value from the first.	|
[RemoveDuplicates][RemoveDuplicatesFunction] `RandomNum(start:int, end:int)`	|	Returns a random number within a specified interval.	|
[RemoveValues][RemoveValuesFunction] `RegexMatch(value:string, pattern:string)`	|	Returns a Boolean value indicating if the string matches the regex pattern.	|
[ReplaceString][ReplaceStringFunction] `RegexReplace(value:string, pattern:string, with:string)`	|	Replaces the regex patter with the specified string.	|
[Right][RightFunction] `RemoveDuplicates(input:list of string)`	|	Removes duplicate values from a list of items.	|
[RightPad][RightPadFunction] `RemoveValues(value(s):[list or object])`	|	Used with the Update Resources activity to specify that a value or list of values should be removed from a multivalued target attribute.	|
[RTrim][RTrimFunction] `ReplaceString(value:string, replace:string, with:string)`	|	Replaces all occurrences of a string to another string.	|
[SortList][SortListFunction] `Right(value:string, length:int)`	|	Returns a trailing substring of specified length. If the specified length is greater than the input string, the entire input string is returned.	|
[SplitString][SplitStringFunction] `RightPad(value:string, length:int, padding:char)`	|	Returns a new string that is equivalent to string specified in the first input parameter, but left-aligned and padded on the right with as many padding characters as needed to create the specified length.	|
[Subtract][SubtractFunction] `RTrim(value:string, [trimChars:string])`	|	Removes trailing white spaces or specified characters from a string.	|
[TitleCase][TitleCaseFunction] `TitleCase(value:string)`	|	Converts the specified string to title case (except for words that are entirely in uppercase, which are considered to be acronyms).	|
[Trim][TrimFunction] `Trim(value:string, [trimChars:string])`	|	Removes leading and trailing white spaces or specified characters from a string.	|
[UpperCase][UpperCaseFunction] `UpperCase(value:string)`	|	Converts all characters in a string to the upper case based on current culture.	|
[ValueByIndex][ValueByIndexFunction] `ValueByIndex(values:[list or object], index:int)`	|	Returns the value which exists at the specified index.	|
[ValueType][ValueTypeFunction] `ValueType(value:object)`	|	Returns the type of the supplied input object	|
[Word][WordFunction] `Word(value:string, index:int, delimeter:char)`	|	Returns a word contained within a string, based on parameters describing the delimiters to use and the word number to return.	|
[WrapXPathFilter][WrapXPathFilterFunction] `WrapXPathFilter(filter:string)`	|	Wraps the supplied XPath filter in the necessary XML to prepare for use in a criteria-based group or set definition.	|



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

