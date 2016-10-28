## Overview

The **Request Actor** configuration of a WAL activity defines the user under whose context all the child requests (create/update/delete actions) are submitted. The possible values are:

* Service Account
* Requestor
* Resolve From Expression
* Search by Account Name

Service Account (FIMService) is the default actor.

![Request Actor - Service Account](https://github.com/Microsoft/MIMWAL/wiki/images/AF-RequestActor01.png)

When Request Actor is selected as **Resolve From Expression**, the **Actor Expression** must be supplied. The actor expression can be any valid WAL lookup or function expression that will resolve to the desired actor.

![Request Actor - Resolve From Expression](https://github.com/Microsoft/MIMWAL/wiki/images/AF-RequestActor02.png)

When Request Actor is selected as **Search by Account Name**, the **Actor Account Name** must be supplied. The actor account name is the value of the *accountName* attribute  of the actor resource. For disambiguation, if the domain of the actor must be specified, then the format expected is domain\accountName.

![Request Actor - Search by Account Name](https://github.com/Microsoft/MIMWAL/wiki/images/AF-RequestActor03.png)

## Supported Activities

* [Create Resource][CreateResourceActivity]
* [Delete Resources][DeleteResourcesActivity]
* [Update Resources][UpdateResourcesActivity]

## Implementation Guidance

The **Request Actor** configuration is typically used in conjunction with [Apply Authorization Policy][ApplyAuthorizationPolicy] setting to implement an appropriate authorisation workflow that would otherwise be not possible to implement if the requests are due to system generated events e.g. set transitions or updates due to sync engine.

## Examples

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

[CreateResourceActivity]: https://github.com/Microsoft/MIMWAL/wiki/Create-Resource-Activity
[DeleteResourcesActivity]: https://github.com/Microsoft/MIMWAL/wiki/Delete-Resources-Activity
[UpdateResourcesActivity]: https://github.com/Microsoft/MIMWAL/wiki/Update-Resources-Activity
[QueryResources]: https://github.com/Microsoft/MIMWAL/wiki/Query-Resources
[ApplyAuthorizationPolicy]: https://github.com/Microsoft/MIMWAL/wiki/Apply-Authorization-Policy
