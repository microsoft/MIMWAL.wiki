## What are Lookups?

## Lookup Parameters

* Approvers
* ComparedRequest
* Delta
* Effective
* Request
* Queries
* Requestor
* RequestParameter
* Target
* Value
* WorkflowData

**Note:**  Variables ($VariableName) are not used in Lookups

### Approvers

#### Description

Returns a list of all approvers for the current request, in order of the date/time at which they approved it.

#### Notes

#### Examples

* [//Approvers]
* [//Approvers/DisplayName]
* [//Approvers/Manager/DisplayName]

### ComparedRequest

#### Description
This parameter is used with the Verify Requests activity when doing request conflict identification.  It is used when specifying a match condition and refers to the request currently being evaluated.  The parameter behaves exactly like the [//Request] parameter, with additional support for the [//ComparedRequest/Delta] grammar which gives access to the request parameters of the compared request.

#### Notes

#### Examples
* [//ComparedRequest]
* [//ComparedRequest/Creator/DisplayName]
* [//ComparedRequest/Delta/DisplayName]
* [//ComparedRequest/Delta/Manager/DisplayName]

### Delta

#### Description
The WAL offers full support for the delta parameter and leverages it to provide access to request parameter data.  Any attribute populated/modified by a request can be accessed via the delta lookup.  Additionally, modifications to any multivalued attribute can be accessed using the [//Delta/Attribute/Added] and [//Delta/Attribute/Removed] grammar.

#### Notes

#### Examples
* [//Delta/DisplayName]
* [//Delta/Manager]
* [//Delta/Manager/DisplayName]
* [//Delta/ExplicitMember/Added]
* [//Delta/ExplicitMember/Removed]
* [//Delta/ExplicitMember/Added/DisplayName]
* [//Delta/ExplicitMember/Removed/DisplayName]
* [//Delta/ExplicitMember/Added/Manager/DisplayName]
* [//Delta/ExplicitMember/Removed/Manager/CostCenter/CostCenterCode]



### Effective

#### Description
When running an activity in an authorization workflow, effective will return the value of an attribute after the request is committed. If the attribute was changed as part of the request, this will match its Delta equivalent.  If not, it will match its Target equivalent.  When running in an action workflow, Effective will always match Target.

#### Notes

#### Examples
* [//Effective]
* [//Effective/DisplayName]
* [//Effective/Manager/DisplayName]
* [//Effective/Manager/Manager/DisplayName]

### Queries

#### Description
For activities with built-in query capabilities, this lookup parameter is used to access the results of specified queries. Queries are run once and then accessible within the context of the parent activity.

#### Notes
#### Examples
* [//Queries/Key]
* [//Queries/Key/DisplayName]
* [//Queries/Key/Manager/DisplayName]

### Request

#### Description

Resolution behavior is similar to FIM's native behavior, with added support for deep resolution against multivalued reference values.

#### Notes
#### Examples
* [//Request]
* [//Request/CreatedDate]
* [//Request/Creator/DisplayName]
* [//Request/Creator/Manager/DisplayName]
* [//Request/RequestParameter]
 
### Requestor
#### Description

Resolution behavior is similar to MIM's native behavior, with added support for deep resolution against multivalued reference values.

#### Notes

#### Examples
* [//Requestor]
* [//Requestor/DisplayName]
* [//Requestor/Manager/DisplayName]

### RequestParameter
#### Description
Resolution behavior is identical to MIM's native behavior. Only AllChangesAuthorizationTable and AllChangesActionTable are valid lookups.

#### Notes

#### Examples
* [//RequestParameter/AllChangesAuthorizationTable]
* [//RequestParameter/AllChangesActionTable]

### Target
#### Description
Resolution behavior is similar to MIM's native behavior, with added support for deep resolution against multivalued reference values.

#### Notes

#### Examples
* [//Target]
* [//Target/DisplayName]
* [//Target/Manager/DisplayName]
* [//Target/Manager/Manager/DisplayName]
* [//Target/ExplicitMember/DisplayName]
* [//Target/ExplicitMember/Manager/DisplayName]

### WorkflowData
#### Description
Resolution behavior is similar to MIM's native behavior, with added support for deep resolution against multivalued and single-valued reference values.

#### Notes

#### Examples
* [//WorkflowData/Key]
* [//WorkflowData/Key/DisplayName]
* [//WorkflowData/Key/Manager/DisplayName]

### Lookup Chart
| Parameter | Examples | Notes |
| Request | |
| Requestor |  |
| WorkflowData | [//WorkflowData/Key][//WorkflowData/Key/DisplayName][//WorkflowData/Key/Manager/DisplayName] |    |