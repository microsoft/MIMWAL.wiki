### Overview

The **Request Approval** activity extends the Approval activity shipped with MIM / FIM to enable powerful WAL capabilities such as rich lookup grammar, dynamic / runtime lookup of all activity properties and conditional execution. 

> These capabilities make it possible to implement the following relatively common use cases very easily:
>
> * Skip approval using 'Activity Execution Condition' and a single policy and single workflow instead of what would otherwise need multiple policies and workflows.
> * Dynamically query template names and send approval notification using approver's preferred language.
> * Dynamically set approval duration / approval threshold, e.g. 3 **working** days, calculating real duration due to holidays and weekends
> * Dynamically require escalated approvers depending on the Job Title / HR Level of the first level approver.

### Activity UI
![Request Approval - Activity UI](https://github.com/Microsoft/MIMWAL/wiki/images/ActivityRequestApproval01.png)

#### Activity Display Name

Optional. Name of the activity to be displayed on the MIM / FIM workflow designer.

#### Activity Execution Condition

Optional. The condition which must be satisfied for execution of this activity's core task (i.e. create an approval request). This can be any WAL function expression resolving to a boolean value. e.g. `Not(Eq([//Requestor],[//Target/Manager]))`. See [Activity Execution Condition][AEC] wiki for more information.

#### Approvers

Required. This is a list of users and/or groups who can approve this request. Specify a search filter, a lookup or function expression or a ';' delimited list of email addresses. e.g. `[//Target/Manager]`.

#### Approval Threshold

Required. This is the number of approvers required. Specify a lookup or function expression or a number. The default is 1 approver.

#### Duration

Required. This is the number of days before escalation and time out. Specify a lookup or function expression or a number. The default is 7 days.

#### Escalated Approvers

Optional. The list of Users and / or groups who can approve this request after it has been escalated. Specify a search filter, a lookup or function expression or a ';' delimited list of email addresses. e.g. `[//Target/Manager/Manager]`.

#### Pending Approval Email Template

Required. The email template used to send email to approvers. Specify a search filter or a lookup or function expression. The default is: `/EmailTemplate[DisplayName='Default pending approval email template']`.

#### Pending Approval Escalation Email Template

Optional. The email template used to send email to escalated approvers. Specify a search filter or a lookup or function expression.

#### Completed Approval Email Template

Required. The email template used to send email to approvers to notify them that the approval is actioned. Specify a search filter or a lookup or function expression. The default is: `/EmailTemplate[DisplayName='Default completed approval email template']`.

#### Rejected Request Email Template

Required. The email template used to send email to the requestor to notify them that the request is rejected. Specify a search filter or a lookup or function expression. The default is: `/EmailTemplate[DisplayName='Default rejected request email template']`

#### Timed out Request Email Template

Required. The email template used to send email to the requestor to notify them that the request is timed out awaiting approval. Specify a search filter or a lookup or function expression. The default is: `/EmailTemplate[DisplayName='Default timed out request email template']`

### Implementation Guidance

The activity internally uses the Approval activity shipped with MIM / FIM to create the  approval request, so its core task of sending approval request is bound by the specifications, property validation and any other limitations of the OOB Approval activity.

### Examples

The following Request Approval activity sends the approval request to the members of "All RSA Administrators" set when the request is not from user's manager:

<table>
    <tr>
        <td><b>Activity Display Name</b></td>
        <td>Request Approval from RSA Admins</td>
    </tr>
    <tr>
        <td><b>Activity Execution Condition</b></td>
        <td>Not(Eq([//Requestor],[//Target/Manager]))</td>
    </tr>
    <tr>
        <td><b>Approvers</b></td>
        <td>/Set[DisplayName = '!All RSA Administrators']/ComputedMember</td>
    </tr>
    <tr>
        <td><b>Approval Threshold</b></td>
        <td>1</td>
    </tr>
    <tr>
        <td><b>Duration</b></td>
        <td>7</td>
    </tr>
    <tr>
        <td><b>Pending Approval Email Template</b></td>
        <td>/EmailTemplate[DisplayName='!RSA SecureID Account Approval and Provisioning Email Template']</td>
    </tr>
    <tr>
        <td><b>Completed Approval Email Template</b></td>
        <td>/EmailTemplate[DisplayName='!RSA SecureID Account Completed Approval Email Template']</td>
    </tr>
    <tr>
        <td><b>Rejected Request Email Template</b></td>
        <td>/EmailTemplate[DisplayName='!RSA SecureID Account Rejected Request Email Template']</td>
    </tr>
    <tr>
        <td><b>Timed out Request Email Template</b></td>
        <td>/EmailTemplate[DisplayName='!RSA SecureID Account Timed out Request Email Template']</td>
    </tr>
</table>

The following Request Approval activity sends the approval request to the requestor's manager in their preferred language if it's populated else in English:

<table>
    <tr>
        <td><b>Activity Display Name</b></td>
        <td>Request Approval from RSA Admins</td>
    </tr>
    <tr>
        <td><b>Approvers</b></td>
        <td>[//Requestor/Manager]</td>
    </tr>
    <tr>
        <td><b>Approval Threshold</b></td>
        <td>1</td>
    </tr>
    <tr>
        <td><b>Duration</b></td>
        <td>7</td>
    </tr>
    <tr>
        <td><b>Pending Approval Email Template</b></td>
        <td>/"EmailTemplate[DisplayName='!RSA SecureID Account Approval and Provisioning Email Template - " + IIF(IsPresent([//Requestor/Manager/xPreferredLanguage], [//Requestor/Manager/xPreferredLanguage], "en")) + "']"</td>
    </tr>
    <tr>
        <td><b>Completed Approval Email Template</b></td>
        <td>/"EmailTemplate[DisplayName='!RSA SecureID Account Completed Approval Email Template - " + IIF(IsPresent([//Requestor/Manager/xPreferredLanguage], [//Requestor/Manager/xPreferredLanguage], "en")) + "']"</td>
    </tr>
    <tr>
        <td><b>Rejected Request Email Template</b></td>
        <td>/"EmailTemplate[DisplayName='!RSA SecureID Account Rejected Request Email Template - " + IIF(IsPresent([//Requestor/xPreferredLanguage], [//Requestor/xPreferredLanguage], "en")) + "']"</td>
    </tr>
    <tr>
        <td><b>Timed out Request Email Template</b></td>
        <td>/"EmailTemplate[DisplayName='!RSA SecureID Account Timed out Request Email Template - " + IIF(IsPresent([//Requestor/xPreferredLanguage], [//Requestor/xPreferredLanguage], "en")) + "']"</td>
    </tr>
</table>

> Note: The above example requires that templates for all possible preferred languages are mandatorily configured, so this example is more of academic nature. To handle defaults in a much more robust way, a production implementation is likely to use a [Update Resources][UpdateResourcesActivity] activity to populate email templates in `WorkflowData` dictionary that this activity will consume.

[UpdateResourcesActivity]: https://github.com/Microsoft/MIMWAL/wiki/Update-Resources-Activity
[AEC]: https://github.com/Microsoft/MIMWAL/wiki/Activity-Execution-Condition
