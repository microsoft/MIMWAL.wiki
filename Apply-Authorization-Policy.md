## Overview

The **Apply Authorization Policy** configuration of a WAL activity allows the (child) requests generated due to the execution of the activity to be subjected to any authorization MPRs configured.

By default, when a Create/Update/Delete request is made during the exectuion of a workflow, they are not subject to any authorization policies. When "Apply Authorization Policy" setting is set to true, the Create/Update/Delete request issued by the activity will be subject to any applicable AuthZ MPRs. The applicable AuthZ MPRs will be dependent on the details of the request and the identity of the requester as per the [Request Actor][RequestActor] configuration of the activity.

![Apply Authorization Policy](https://github.com/Microsoft/MIMWAL/wiki/images/AF-ApplyAuthorizationPolicy01.png)

When this setting is set to true, the WAL [Create Resource][CreateResourceActivity] activity will not be able to populate the `Resource ID` of the newly requested resource to the desired target storage (e.g. as a `WorkflowData` item) since the request will not be committed until the authorization is successfully complete.

## Supported Activities

* [Create Resource][CreateResourceActivity]
* [Delete Resources][DeleteResourcesActivity]
* [Update Resources][UpdateResourcesActivity]

## Implementation Guidance

The ability to apply authorization policy to requests originating within workflows allows you to support scenarios where you need to take actions (create subsequent requests) based on the content of the originating request to which you wish authorization to apply. This is sometimes also called as *Request Splitting*.

This setting is typically used in conjunction with the [Request Actor][RequestActor] configuration to trigger the AuthZ MPRs. 

## Examples

The following Update Resources activity submits an automated request to extend the end-date for contractors by 6 months that is subjected to a Manager Approval workflow. For an end-to-end implementation see [Automated Contractors End Date Extension with Approval](https://github.com/Microsoft/MIMWAL/wiki/Automated-Contractors-End-Date-Extension-with-Approval):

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
[RequestActor]: https://github.com/Microsoft/MIMWAL/wiki/Request-Actor