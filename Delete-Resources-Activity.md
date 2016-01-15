### Overview

The **Delete Resources** activity is used to delete one or more resources in MIM / FIM.

### Activity UI

![Delete Resources - Activity UI](https://github.com/Microsoft/MIMWAL/wiki/images/ActivityDeleteResources01.png)

#### Activity Display Name

Optional. Name of the activity to be displayed on the MIM / FIM workflow designer.

#### Target for Deletion

Required. Specifies how the activity will identify the target(s) for deletion. The possible values are:

* Use Workflow Target
* Resolve Target(s)
* Search for Target(s)

The default is "Use Workflow Target" which represents that target of the current request (i.e. `[//Target]`).

##### Target Lookup

Required when "Resolve Target(s)" option is selected for Target for Deletion. Specify the lookup expression that will identify the targets for deletion e.g. `[//Target/OwnedAccounts]`.

##### Target Search Filter

Required when "Search for Target(s)" option is selected for Target for Deletion. Specify the XPath search filter that will return the target(s) for deletion. e.g. `/Group[BackLink = '[//Target/ObjectID]']`.

#### Advanced Features

##### Activity Execution Condition

Optional. The condition which must be satisfied for execution of this activity's core task (i.e. delete specified resource(s)). This can be any WAL function expression resolving to a boolean value.

##### Iteration

Optional. This is a lookup or function expression returning a collection of values to iterate over. See [Iteration](https://github.com/Microsoft/MIMWAL/wiki/Activity-Advanced-Features) wiki for more details.

##### Request Actor

Required. The user under whose context all the child requests (updates) are submitted. The possible values are:

* Service Account
* Requestor
* Resolve From Expression
* Search by Account Name

Service Account (FIMService) is the default actor.

###### Actor Expression

Required when "Resolve From Expression" option is selected for Request Actor. Specify a lookup or function expression which will resolve to the desired actor.

###### Actor Account Name 

Required when "Search by Account Name" option is selected for Request Actor. Specify a account name of the desired actor. The domain name can optionally be specified using the Domain\AccountName syntax.

##### Apply Authorization Policy

Optional. When this setting is selected, the child delete requests will be subjected to any authorization MPRs configured.

### Implementation Guidance

Thoroughly test your activity before deploying into production especially if it's identifying the targets for deletion using a lookup expression or a search filter as it can cause unintended mass deletions. Using this activity in conjunction with an approval workflow is highly recommended.

### Examples

The following Delete Resources activity deletes the expired group (current request target) (when it transitions into an "Expired Groups" set):

<table>
    <tr>
        <td><b>Activity Display Name</b></td>
        <td>Delete Expired Groups</td>
    </tr>
    <tr>
        <td><b>Target for Deletion</b></td>
        <td>Use Workflow Target</td>
    </tr>
</table> 

The following Delete Resources activity deletes all the accounts owned by the user (when the user is deleted).

<table>
    <tr>
        <td><b>Activity Display Name</b></td>
        <td>Delete All Accounts Owned by User</td>
    </tr>
    <tr>
        <td><b>Target for Deletion</b></td>
        <td>Resolve Target(s)</td>
    </tr>
    <tr>
        <td><b>Target Lookup</b></td>
        <td>[//Target/xOwnedAccounts]</td>
    </tr>
</table>

> This will be AuthZ workflow activity when the deletion request is end-user driven or the first action workflow activity in the user deletion workflow if deletion is due to set transition. In either cases, the child accounts are deleted first and then the parent account.

The following Delete Resources activity deletes all the groups owned by the user (when the user is deleted):

<table>
    <tr>
        <td><b>Activity Display Name</b></td>
        <td>Delete All Groups Owned by User</td>
    </tr>
    <tr>
        <td><b>Target for Deletion</b></td>
        <td>Search for Target(s)</td>
    </tr>
    <tr>
        <td><b>Target Search Filter</b></td>
        <td>/Group[DisplayedOwner = '[//Target/ObjectID]']</td>
    </tr>
</table>
 
> This will be AuthZ workflow activity when the deletion request is end-user driven or the first action workflow activity in the user deletion workflow if deletion is due to set transition. In either cases, the owned groups are deleted first and then the parent owner.