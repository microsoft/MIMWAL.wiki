## Overview

The Query Resources configuration of a WAL activity allows you to construct a query using [XPath Search Filter][XPathSearchFilter] dialect and read any attributes of any Resource Objects in FIM / MIM.

![Query Resources](https://github.com/Microsoft/MIMWAL/wiki/images/AF-QueryResources01.png)

The Queries defined can be referenced by their name ("Key") in source value expressions or as targets using lookups with the `[//Queries/Key/...]` grammar. e.g. `[//Queries/Terminations/Manager]` for consumption in a source value expression or `[//Queries/Terminations/Description]` for consumption in a target lookup for mass update as shown in the screen shot below:

![Query Resources - Consumption](https://github.com/Microsoft/MIMWAL/wiki/images/AF-QueryResources02.png)

The queries can be referenced in the [Activity Execution Condition][AEC] and as the collection to do [Iteration][Iteration] over.

## Supported Activities

* [Create Resource][CreateResourceActivity]
* [Delete Resources][DeleteResourcesActivity]
* [Update Resources][UpdateResourcesActivity]

## Implementation Guidance

An activity can configure more than one queries. In that case, the queries are executed in the order they are defined. Data from the first query could also be used in the filter criteria for the second query providing for the ability to further refine the result set. If the first query returns multiple or no results instead of a single result, you need to ensure that the second query constructed is still a valid FIM XPath Filter grammar. A valid query can be constructed using WAL function expression syntax as explained in the [XPath Search Filter][XPathSearchFilter] Wiki.

As of build v2.16.0130.0, WAL supports defining a "collection" of queries as a single named query. The below is an example where the xEmail text attribute of a custom target resource which stores a multi-line text file of email addresses (to be updated to the group that it references) is used to define a collection query named "MembersToAdd":

<table>
    <tr>
        <td><b>Key</b></td>
        <td><b>XPath Filter<b></td>
    </tr>
    <tr>
        <td>MembersToAdd</td>
        <td>/FormatMultivaluedList("/Person[Email = '{0}']", SplitString([//Target/xEmail]))</td>
    </tr>
</table>

Since the queries get executed before the [Activity Execution Condition][AEC] is evaluated, care must be taken to ensure that query expressions result in a well-formed FIM XPath filter dialect syntax under all data conditions. A great example that demonstrates this guidance is mentioned in [MIMWAL Issue #102](https://github.com/microsoft/MIMWAL/issues/102)

## Examples

The following Update Resources activity adds the members to a group on the creation event of a custom resource representing the upload of a multi-line text file of email addresses.

<table>
    <tr>
        <td><b>Activity Display Name</b></td>
        <td colspan="3">Add Users from uploaded csv to the Group's membership</td>
    </tr>
    <tr>
        <td colspan="3"><b>Queries</b></td>
    </tr>
    <tr>
        <td><b>Key</b></td>
        <td colspan="2"><b>XPath Filter</b></td>
    </tr>
    <tr>
        <td>Group</td>
        <td colspan="2">/Group[ObjectID = '[//Target/xGroup/ObjectID]']</td>
    </tr>
    <tr>
        <td>MembersToAdd</td>
        <td colspan="2">/FormatMultivaluedList("/Person[Email = '{0}']", SplitString([//Target/xEmail]))</td>
    </tr>
    <tr>
        <td><b>Value Expression</b></td>
        <td><b>Target</b></td>
        <td><b>Allow Null</b></td>
    </tr>
    <tr>
        <td>InsertValues([//Queries/MembersToAdd])</td>
        <td>[//Queries/Group/ExplicitMember]</td>
        <td></td>
    </tr>
</table>

[CreateResourceActivity]: https://github.com/Microsoft/MIMWAL/wiki/Create-Resource-Activity
[DeleteResourcesActivity]: https://github.com/Microsoft/MIMWAL/wiki/Delete-Resources-Activity
[UpdateResourcesActivity]: https://github.com/Microsoft/MIMWAL/wiki/Update-Resources-Activity
[QueryResources]: https://github.com/Microsoft/MIMWAL/wiki/Query-Resources
[XPathSearchFilter]: https://github.com/Microsoft/MIMWAL/wiki/XPath-Search-Filter
[AEC]: https://github.com/Microsoft/MIMWAL/wiki/Activity-Execution-Condition
[Iteration]: https://github.com/Microsoft/MIMWAL/wiki/Iteration
