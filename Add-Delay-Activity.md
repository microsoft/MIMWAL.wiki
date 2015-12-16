### Description

The Add Delay activity is used to pause the workflow execution for the specified timeout duration. The runtime behaviour is similar to the DelayActivity workflow activity of the .NET Framework 3.5 Workflow Foundation. 

### Activity UI
![Add Delay - General Settings](https://github.com/Microsoft/MIMWAL/wiki/images/ActivityAddDelay01.png)

#### Activity Display Name

Optional. Name of the activity to be displayed on the MIM / FIM workflow designer.

#### Activity Execution Condition

Optional. The condition which must be satisfied for execution of this activity's core task (i.e. pause workflow execution). This can be any WAL function expression resolving to a boolean value.

#### Timeout Duration

Required. A `Timespan` string (e.g. "00:30:00") or a WAL expression returning a `Timespan` value (e.g. `DateTimeSubtract([//Target/EmployeeStartDate], [//Request/CreatedDate])`).

### Implementation Guidance

Use this activity to introduce a delay in your workflow instead of a [Run PowerShell Script][RunPowerShellScriptActivity] activity executing a PowerShell script containing a Start-Sleep command as the sleep command in the PowerShell script blocks the workflow thread for the entire duration of sleep.

Use this activity to in conjunction with a transition into or out of a Temporal Set to perform processing at a precise time.

### Examples

[RunPowerShellScriptActivity]: https://github.com/Microsoft/MIMWAL/wiki/Run-PowerShell-Script-Activity
