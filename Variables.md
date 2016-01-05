### What are Variables?

A WAL Variable allows you to define a temporary storage location for information that may be consumed by the subsequent "update definitions" in the same [Update Resources][UpdateResources] and [Create Resource][CreateResource] activities. Variables of standard types can be created on the fly here and retrieved as easily. The data type of the data is derived from the data on-hand.

The variable names start with the $ character just like in PowerShell and can contain a mix of letters, numbers and underscores (but cannot have a number immediately after $). e.g. `$MyVariable`.

> **Note**: The variable name `$__BREAK_ITERATION__` is reserved and is used to break out of the [Iteration][Iteration] loop when set to `true` (or 1).

The following screenshot snippet shows a [Create Resource][CreateResource] activity using a variable named `$DisplayName`. The first value expression defines the variable which is then used in the next two value expressions to populate DisplayName and AccountName attributes of the target resource. 

![Variables-Example01-CreateResource](https://github.com/Microsoft/MIMWAL/wiki/images/Variables-Example01-CreateResource.png)

For an example of [Update Resources][UpdateResources] activity, see [https://github.com/Microsoft/MIMWAL/wiki/Scenario---ComplexApproval](https://github.com/Microsoft/MIMWAL/wiki/Scenario---ComplexApproval)

### Variable Scope

The variables are local to the activity they are defined in and cannot be used out-side of "update definitions" in that activity.

### Variables vs WorkflowData

Variables is a WAL construct providing a temporary storage location for information that is used by the subsequent "update definitions" in the **same** [Update Resources][UpdateResources] or [Create Resource][CreateResource] activity while the  `WorkflowData`  dictionary is a FIM / MIM mechanism to provide a temporary storage location for information that may be required by **other downstream activities** within the same sequential workflow.

`[//WorkflowData/..]` lookup is used to read and write to the `WorkflowData` dictionary where as the variable is accessed by it's name.

[UpdateResources]: https://github.com/Microsoft/MIMWAL/wiki/Update-Resources-Activity
[CreateResource]: https://github.com/Microsoft/MIMWAL/wiki/Create-Resource-Activity
[Iteration]: https://github.com/Microsoft/MIMWAL/wiki/Activity-Advanced-Features-Iteration

