### Overview

The Add Delay activity is used to pause the workflow execution for the specified timeout duration. The runtime behaviour is similar to the DelayActivity workflow activity of the .NET Framework 3.5 Workflow Foundation. 

### Activity UI
![Add Delay - General Settings](https://github.com/Microsoft/MIMWAL/wiki/images/ActivityAddDelay01.png)

#### Activity Display Name

Optional. Name of the activity to be displayed on the MIM / FIM workflow designer.

#### Activity Execution Condition

Optional. The condition which must be satisfied for execution of this activity's core task (i.e. pause workflow execution). This can be any WAL function expression resolving to a boolean value.

#### Timeout Duration

Required. A `Timespan` string (e.g. "00:30:00") or a WAL expression returning a `Timespan` value (e.g. `DateTimeSubtract([//Target/ExpirationTime], DateTimeNow())`).

### Implementation Guidance

Use this activity to introduce a delay in your workflow instead of a [Run PowerShell Script][RunPowerShellScriptActivity] activity executing a PowerShell script containing a Start-Sleep command as the sleep command in the PowerShell script blocks the workflow thread for the entire duration of sleep.

Use this activity to in conjunction with a transition into or out of a Temporal Set to perform processing at a precise time.

### Examples

The following Add Delay activity pauses the workflow execution until the temporary privileged access is about to expire. This example uses conditional execution and the same activity configuration is meant to be used as a part of action workflow on request submission (for short-lived privilege of less than a day) as well as on a temporal set transition (for long-lived privilege of more than a day):

<table>
    <tr>
        <td><b>Activity Display Name</b></td>
        <td>Wait for Previlege Expiry</td>
    </tr>
    <tr>
        <td><b>Activity Execution Condition</b></td>
        <td>And(Not(ConvertToBoolean([//Target/ProcessedPrevilegeExpiry])), Before([//Target/ExpirationTime], DateTimeAdd(DateTimeNow(), "1")))</td>
    </tr>
    <tr>
        <td><b>Timeout Duration</b></td>
        <td>DateTimeSubtract([//Target/ExpirationTime], DateTimeNow())</td>
    </tr>
</table> 

[RunPowerShellScriptActivity]: https://github.com/Microsoft/MIMWAL/wiki/Run-PowerShell-Script-Activity
