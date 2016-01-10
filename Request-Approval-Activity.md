### Overview

The **Request Approval** activity extends the Approval activity shipped with MIM / FIM to enable powerful WAL capabilities such as rich lookup grammar, dynamic / runtime lookup of all activity properties and conditional execution. 

> the most common cases for using this activity instead of the OOB one are these three:

> a) skip approval using 'Execution Condition' and have only 1 policy + 1 workflow instead of multiple ones

> b) dynamically query template names and send approval notification using approvers's preferred language

> c) dynamically set approval duration, e.g. 3 working days, calculating real duration due to holidays and weekends

### Activity UI
![Request Approval - Activity UI](https://github.com/Microsoft/MIMWAL/wiki/images/ActivityRequestApproval01.png)

#### Activity Display Name

Optional. Name of the activity to be displayed on the MIM / FIM workflow designer.

#### Activity Execution Condition

Optional. The condition which must be satisfied for execution of this activity's core task (i.e. create an approval request). This can be any WAL function expression resolving to a boolean value. e.g. `Not(Eq([//Requestor],[//Target/Manager]))`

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
        <td>/Set[DisplayName = 'All RSA Administrators']/ComputedMember</td>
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
        <td>/EmailTemplate[DisplayName='RSA SecureID Account Approval and Provisioning Email Template']</td>
    </tr>
    <tr>
        <td><b>Completed Approval Email Template</b></td>
        <td>/EmailTemplate[DisplayName='RSA SecureID Account Completed Approval Email Template']</td>
    </tr>
    <tr>
        <td><b>Rejected Request Email Template</b></td>
        <td>/EmailTemplate[DisplayName='RSA SecureID Account Rejected Request Email Template']</td>
    </tr>
    <tr>
        <td><b>Timed out Request Email Template</b></td>
        <td>/EmailTemplate[DisplayName='RSA SecureID Account Timed out Request Email Template']</td>
    </tr>
</table>

#### notes

You can create several approval templates and add a suffix with a language name, like `Default pending approval email template - en` and `Default pending approval email template - ru`

Then, if you have a preferred language populated in approver's profile, you simply specify the template as:

`/EmailTemplate[DisplayName='Default pending approval email template - [//WorkflowData/CalculatedApprover/PreferredLanguage]']`, assuming that `[//WorkflowData/CalculatedApprover]` contains a reference to approver and *PreferredLanguage* attribute contains either `en` or `ru` string values.