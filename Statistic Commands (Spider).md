[Table of Contents](https://github.com/dell-oss/Doradus/wiki/Spider Databases: Table-of-Contents) | [Previous](https://github.com/dell-oss/Doradus/wiki/Aggregate Query Commands (Spider)) | [Next](https://github.com/dell-oss/Doradus/wiki/Task Management Commands (Spider))
<br>
[Spider REST Commands](https://github.com/dell-oss/Doradus/wiki/Spider-REST-Commands): Statistic Commands
<hr />

Once declared, statistics do not have a value until they are automatically refreshed by a scheduled task or explicitly refreshed via a REST command. REST commands are also used to view the refresh status of statistics and to retrieve their metric computation(s). This section describes the REST commands that Doradus Spider provides for statistics.

### Refresh Statistics

All statistics owned by a given table can be explicitly refreshed by issuing the following REST command:

`PUT /{application}/{table}/_statistics/_refresh`

Where `{application}` is the Spider application name and `{table}` is the table name whose statistics are to be refreshed. This command is allowed on all Spider applications, though it is a no-op if the table does not own any statistics. It returns a `200 OK` response with no response message.

Alternatively, a single statistic can be explicitly refreshed using the following command:

`PUT /{application}/{table}/_statistics/{stat}/_refresh`

Where `{stat}` is the statistic’s name. An error is returned if the given statistic name is unknown. Otherwise, it returns a `200 OK` response.

For both commands, the affected statistic(s) are refreshed asynchronously in a background task, hence the command returns quickly.

### Get Refresh Status

The current refresh status of all statistics in a given table can be requested with the following REST command:

`GET /{application}/{table}/_statistics/_status`

Where `{application}` is the Spider application name and `{table}` is the table name whose refresh status is desired. A response is always `200 OK` though the response entity will be empty for tables that have no statistics. An example for a table with statistics is shown below:

	<stats-status>
		<tables>
			<table name="Message">
				<statistics>
					<statistic name="DepartmentTrend">
						Statistic has not been scheduled for recalculation
					</statistic>
					<statistic name="EmailSizes">
						Recalculation finished at: 2014-03-25 16:00:10; recalculation time: 0 seconds
					</statistic>
					<statistic name="EmailsPerDay">
						Recalculation finished at: 2014-03-25 16:00:10; recalculation time: 0 seconds
					</statistic>
					<statistic name="TotalCount">
						Recalculation finished at: 2014-03-25 16:00:10; recalculation time: 0 seconds
					</statistic>
				</statistics>
			</table>
		</tables>
	</stats-status>

The same response in JSON is shown below:

	{"stats-status": {
		"tables": {
			"Message": {
				"statistics": {
				"DepartmentTrend":
					"Statistic has not been scheduled for recalculation",
				"EmailSizes":
					"Recalculation finished at: 2014-03-25 16:00:10; recalculation time: 0 seconds",
				"EmailsPerDay":
					"Recalculation finished at: 2014-03-25 16:00:10; recalculation time: 0 seconds",
				"TotalCount":
					"Recalculation finished at: 2014-03-25 16:00:10; recalculation time: 0 seconds"
				}
			}
		}
	}}

As shown, the response indicates if each statistic has been refreshed and if so the time and duration with which it was last refreshed.

### Query Statistic 

A statistic’s metric value(s) are retrieved with the following REST command:

`GET /{application}/{table}/_statistics/{stat}?{params}`

Where `{application}` is the Spider application name, `{table}` is the table name that owns the statistic, and `{stat}` is the statistic’s name. If the `{params}` parameter is omitted, all of the statistic’s metric values are retrieved. If the statistic has a grouping parameter, `{params}` can be used to retrieve a subset of the available metrics corresponding to specific groups. The value for `{params}` is an ampersand-separated list of `GROUP` functions that use one of the following patterns:

`GROUP(n):<range>`

or:

`GROUP(n)=<value>`

where `n` is a group level and `:<range>` and `=<value>` are expressions to select a range of values or a single value for the corresponding groups.

If a statistic is queried that has not yet been computed, the result contains the `statistic` definition but no other elements. Example:

	<results>
		<statistic name="TotalCount" metric="COUNT(*)"/>
	</results>

In JSON:

	{"results": {
		"statistic": {"name": "TotalCount", "metric": "COUNT(*)"}
	}}

Examples for fetching global and grouped statistics that have values are shown in the next sections.

#### Fetching Global Statistics

If the statistic has no grouping parameter, no `{params}` are allowed; the single metric value computed is returned. For example:

`GET /Msgs/Message/_statistics/TotalCount`

This command returns the statistic’s single metric value in a `results` group as shown below in XML:

	<results>
		<statistic metric="COUNT(*)" name="TotalCount"/>
		<value>6030</value>
	</results>

In JSON:

	{"results": {
		"statistic": {"metric": "COUNT(*)", "name": "TotalCount"},
		"value":"6030"
	}}

As shown, the `statistic` definition is returned for reference. The global metric value is returned in a `value` element.

#### Fetching Statistics With a Single Grouping Level

When a statistic has a grouping parameter, by default the metric values for all group levels are returned in the response. For example:

`GET /Msgs/Message/_statistics/EmailsPerDay`

This returns all groups in the `EmailsPerDay` statistics such as those shown below in XML:

	<results>
		<statistic name="EmailsPerDay" metric="COUNT(*)" group="TRUNCATE(SendDate,DAY)"/>
		<groups>
			<group>
				<field name="SendDate">2010-07-17 00:00:00</field>
				<metric>4752</metric>
			</group>
			<group>
				<field name="SendDate">2010-07-18 00:00:00</field>
				<metric>1278</metric>
			</group>
			...
		</groups>
		<summary>6030</summary>
	</results>

In JSON:

	{"results": {
		"statistic": {"name": "EmailsPerDay", "metric": "COUNT(*)", "group": "TRUNCATE(SendDate,DAY)"},
		"groups": [
			{"group": {
				"field": {"SendDate": "2010-07-17 00:00:00"},
				"metric": "4752"
			}},
			{"group": {
				"field": {"SendDate": "2010-07-18 00:00:00"},
				"metric": "1278"
			}},
			...
		],
		"summary": "6030"
	}}

These results are very similar to those returned if the equivalent aggregate query is performed dynamically.

A subset of the available groups can be fetched by passing a `GROUP` parameter that selects the desired group(s). For example, to fetch the computation of the group "2010-07-17 00:00:00" only:

`GET /Msgs/Message/_statistics/EmailsPerDay?GROUP(1)="2010-07-17 00:00:00"`

The value of the `GROUP` function must be compatible with the grouping field type. In this case, it is a timestamp value because the grouping field is a timestamp field. A subset response is returned such as the following:

	<results>
		<statistic name="EmailsPerDay" metric="COUNT(*)" group="TRUNCATE(SendDate,DAY)"/>
		<groups>
			<group>
				<field name="SendDate">2010-07-17 00:00:00</field>
				<metric>4752</metric>
			</group>
		</groups>
		<summary>6030</summary>
	</results>

Note that the `summary` value is returned even when a subset of the outer groups is returned.

If no groups exist that match the `GROUP` parameter, the response includes the summary value but no `groups` element. Therefore, it appears as a global statistic. Example:

	<results>
		<statistic name="EmailsPerDay" metric="COUNT(*)" group="TRUNCATE(SendDate,DAY)"/>
		<value>6030</value>
	</results>

Alternatively, a range of group values can also be selected, which is shown in the next example.

#### Fetching Statistics With Multiple Grouping Levels

When a statistic has multiple grouping levels, a limited set of values can be selected for each group level. The first `GROUP` function follows the query parameter "?"; subsequent `GROUP` functions should be separated by ampersands (&). Each `GROUP` function should include a unique group level. Example:

	GET /Msgs/Message/_statistics/DepartmentTrend
		?GROUP(1)='BU Product Management'
		&GROUP(2):['2010-07-17' TO '2010-07-18']

The `DepartmentTrend` statistic is grouped first by `Sender.Person.Department` (a text field) and then by `TRUNCATE(SendDate.DAY)` (a timestamp field). The Query Statistic request above requests metrics for:

* A single level 1 group: the department named "BU Product Management", and

* A range of level 2 groups: those whose value falls between 2010-07-17 and 2010-07-18, inclusively.

Note that the right hand side of the `GROUP` parameter must be compatible with the field type of the corresponding grouping field. The `GROUP` parameter can be compared to a single value using an equality operator (=) or to a range of values using the range clause (:). Each `GROUP` parameter level can be used only once.

When multiple `GROUP` parameters are used, only metric values for the matching outer and inner group values are returned. A typical result for the previous example is shown below:

	<results>
		<statistic name="DepartmentTrend" metric="COUNT(*)"
			group="Sender.Person.Department,TRUNCATE(SendDate,DAY)"/>
		<groups>
			<group>
				<field name="Sender">BU Management/Admin</field>
				<groups>
					<group>
						<field name="SendDate">2010-07-17 00:00:00</field>
						<metric>3</metric>
					</group>
				</groups>
				<summary>3</summary>
			</group>
		</groups>
	</results>
	<summary>6030</summary>

As shown, the `summary` values for all non-leaf groups are always included.
