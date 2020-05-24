### WAL Function Listing in the Alphabetical Order


Function|Description|
--------|-----------|
[Add][AddFunction]|Adds two numbers.|
[After][AfterFunction]|Returns a Boolean value indicating whether the first date is later than the second.|
[And][AndFunction]|Returns a Boolean value indicating whether or not both conditions are true.|
[Before][BeforeFunction]|Returns a Boolean value indicating whether the first date is earlier than the second.|
[BitAnd][BitAndFunction]|Applies a bitmask on a flag to 0.|
[BitNot][BitNotFunction]|Inverses each bit.|
[BitOr][BitOrFunction]|Applies a bitmask on a flag to 1.|
[Concatenate][ConcatenateFunction]|Concatenates two or more strings.|
[ConcatenateMultivaluedString][ConcatenateMultivaluedStringFunction]|Concatenates the values in a multi-valued string.|
[Contains][ContainsFunction]|Returns a Boolean value indicating whether the value exists in the list of values. Comparisons for strings are performed without case sensitivity.|
[ConvertFromBase64][ConvertFromBase64Function]|Converts a base64 string to a byte array.|
[ConvertNumberToList][ConvertNumberToListFunction]|Converts a number to a list of numbers starting from 1 to the specified input number.|                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       
[ConvertSIDToString][ConvertSIDToStringFunction]|Converts a byte array containing a security identifier to a string.|
[ConvertStringToGUID][ConvertStringToGUIDFunction] / [ConvertToGUID][ConvertStringToGUIDFunction]|Converts the string representation of a GUID to a binary representation of the GUID.|
[ConvertToBase64][ConvertToBase64Function]|Converts a byte array to a base64 encoded string.|
[ConvertToBoolean][ConvertToBooleanFunction]|Converts a string or a number to a boolean value.|
[ConvertToNumber][ConvertToNumberFunction]|Converts a string or a boolean value to a number.|
[ConvertToString][ConvertToStringFunction]|Converts a value to its string representation.|
[ConvertToUniqueIdentifier][ConvertToUniqueIdentifierFunction]|Converts all supplied GUIDs to unique identifiers so they can be used in native FIM activities such as the Approval activity.|
[Count][CountFunction]|Returns the number of entries in a list. If an object is passed (single string or resource ID, for example), the count will be 1. If a null value is supplied, the count will be 0.|
[CreateSqlParameter][CreateSqlParameterFunction]|Creates a `SqlParameter` or `OdbcParameter` or `DbParameter` object.|                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       
[CreateSqlParameter2][CreateSqlParameter2Function]|Creates a `SqlParameter` or `OdbcParameter` or `DbParameter` object.|                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       
[CR][CRFunction]|Generates a Carriage Return.|
[CRLF][CRLFFunction]|Generates a Carriage Return/Line Feed.|
[DateTimeAdd][DateTimeAddFunction]|Adds (or Subtracts) a timespan to/from the supplied date/time.|
[DateTimeFormat][DateTimeFormatFunction]|Formats the value of the first DateTime parameter in the format specified in the second string parameter.|
[DateTimeFromFileTimeUTC][DateTimeFromFileTimeUTCFunction]|Converts the specified Windows file time to an equivalent UTC time.|
[DateTimeFromString][DateTimeFromStringFunction]|Converts the specified string representation to an equivalent UTC datetime.|
[DateTimeNow][DateTimeNowFunction]|Returns the current date/time in UTC.|
[DateTimeSubtract][DateTimeSubtractFunction]|Returns the timespan between the two dates.|
[DateTimeToFileTimeUTC][DateTimeToFileTimeUTCFunction]|Converts a date in the Windows file time format.|
[DateTimeUtcToLocalTime][DateTimeUtcToLocalTimeFunction]|Convert a date to the local time or specified time zone.|
[Divide][DivideFunction]|Divides the first integer number by the second integer number and returns the integer quotient of the division.|
[Eq][EqFunction]|Determines the equivalence between two objects or values and returns true if they are equal.|
[EscapeDNComponent][EscapeDNComponentFunction]|Escapes the DN component of a distinguished name specified in LDAP format.|
[EvaluateExpression][EvaluateExpressionFunction]|Evaluates the specified expression. The caller activity must read the all lookups used in the expression separately.|
[ExecuteSqlNonQuery][ExecuteSqlNonQueryFunction]|Executes a SQL stored procedure or insert, update, delete statements against a SQL database or an ODBC data source.|                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        
[ExecuteSqlScalar][ExecuteSqlScalarFunction]|Executes a SQL stored procedure or a SQL query against a SQL Server database or an ODBC data source.|                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          
[First][FirstFunction]|Returns the first value in a list.|
[FormatMultivaluedList][FormatMultivaluedListFunction]|Formats the multivalued list as per the specified format string.|
[GenerateRandomPassword][GenerateRandomPasswordFunction]|Generates an alphanumeric password of the specified length.|
[GreaterThan][GreaterThanFunction]|Returns a Boolean value indicating whether the first integer is greater than the second.|
[IIF][IIFFunction]|Returns the second or third parameter based on the evaluation of the condition specified as first parameter.|
[IndexByValue][IndexByValueFunction]|Returns the zero-based index of the specified value in the input list.|
[InsertValues][InsertValuesFunction]|Inserts the specified values in the target list. Typically used inconjuction with the Update Resources / Create Resource activity to specify that a value or list of values should be inserted into a multivalued target attribute.|
[IsPresent][IsPresentFunction]|Returns false if the supplied value is null. Returns true if it is not.|
[Last][LastFunction]|Returns the last value in a list.|
[Left][LeftFunction]|Returns the leading substring of specified length. If the specified length is greater than the input string, the entire input string is returned.|
[LeftPad][LeftPadFunction]|Returns a new string that is equivalent to string specified in the first input parameter, but right-aligned and padded on the left with as many padding characters as needed to create the specified length.|
[Length][LengthFunction]|Returns the length of the string.|
[LessThan][LessThanFunction]|Returns a Boolean value indicating whether the first integer is less than the second.|
[LowerCase][LowerCaseFunction]|Converts all characters in a string to the lower case based on current culture.|
[LTrim][LTrimFunction]|Removes leading white spaces or specified characters from a string.|
[Mid][MidFunction]|Returns a specified number of characters from a specified position in a string.|
[Mod][ModFunction]|Divides the first integer number by the second integer number and returns the remainder of the division.|
[Multiply][MultiplyFunction]|Multiplies two numbers|  
[NormalizeString][NormalizeStringFunction]|Normalizes the first string, first by replacing the character substitutions specified in the second string and then removing all diacritics using the .NET string normalization function.|
[Not][NotFunction]|Flips the Boolean value of the supplied condition.|
[Null][NullFunction]|Returns a null value. Typically used in Update Resources activity with the "Allow Null" checkbox to clear the value of an attribute.|
[Or][OrFunction]|Returns a Boolean value indicating if either condition is true.|
[ParametersContain][ParametersContainFunction]|When supplied the request parameters for a request (for example, [//Request/RequestParameter]) and an attribute name, returns a Boolean value indicating if the attribute was modified by the request.|
[ParametersList][ParametersListFunction]|Returns the list of attribute names in the request parameters of an arbitrary request.|
[ParametersTable][ParametersTableFunction]|Returns a table of attribute name, modification type and modified values in the request parameters of an arbitrary request|
[ParameterValue][ParameterValueFunction]|Returns the value of a request parameter of an arbitrary request. When the request is for an update of a multi-valued attribute, ParameterValueAdded() and ParameterValueRemoved() must be used.|
[ParameterValueAdded][ParameterValueAddedFunction]|Returns the added values of a multi-valued request parameter of an arbitrary request.|
[ParameterValueRemoved][ParameterValueRemovedFunction]|Returns the removed values of a multi-valued request parameter of an arbitrary request.|
[ProperCase][ProperCaseFunction]|Converts the first character of each space-delimited word in a string to upper case and all other characters are converted to lower case.|
[RandomNum][RandomNumFunction]|Returns a random number within the specified interval.|
[RegexMatch][RegexMatchFunction]|Returns a Boolean value indicating if the string matches the regex pattern.|
[RegexReplace][RegexReplaceFunction]|Replaces the Regex pattern with the specified string.|
[RemoveDuplicates][RemoveDuplicatesFunction]|Removes duplicate values from a list of items.|
[RemoveValues][RemoveValuesFunction]|Inserts the specified values in the target list. Typically used inconjuction with the Update Resources / Create Resource activity to specify that a value or list of values should be removed from a multivalued target attribute.|
[ReplaceString][ReplaceStringFunction]|Replaces all occurrences of a string to another string.|
[Right][RightFunction]|Returns a trailing substring of specified length. If the specified length is greater than the input string, the entire input string is returned.|
[RightPad][RightPadFunction]|Returns a new string that is equivalent to string specified in the first input parameter, but left-aligned and padded on the right with as many padding characters as needed to create the specified length.|
[RTrim][RTrimFunction]|Removes trailing white spaces or specified characters from a string.|
[SortList][SortListFunction]|Sorts the specified List.|
[SplitString][SplitStringFunction]|Splits the string into substring delimited by the specified separator.|
[Subtract][SubtractFunction]|Subtracts the second integer value from the first.|
[TitleCase][TitleCaseFunction]|Converts the specified string to title case (except for words that are entirely in uppercase, which are considered to be acronyms).|
[Trim][TrimFunction]|Removes leading and trailing white spaces or specified characters from a string.|
[UpperCase][UpperCaseFunction]|Converts all characters in a string to the upper case based on current culture.|
[ValueByIndex][ValueByIndexFunction]|Returns the value which exists at the specified index.|
[ValueByKey][ValueByKeyFunction]|Retrieves the value at the specified key in the input dictionary of string/object key-pairs.|                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      
[ValueType][ValueTypeFunction]|Returns the type of the supplied input object|
[Word][WordFunction]|Returns a word contained within a string, based on parameters describing the delimiter character to use and the word index to return.|
[WrapXPathFilter][WrapXPathFilterFunction]|Wraps the supplied XPath filter in the necessary XML to prepare for use in a criteria-based group or set definition.|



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
[ConvertNumberToListFunction]: https://github.com/Microsoft/MIMWAL/wiki/ConvertNumberToList-Function
[ConvertSIDToStringFunction]: https://github.com/Microsoft/MIMWAL/wiki/ConvertSIDToString-Function
[ConvertStringToGUIDFunction]: https://github.com/Microsoft/MIMWAL/wiki/ConvertStringToGUID-Function
[ConvertToBase64Function]: https://github.com/Microsoft/MIMWAL/wiki/ConvertToBase64-Function
[ConvertToBooleanFunction]: https://github.com/Microsoft/MIMWAL/wiki/ConvertToBoolean-Function
[ConvertToNumberFunction]: https://github.com/Microsoft/MIMWAL/wiki/ConvertToNumber-Function
[ConvertToStringFunction]: https://github.com/Microsoft/MIMWAL/wiki/ConvertToString-Function
[ConvertToUniqueIdentifierFunction]: https://github.com/Microsoft/MIMWAL/wiki/ConvertToUniqueIdentifier-Function
[CountFunction]: https://github.com/Microsoft/MIMWAL/wiki/Count-Function
[CreateSqlParameterFunction]: https://github.com/Microsoft/MIMWAL/wiki/CreateSqlParameter-Function
[CreateSqlParameter2Function]: https://github.com/Microsoft/MIMWAL/wiki/CreateSqlParameter2-Function
[CRFunction]: https://github.com/Microsoft/MIMWAL/wiki/CR-Function
[CRLFFunction]: https://github.com/Microsoft/MIMWAL/wiki/CRLF-Function
[DateTimeAddFunction]: https://github.com/Microsoft/MIMWAL/wiki/DateTimeAdd-Function
[DateTimeFormatFunction]: https://github.com/Microsoft/MIMWAL/wiki/DateTimeFormat-Function
[DateTimeFromFileTimeUTCFunction]: https://github.com/Microsoft/MIMWAL/wiki/DateTimeFromFileTimeUTC-Function
[DateTimeFromStringFunction]: https://github.com/Microsoft/MIMWAL/wiki/DateTimeFromString-Function
[DateTimeNowFunction]: https://github.com/Microsoft/MIMWAL/wiki/DateTimeNow-Function
[DateTimeSubtractFunction]: https://github.com/Microsoft/MIMWAL/wiki/DateTimeSubtract-Function
[DateTimeToFileTimeUTCFunction]: https://github.com/Microsoft/MIMWAL/wiki/DateTimeToFileTimeUTC-Function
[DateTimeUtcToLocalTimeFunction]: https://github.com/Microsoft/MIMWAL/wiki/DateTimeUtcToLocalTime-Function
[DivideFunction]: https://github.com/Microsoft/MIMWAL/wiki/Divide-Function
[EqFunction]: https://github.com/Microsoft/MIMWAL/wiki/Eq-Function
[EscapeDNComponentFunction]: https://github.com/Microsoft/MIMWAL/wiki/EscapeDNComponent-Function
[EvaluateExpressionFunction]: https://github.com/Microsoft/MIMWAL/wiki/EvaluateExpression-Function
[ExecuteSqlNonQueryFunction]: https://github.com/Microsoft/MIMWAL/wiki/ExecuteSqlNonQuery-Function
[ExecuteSqlScalarFunction]: https://github.com/Microsoft/MIMWAL/wiki/ExecuteSqlScalar-Function
[FirstFunction]: https://github.com/Microsoft/MIMWAL/wiki/First-Function
[FormatMultivaluedListFunction]: https://github.com/Microsoft/MIMWAL/wiki/FormatMultivaluedList-Function
[GenerateRandomPasswordFunction]: https://github.com/Microsoft/MIMWAL/wiki/GenerateRandomPassword-Function
[GreaterThanFunction]: https://github.com/Microsoft/MIMWAL/wiki/GreaterThan-Function
[IIFFunction]: https://github.com/Microsoft/MIMWAL/wiki/IIF-Function
[IndexByValueFunction]: https://github.com/Microsoft/MIMWAL/wiki/IndexByValue-Function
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
[ModFunction]: https://github.com/Microsoft/MIMWAL/wiki/Mod-Function
[MultiplyFunction]: https://github.com/Microsoft/MIMWAL/wiki/Multiply-Function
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
[ValueByKeyFunction]: https://github.com/Microsoft/MIMWAL/wiki/ValueByKey-Function
[ValueTypeFunction]: https://github.com/Microsoft/MIMWAL/wiki/ValueType-Function
[WordFunction]: https://github.com/Microsoft/MIMWAL/wiki/Word-Function
[WrapXPathFilterFunction]: https://github.com/Microsoft/MIMWAL/wiki/WrapXPathFilter-Function
[MIMWalFunctionsTable]: https://github.com/Microsoft/MIMWAL/wiki/Functions-Table
