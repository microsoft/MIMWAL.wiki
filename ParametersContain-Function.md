### Syntax
    ParametersContain(requestparameters:List<RequestParameter>, attribute:string)
### Return Type
Boolean
### Description
When supplied the request parameters for a request (for example, [//Request/RequestParameter]) and an attribute name, returns a Boolean value indicating if the attribute was modified by the request.
### Usage Scenarios
### Notes
### Supported Version
### Examples
    ParametersContain([//Request/RequestParameter], "AccountName")