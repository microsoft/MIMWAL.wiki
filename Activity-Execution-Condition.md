## Overview

The **Activity Execution Condition** configuration of a WAL activity defines a criteria which must be satisfied for execution of this activity's *core task*.  The *core task* of [Update Resources][UpdateResourcesActivity] activity is to make updates, that of [Run PowerShell Script][RunPowerShellScriptActivity] activity is to execute PowerShell scripts and so on. 

![Activity Execution Condition](https://github.com/Microsoft/MIMWAL/wiki/images/AF-AEC01.png)

This Activity Execution Condition can be any WAL function expression resolving to a boolean value. If the expression resolves to a true value, the *core task* of the Activity is executed. Otherwise the *core task* is skipped, while any *non-core / supporting configuration* may still be processed.

## Supported Activities

* [Add Delay][AddDelayActivity]
* [Create Resource][CreateResourceActivity]
* [Delete Resources][DeleteResourcesActivity]
* [Generate Unique Value][GenerateUniqueValueActivity]
* [Request Approval][RequestApprovalActivity]
* [Run PowerShell Script][RunPowerShellScriptActivity]
* [Send Email Notification][SendEmailNotificationActivity]
* [Update Resources][UpdateResourcesActivity]
* [Verify Request][VerifyRequestActivity]

## Implementation Guidance

It should be noted that the processing of a WAL activity happens in the order hinted by the UI elements. Hence those activities that are configured to use [Query Resources][QueryResources] capability, will execute the configured queries first regardless of activity's execution condition and so care must be taken to ensure that the query expressions configured result in a well-formed [XPath Search Filter][XPathSearchFilter] dialect syntax under all data conditions. Since the queries are executed before Activity Execution Condition is evaluated, the query results are available for evaluation in the Activity Execution Condition itself, if required. A great example that demonstrates this guidance to skip processing deleted resource correctly is mentioned in [MIMWAL Issue #102](https://github.com/microsoft/MIMWAL/issues/102)

## Examples

### Execute the activity only when the requester is not the manager

<table>
    <tr>
        <td><b>Activity Execution Condition</b></td>
        <td>Not(Eq([//Requestor], [//Target/Manager]))</td>
    </tr>
</table>

### Execute the activity only for resources that are not deleted

Please see **[MIMWAL Issue #102](https://github.com/microsoft/MIMWAL/issues/102)**


[AddDelayActivity]: https://github.com/Microsoft/MIMWAL/wiki/Add-Delay-Activity
[CreateResourceActivity]: https://github.com/Microsoft/MIMWAL/wiki/Create-Resource-Activity
[DeleteResourcesActivity]: https://github.com/Microsoft/MIMWAL/wiki/Delete-Resources-Activity
[GenerateUniqueValueActivity]: https://github.com/Microsoft/MIMWAL/wiki/Generate-Unique-Value-Activity
[RequestApprovalActivity]: https://github.com/Microsoft/MIMWAL/wiki/Request-Approval-Activity
[RunPowerShellScriptActivity]: https://github.com/Microsoft/MIMWAL/wiki/Run-PowerShell-Script-Activity
[SendEmailNotificationActivity]: https://github.com/Microsoft/MIMWAL/wiki/Send-Email-Notification-Activity
[UpdateResourcesActivity]: https://github.com/Microsoft/MIMWAL/wiki/Update-Resources-Activity
[VerifyRequestActivity]: https://github.com/Microsoft/MIMWAL/wiki/Verify-Request-Activity
[QueryResources]: https://github.com/Microsoft/MIMWAL/wiki/Query-Resources
[XPathSearchFilter]: https://github.com/Microsoft/MIMWAL/wiki/XPath-Search-Filter
