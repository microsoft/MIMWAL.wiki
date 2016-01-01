# Complex approval scenario using an approval matrix and approval delegation

## Problem definition

Let's say, you get a request from your customer to implement an approval workflow using a matrix as no one wants to populate primary and secondary approver fields for 50k role objects on MIM portal. Even using a script it is not something one wants to do.

Later, you receive a matrix like this:

| Organization | System (mandant) | Role name. Prefix | Role name. Suffix | Role description | Owner | Co-owner |
| --- | --- | --- | --- | --- | --- | --- |
| Contoso | BI2(200) | ZCO | 7700 | Control | Head of the finance division | Head of the finance department, finance division |
| Litware | RT2(700) | ZSD | \* | Sales | Head of the services sales division | Deputy head of the service sales department, services sales division |
| Litware | HR2(700), HA3(300) | ZHR | \* | Human capital management | Head of the HCM division | Head of the motivation department, HCM division |
| All | All systems | SM3 | \* | SAP Solution Manager | Head of the application support department |   |

… and another 5 pages of this table.

Question: how would you do this? Find a person on a portal and assign primary and secondary approvers for each 50k roles? Extend a group object and store an approver department and job title for each 50k roles?

Answer: you use MIM WAL with its Update Resource, Verify Request and Request Approval activities. You want to use its conditional execution, iteration, query and all other feature it provides.

## Proposed approach

1. Extend the role/group object and add ApprovalType string attribute to define an approval workflow: matrix, regular or none.
2. Create a custom object type ApprovalMatrix to hold approval definitions from the table above
3. Create your own authorization workflow

## Implementation steps

### Custom attributes on group object

Add 2 attributes to the group object

`Application` – a reference for a parent application

`Approval Type` – to specify an approval workflow

RegExp: `^(ApprovalMatrix|ApplicationOwner|PermissionOwner|RoleOwner|None)?$`

As a result, your group object will look like this

### Custom object type

Create new object type: `ApprovalMatrix` as depicted below, where `\*Department` attributes are references to SAP Division objects (some standard attributes are not shown)

### Fill approval matrix

