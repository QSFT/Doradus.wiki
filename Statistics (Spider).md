[Table of Contents](https://github.com/dell-oss/Doradus/wiki/Spider Databases: Table-of-Contents) | [Previous](https://github.com/dell-oss/Doradus/wiki/Aliases (Spider)) | [Next](https://github.com/dell-oss/Doradus/wiki/Task Schedules (Spider))
<br>
[Spider Data Model](https://github.com/dell-oss/Doradus/wiki/Spider-Data-Model): Statistics
<hr />

Doradus Spider supports predefined aggregate queries called *statistics*. A statistic belongs to a specific table and performs an aggregate query on the objects in that table. Each query is executed in the background, and its results are persisted in the database. This allows a statistic’s computations to be retrieved quickly even when the aggregate query takes much longer to compute. Statistics can be recomputed or *refreshed* upon request or automatically based on a schedule. Example statistic declarations are shown below:
	
	<table name="Message">		<statistics>
            <statistic name="DepartmentTrend" metric="COUNT(*)" group="Sender.Person.Department,TRUNCATE(SendDate,DAY)"/>
            <statistic name="EmailSizes" metric="COUNT(*)" group="BATCH(Size,1000,10000,50000,100000,1000000)"/>
            <statistic name="EmailsPerDay" metric="COUNT(*)" group="TRUNCATE(SendDate,DAY)"/>
            <statistic name="TotalCount" metric="COUNT(*)"/>
        </statistics>
        ...
    </table>

In this example, `TotalCount` is a global statistic that provides a count of all `Message` objects. `EmailSizes` and `EmailsPerDay` are single-level grouped statistics. `DepartmentTrend` is a 2-level grouped statistic. A statistic definition has the following four properties:

* **`name`** (required): The name used to reference the statistic in REST commands. The name is an identifier and must be unique among all statistics owned by the same table.

* **`metric`** (required): Defines the statistical function and field to use. The same metric functions and syntax are allowed as for aggregate queries.

* **`group`** (optional): Defines a grouping expression. When the `group` property is omitted, the statistic is a "global  statistic". When present, it defines the statistic as a single- or multi-level statistic. The `group` parameter has the same syntax as the grouping parameter for aggregate queries. However, statistics cannot use compound grouping (multiple `GROUP` sets) since separate statistics can be declared to accomplish the same thing. Similarly, statistics do not support composite grouping since the same computations can be made with a separate statistic declaration.

* **`query`** (optional): Defines a DQL expression that selects the objects to be included in the metric computation. When the `query` property is omitted, all objects in the table are included in the metric. The `query` property has the same syntax as the query parameter for aggregate queries.

Note that when statistics are first declared, they do not immediately have a value. Instead, they must be explicitly refreshed via REST commands or by a scheduled background task.