### Overview

The **Create Resource** activity is used to create new resources in MIM / FIM. It implements the Conflict Detection features so that creation of duplicate objects can be avoided. It also allows the publication of the Resource ID which makes it a snap to store a reference to the newly created object in order to maintain a forward-link or back-link to the new object.

### Activity UI
![Create Resource - Activity UI](https://github.com/Microsoft/MIMWAL/wiki/images/ActivityCreateResource01.png)

#### Activity Display Name

Optional. Name of the activity to be displayed on the MIM / FIM workflow designer.

#### Resource Type

Required. The type of the resource to be created.

#### Advanced Features

##### Query Resources

Optional. If this setting is selected, the activity can be configured to query resources which can be used in the attribute population as source value expressions as well as in the activity execution condition and iteration. See [Query Resources][QueryResources] wiki for more information.

###### Queries

Required when "Query Resources" setting is selected. Specify one or more [XPath Search Filter][XPathSearchFilter] queries which should be run by the activity. e.g.

| Key 			| XPath Filter					|
| :-----------	| :----------------------------	|
| GroupOwner 	| /Group[DisplayName = '[//Target/OfficeLocation] Administrators']|

##### Activity Execution Condition

Optional. The condition which must be satisfied for execution of this activity's core task (i.e. create specified resource(s)). This can be any WAL function expression resolving to a boolean value. e.g. `Eq(Count([//Queries/GroupOwner]),0)`. See [Activity Execution Condition][AEC] wiki for more information.

##### Iteration

Optional. This is a lookup or function expression returning a collection of values to iterate over. Use of iteration disables publication of created resource Id ("Target for Created Resource ID") and conflicting resource Id ("Target for Conflicting Resource ID") to the specified target lookups. See [Iteration][Iteration] wiki for more details.

##### Request Actor

Required. The user under whose context all the child requests (create requests) are submitted. Service Account (FIMService) is the default actor. See [Request Actor][RequestActor] wiki for more information.

##### Apply Authorization Policy

Optional. When this setting is selected, the child update requests will be subjected to any authorization MPRs configured. See [Apply Authorization Policy][ApplyAuthorizationPolicy] wiki for more information.

##### Target for Created Resource ID

Optional. This is a lookup for an attribute or `WorkflowData` dictionary key to publish the `ObjectID` of the newly created resource. This makes it a snap to store a reference to the newly created object in order to maintain a forward-link or back-link to the new object.

##### Check for Conflict

Optional. If this setting is selected, the activity will search for a conflicting resource before creating the new resource. 

##### Conflict Resource Search Filter

Required when "Check for Conflict" setting is selected. Specify the [XPath Search Filter][XPathSearchFilter] that will return any conflicting resource. e.g. `/Group[DisplayName = 'All [//Target/OfficeLocation] Users']`.

##### Target for Conflicting Resource ID

Optional. This is a lookup for an attribute or `WorkflowData` dictionary key to publish the `ObjectID` of the conflicting resource identified.

##### Fail on Conflict

Optional. If this setting is selected, the activity will generate an error when a conflict is identified.

##### Attribute Population

Required. Specify how attributes are to be populated on the new resource. Lookups are used in value expressions, but an attribute name must be specified as the target. Variables may also be specified as a target and then used in the value expression for subsequent definitions.

### Implementation Guidance

Use a [Verify Request][VerifyRequestActivity] activity prior to a Create Resource activity to ensure the resulting object will not result in a duplicate. While the Create Resource activity can detect conflicts, it cannot fail the request during the authorization phase with a *configurable* error and alert the user to the error like [Verify Request][VerifyRequestActivity] activity can.

During attribute population, ensure that all required attributes are specified or the request will fail with a PostProcessingError since the Create request will fail.

While the activity supports iteration, it is best to refrain from creating more than one resource in a single activity as it disables publication of created resource Id ("Target for Created Resource ID") and conflicting resource Id ("Target for Conflicting Resource ID") typically needed in the logic of downstream activities in the workflow.

### Examples

The following Create Resource activity creates a dynamic group for all users when a new office location is added in the system. It also assigns as the Owner of the group a corresponding Location Administrator static group (which is created using a separate Create Resource activity as a prior step in the workflow):

<table>
    <tr>
        <td><b>Activity Display Name</b></td>
        <td>Create Locational Security Groups</td>
    </tr>
    <tr>
        <td><b>Resource Type</b></td>
        <td>Group</td>
    </tr>
    <tr>
        <td colspan="2"><b>Queries</b></td>
    </tr>
    <tr>
        <td><b>Key</b></td>
        <td><b>XPath Filter</b></td>
    </tr>
    <tr>
        <td>GroupOwner</td>
        <td>/Group[DisplayName = '[//Target/OfficeLocation] Administrators']</td>
    </tr>
    <tr>
        <td><b>Target for Created Resource ID</b></td>
        <td>[//WorkflowData/OfficeLocationUserGroupID]</td>
    </tr>
    <tr>
        <td><b>Check for Conflict</b></td>
        <td>True</td>
    </tr>
    <tr>
        <td><b>Conflict Resource Search Filter</b></td>
        <td>/Group[DisplayName = 'All [//Target/OfficeLocation] Users']</td>
    </tr>
    <tr>
        <td><b>Target for Conflicting Resource ID</b></td>
        <td>[//WorkflowData/OfficeLocationUserGroupID]</td>
    </tr>
    <tr>
        <td><b>Fail on Conflict</b></td>
        <td>False</td>
    </tr>
    <tr>
        <td colspan="2"><b>Attribute Population</b></td>
    </tr>
    <tr>
        <td><b>Value Expression</b></td>
        <td><b>Target</b></td>
    </tr>
    <tr>
        <td>"All " + [//Target/OfficeLocation] + " Users"</td>
        <td>$DisplayName</td>
    </tr>
    <tr>
		<td>$DisplayName</td>
		<td>DisplayName</td>
    </tr>
    <tr>
		<td>RegexReplace($DisplayName,"[^A-Za-z0-9-]","")</td>
		<td>AccountName</td>
    </tr>
    <tr>
		<td>"Contoso"</td>
		<td>Domain</td>
    </tr>
    <tr>
		<td>WrapXPathFilter("/Person[OfficeLocation= '"+[//Target/OfficeLocation]+"']")</td>
		<td>Filter</td>
    </tr>
    <tr>
		<td>[//Queries/GroupOwner]</td>
		<td>Owner</td>
    </tr>
    <tr>
		<td>First([//Queries/GroupOwner])</td>
		<td>DisplayedOwner</td>
    </tr>
    <tr>
		<td>"true"</td>
		<td>MembershipLocked</td>
    </tr>
    <tr>
		<td>"None"</td>
		<td>MembershipAddWorkflow</td>
    </tr>
    <tr>
		<td>"Universal"</td>
		<td>Scope</td>
    </tr>
    <tr>
		<td>"Security"</td>
		<td>Type</td>
    </tr>
</table>

> FIM / MIM (default) UI only allows users to be assigned as the owners of a group. With workflow it is possible to assign groups as the owners of a group.

[VerifyRequestActivity]: https://github.com/Microsoft/MIMWAL/wiki/Verify-Request-Activity
[XPathSearchFilter]: https://github.com/Microsoft/MIMWAL/wiki/XPath-Search-Filter
[QueryResources]: https://github.com/Microsoft/MIMWAL/wiki/Query-Resources
[Iteration]: https://github.com/Microsoft/MIMWAL/wiki/Iteration
[AEC]: https://github.com/Microsoft/MIMWAL/wiki/Activity-Execution-Condition
[RequestActor]: https://github.com/Microsoft/MIMWAL/wiki/Request-Actor
[ApplyAuthorizationPolicy]: https://github.com/Microsoft/MIMWAL/wiki/Apply-Authorization-Policy
