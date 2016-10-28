## Overview

The **Iteration** feature is similar to a ForEach loop construct allowing the activity to iterate over a collection of values and take action on or utilise each of those elements in the collection one at a time in the group of value expressions defined for the activity.

![Iteration](https://github.com/Microsoft/MIMWAL/wiki/images/AF-Iteration01.png)

The instance value can be referenced in the group of value expressions defined for the activity using the [[//Value/...]][ValueLookup] lookups.

To break out of the iteration loop when continuing the iteration till end is not required or not desirable, set the special variable `$__BREAK_ITERATION__` to `true` (or 1).

Prior to build v2.16.0710.0, during each iteration only the expressions using `[//Value/...]` lookups were re-evaluated for updated values. As of build v2.16.0710.0, the expressions using `[//WorkflowData/..]` lookups are also re-evaluated for updated values in each iteration. This implementation now allows a `WorkflowData` value stored in a one iteration to be accessible for further evaluation and manipulation in the next iteration. e.g. using this enhancement, it is now possible to "traversing a reference hierarchy" to reach a level meeting a specified criteria and then terminate the iteration in these activities using Iteration capability.

## Supported Activities

* [Create Resource][CreateResourceActivity]
* [Delete Resources][DeleteResourcesActivity]
* [Update Resources][UpdateResourcesActivity]

## Implementation Guidance

While the Iteration feature is conceptually similar to a ForEach loop, it is not expected to be used to loop over more than a handful of times even though there is no hard-coded upper limit on the maximum number of iterations.

As of build v2.16.0130.0, WAL supports defining a collection of queries in the [Query Resources][QueryResources] configuration of the supporting activities. Depending on the use case, it may be elegant and more performant to use a query collection than the iteration feature.

## Examples

### Iterating over Members being added to a group

Using an Update Resources activity for the Iteration Collection, specify [//Delta/ExplicitMember/Added] to get the resources which are being added in the current request.

Then for each [//Value] in the collection, determine if it is a User and not a Group or other resource type.  If it is a User, then added it to the WorkflowData value to be used by other child activities.

<table>
    <tr>
        <td><b>Activity Display Name</b></td>
        <td colspan="2">Get Users being added to the Group</td>
    </tr>
    <tr>
        <td><b>Iteration</b></td>
        <td colspan="2">[//Delta/ExplicitMember/Added]</td>
    </tr>
    <tr>
        <td><b>Value Expression</b></td>
        <td><b>Target</b></td>
        <td><b>Allow Null</b></td>
    </tr>
    <tr>
        <td>IIF(Eq([//Value/ObjectType], "Person"),InsertValues([//Value]),Null())</td>
        <td>[//WorkflowData/UsersAdded]</td>
        <td></td>
    </tr>
</table>

[CreateResourceActivity]: https://github.com/Microsoft/MIMWAL/wiki/Create-Resource-Activity
[DeleteResourcesActivity]: https://github.com/Microsoft/MIMWAL/wiki/Delete-Resources-Activity
[UpdateResourcesActivity]: https://github.com/Microsoft/MIMWAL/wiki/Update-Resources-Activity
[QueryResources]: https://github.com/Microsoft/MIMWAL/wiki/Query-Resources
[ValueLookup]: https://github.com/Microsoft/MIMWAL/wiki/Lookups#value