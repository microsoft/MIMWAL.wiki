### Overview

WAL functions enable you to modify attribute values prior to flowing them to a target in a value expression or when defining a XPath search filter. Each function can be grouped into one or more of the following categories. 

> A listing of functions in alphabetical order can be found here [MIMWAL Functions Table][MIMWalFunctionsTable].

### Conversion Functions

* [ConvertFromBase64][ConvertFromBase64Function]
* [ConvertSIDToString][ConvertSIDToStringFunction]
* [ConvertStringToGUID / ConvertToGUID][ConvertStringToGUIDFunction]
* [ConvertToBase64][ConvertToBase64Function]
* [ConvertToBoolean][ConvertToBooleanFunction]
* [ConvertToNumber][ConvertToNumberFunction]
* [ConvertToString][ConvertToStringFunction]
* [ConvertToUniqueIdentifier][ConvertToUniqueIdentifierFunction]
* [DateTimeFromFileTimeUTC][DateTimeFromFileTimeUTCFunction]
* [DateTimeToFileTimeUTC][DateTimeToFileTimeUTCFunction]

### DateTime Functions

* [After][AfterFunction]
* [Before][BeforeFunction]
* [DateTimeAdd][DateTimeAddFunction]
* [DateTimeFormat][DateTimeFormatFunction]
* [DateTimeFromFileTimeUTC][DateTimeFromFileTimeUTCFunction]
* [DateTimeNow][DateTimeNowFunction]
* [DateTimeSubtract][DateTimeSubtractFunction]
* [DateTimeToFileTimeUTC][DateTimeToFileTimeUTCFunction]

### Directory Functions

* [EscapeDNComponent][EscapeDNComponentFunction]

### Inspection Functions

* [After][AfterFunction]
* [And][AndFunction]
* [Before][BeforeFunction]
* [Contains][ContainsFunction]
* [Eq][EqFunction]
* [GreaterThan][GreaterThanFunction]
* [IsPresent][IsPresentFunction]
* [LessThan][LessThanFunction]
* [Not][NotFunction]
* [Or][OrFunction]
* [ParametersContain][ParametersContainFunction]
* [RegexMatch][RegexMatchFunction]
* [ValueType][ValueTypeFunction]

### Math Functions

* [Add][AddFunction]
* [BitAnd][BitAndFunction]
* [BitNot][BitNotFunction]
* [BitOr][BitOrFunction]
* [RandomNum][RandomNumFunction]
* [Subtract][SubtractFunction]

### Multi-valued Functions

* [ConcatenateMultivaluedString][ConcatenateMultivaluedStringFunction]
* [ConvertToUniqueIdentifier][ConvertToUniqueIdentifierFunction]
* [Count][CountFunction]
* [InsertValues][InsertValuesFunction]
* [First][FirstFunction]
* [Last][LastFunction]
* [ParametersList][ParametersListFunction]
* [ParametersTable][ParametersTableFunction]
* [ParameterValue][ParameterValueFunction]
* [ParameterValueAdded][ParameterValueAddedFunction]
* [ParameterValueRemoved][ParameterValueRemovedFunction]
* [RemoveDuplicates][RemoveDuplicatesFunction]
* [RemoveValues][RemoveValuesFunction]
* [SortList][SortListFunction]
* [ValueByIndex][ValueByIndexFunction]

### Program Flow Functions

* [IIF][IIFFunction]

### Text Functions

* [Concatenate][ConcatenateFunction]
* [CRLF][CRLFFunction]
* [EvaluateExpression][EvaluateExpressionFunction]
* [GenerateRandomPassword][GenerateRandomPasswordFunction]
* [Left][LeftFunction]
* [LeftPad][LeftPadFunction]
* [Length][LengthFunction]
* [LowerCase][LowerCaseFunction]
* [LTrim][LTrimFunction]
* [Mid][MidFunction]
* [NormalizeString][NormalizeStringFunction]
* [Null][NullFunction]
* [ProperCase][ProperCaseFunction]
* [RegexMatch][RegexMatchFunction]
* [RegexReplace][RegexReplaceFunction]
* [ReplaceString][ReplaceStringFunction]
* [Right][RightFunction]
* [RightPad][RightPadFunction]
* [RTrim][RTrimFunction]
* [SplitString][SplitStringFunction]
* [TitleCase][TitleCaseFunction]
* [Trim][TrimFunction]
* [UpperCase][UpperCaseFunction]
* [Word][WordFunction]
* [WrapXPathFilter][WrapXPathFilterFunction]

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

