## This Wiki is under development and at place holder stage. The topic is fairly detailed in the Wiki for each applicable MIMWAL activity.

## Overview

The Iteration feature allows the activity to iterate over a collection of values, and take action on or utilizing those values in statements by lookup.

The iteration is equivalent to a ForEach concept, where the activity will evaluate the statement for each value in the provided collection.

![Advanced Feature Iteration](https://github.com/Microsoft/MIMWAL/wiki/images/AFIteration01.png)

## Supported Activities
* Create Resource
* Update Resources

## Notes

## Examples

### Iterating over Members being added to a group

Using an Update Resources activity for the Iteration Collection, specify [//Delta/ExplicitMember/Added] to get the resources which are being added in the current request.

Then for each [//Value] in the collection, determine if it is a User and not a Group or other resource type.  If it is a User, then added it to the WorkflowData value to be used by other child activities.

![Advanced Feature Iteration](https://github.com/Microsoft/MIMWAL/wiki/images/AFIterationExample01.png)
