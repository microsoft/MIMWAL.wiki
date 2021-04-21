### Overview
The **Update Resources** activity is the "bread and butter" activity of WAL. It is used to **update** MIM / FIM resources as well as **read** MIM / FIM resources to populate `WorkflowData` dictionary. This activity completely eliminates the need for the out-of-box Function Evaluator activity. The activity can update a collection of resources in a single expression.

The activity intelligently aggregates multiple updates into a single request per resource. It also issues update request(s) for a resource / attribute only when the resource / attribute is actually modified. If the target of any update is a collection of resources, all will get updated.

### Activity UI
![Update Resources - Activity UI](https://github.com/Microsoft/MIMWAL/wiki/images/ActivityUpdateResources01.png)

#### Activity Display Name

Optional. Name of the activity to be displayed on the MIM / FIM workflow designer.

#### Advanced Features

##### Query Resources

Optional. If this setting is selected, the activity can be configured to query resources which can be used in the update definitions as source value expressions or targets as well as in the activity execution condition and iteration. See [Query Resources][QueryResources] wiki for more information.

###### Queries

Required when "Query Resources" setting is selected. Specify one or more XPath queries which should be run by the activity. e.g.

| Key 			| XPath Filter					|
| :-----------	| :----------------------------	|
| Terminations 	| /Person[EmployeeStatus = 'T']	|

##### Activity Execution Condition

Optional. The condition which must be satisfied for execution of this activity's core task (i.e. make updates to the specified targets). This can be any WAL function expression resolving to a boolean value. See [Activity Execution Condition][AEC] wiki for more information.


##### Iteration

Optional. This is a lookup or function expression returning a collection of values to iterate over. e.g. `[//Delta/MembersToAdd/Added]`. The instance value can be referenced in update definitions using lookup with the `[//Value/..]` grammar. e.g. `[//Value/Manager]`. See [Iteration][Iteration] wiki for more information.

##### Request Actor

Required. The user under whose context all the child requests (updates) are submitted. Service Account (FIMService) is the default actor. See [Request Actor][RequestActor] wiki for more information.

##### Apply Authorization Policy

Optional. When this setting is selected, the child update requests will be subjected to any authorization MPRs configured. See [Apply Authorization Policy][ApplyAuthorizationPolicy] wiki for more information.

#### Updates

Required. Specify the updates to be performed by the activity. Lookups are used in the value expressions and are also used to represent target resources and attributes. Variables may also be specified as a target and then used in the value expression for subsequent update definitions. The "Allow Null" option enforces the deletion of target values when the source value expression resolves to a null value.

### Implementation Guidance

The Update Resources activity intelligently groups requests into the fewest possible number of new update requests. For instance, instructing Update Resources activity to update four attributes on the same target object will create a single update request in contrast to the four separate requests the four Function Evaluator activities would generate.  This intelligent request optimization saves processing and execution time by grouping multiple updates against the same object within a single request.  If there are multiple attributes on multiple objects being updated as part of a single Update Resources activity, the WAL will create a single request per resource as expected. Due to this optimization, the updates to a target attribute are not immediately available in subsequent update definitions. For example, consider the following update definitions:

<table> 
    <tr>
        <td colspan="3"><b>Updates</b></td>
    </tr>
    <tr>
        <td><b>Value Expression</b></td>
        <td><b>Target</b></td>
        <td><b>Allow Null</b></td>
    </tr>
    <tr>
        <td>"jsmith"</td>
        <td>[//Target/AccountName]</td>
        <td></td>
    </tr>
    <tr>
        <td>[//Target/AccountName]</td>
        <td>[//Target/MailNickname]</td>
        <td></td>
    </tr>
</table>

Also consider that before the activity executes the AccountName and MailNickname were both "johnsmith". In this case, since all the updates happen are effected at the end as a single update request per resource, the MailNickname attribute of the target will not be updated with the new AccountName of "jsmith", but with the old value of the AccountName attribute. Now here another optimization feature of the Update Resources activity comes into play. Since the old value of MailNickname is the same as new value proposed, this update definition will not be part of the issued request.

An elegant solution to solve this issue is using [Variables][Variables], as depicted in the revised update definitions below:

<table> 
    <tr>
        <td colspan="3"><b>Updates</b></td>
    </tr>
    <tr>
        <td><b>Value Expression</b></td>
        <td><b>Target</b></td>
        <td><b>Allow Null</b></td>
    </tr>
    <tr>
        <td>"jsmith"</td>
        <td>$NewAccountName</td>
        <td></td>
    </tr>
    <tr>
        <td>$NewAccountName</td>
        <td>[//Target/AccountName]</td>
        <td></td>
    </tr>
    <tr>
        <td>$NewAccountName</td>
        <td>[//Target/MailNickname]</td>
        <td></td>
    </tr>
</table>

To delete an existing target value, "Allow Null" check box must be checked.

When the Target of an update definition is a collection of objects, e.g. a `[//Target/xDirectReports]` lookup, all objects will be updated with the result of the source value expression specified in that definition.

If you have an action workflow that is triggered on the deletion of a resource, care must be taken not to access any attributes of the deleted resource. For a detailed implementation guidance please check [MIMWAL Issue #102](https://github.com/microsoft/MIMWAL/issues/102). 

Do not use this activity simply to do the job that could be done with coding classic management agent rules extensions. Running workflows to do attribute transformations is orders of magnitude slower than executing rules extensions code.

If you think you could avoid developing your own custom activity if a feature were added to WAL, please submit your feature suggestion using [New Issue][Issue] button.

When developing your own additional custom activity when you must, simplify the development by focusing on the business task at hand and let the Update Resources activity do all the FIM plumbing such as the grammar resolutions and resource lookups, prepare the input data for your activity and make any MIM / FIM resource updates for you. Use `WorkflowData` dictionary as a mechanism to get data into and out of your activity. See [Custom Activity Development][CustomActivityDevelopment] Wiki for more information.

### Examples

The following Update Resources activity strips a permanent leaver `[//Target]` of membership of all static groups:

<table>
    <tr>
        <td><b>Activity Display Name</b></td>
        <td colspan="2">Remove Permanent Leaver from All Static Groups </td>
    </tr>
    <tr>
        <td colspan="3"><b>Queries</b></td>
    </tr>
    <tr>
        <td><b>Key</b></td>
        <td colspan="2"><b>XPath Filter</b></td>
    </tr>
    <tr>
        <td>Groups</td>
        <td colspan="2">/Group[MembershipLocked = False and ExplicitMember = '[//Target]']</td>
    </tr>
    <tr>
        <td colspan="3"><b>Updates</b></td>
    </tr>
    <tr>
        <td><b>Value Expression</b></td>
        <td><b>Target</b></td>
        <td><b>Allow Null</b></td>
    </tr>
    <tr>
        <td>RemoveValues([//Target])</td>
        <td>[//Queries/Groups/ExplicitMember]</td>
        <td></td>
    </tr>
</table>

The following Update Resources activity submits an automated request to extend end-date for contractors by 6 months (which then triggers an authorization policy for seeking approval from manager):

<table>
    <tr>
        <td><b>Activity Display Name</b></td>
        <td colspan="2">Extend Contractor End-date</td>
    </tr>
    <tr>
        <td><b>Request Actor</b></td>
        <td colspan="2">Search by Account Name</td>
    </tr>
    <tr>
        <td><b>Actor Account Name</b></td>
        <td colspan="2">fim.automation.agent</td>
    </tr>
    <tr>
        <td><b>Apply Authorization Policy</b></td>
        <td colspan="2">True</td>
    </tr>
    <tr>
        <td><b>Value Expression</b></td>
        <td><b>Target</b></td>
        <td><b>Allow Null</b></td>
    </tr>
    <tr>
        <td>DateTimeAdd(DateTimeNow(), "180.00:00:00.0")</td>
        <td>[//Target/EmployeeEndDate]</td>
        <td></td>
    </tr>
</table>

[Issue]: https://github.com/Microsoft/MIMWAL/issues
[XPathSearchFilter]: https://github.com/Microsoft/MIMWAL/wiki/XPath-Search-Filter
[CustomActivityDevelopment]: https://github.com/Microsoft/MIMWAL/wiki/Custom-Activity-Development
[Variables]: https://github.com/Microsoft/MIMWAL/wiki/Variables
[QueryResources]: https://github.com/Microsoft/MIMWAL/wiki/Query-Resources
[Iteration]: https://github.com/Microsoft/MIMWAL/wiki/Iteration
[AEC]: https://github.com/Microsoft/MIMWAL/wiki/Activity-Execution-Condition
[RequestActor]: https://github.com/Microsoft/MIMWAL/wiki/Request-Actor
[ApplyAuthorizationPolicy]: https://github.com/Microsoft/MIMWAL/wiki/Apply-Authorization-Policy
