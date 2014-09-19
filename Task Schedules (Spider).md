[Table of Contents](https://github.com/dell-oss/Doradus/wiki/Spider Databases: Table-of-Contents) | [Previous](https://github.com/dell-oss/Doradus/wiki/Statistics (Spider)) | [Next](https://github.com/dell-oss/Doradus/wiki/Doradus-Query-Language (Spider))
<br>
[Spider Data Model](https://github.com/dell-oss/Doradus/wiki/Spider-Data-Model): Task Schedules
<hr />
Doradus Spider applications use background *tasks* to perform functions such as data aging and statistics refreshing. By default, tasks are unscheduled and executed only when requested via a REST command or assigned a schedule in the schema. Schedules are defined in the schema at the application level as in the following example:

	<application name="Msgs">
		<schedules>
			<schedule type="data-aging" value="0 3 * * SAT" table="Message"/>
			<schedule type="stat-refresh" value="*/30 * * * *" table="Message"/>
		</schedules>
		...
	</application>

In this example, the schedule for `data-aging` task for the `Message` table is assigned the cron expression "`0 0 3 * *`", which means “every day at 03:00". The `Message` table’s `stat-refresh` task schedule is set to “`*/30 * * * *`”, which means “every 30 minutes”.

A schedule declaration has the following properties:

* `type` (required): Defines the type of task being scheduled. Possible values are:

	* `app-default`: Defines a default schedule for the application. The `table` property cannot be specified. All tasks use this schedule unless a more specific schedule applies to the task.

	* `table-default`: Defines a default schedule for a table, which must be specified via the `table` property. The table schedule overrides the `app-default` schedule, if present, and becomes the default schedule for all tasks in the table unless a more specific schedule applies.

	* `stat-refresh`: Defines a schedule for statistic refresh tasks. The `table` property is required. If the `statistic` property is not specified, it becomes the default for all statistic refresh tasks in the table. Otherwise it applies to the named statistic only.

	* `data-aging`: Defines a schedule for a table’s data aging tasks. The `table` property is required.

	* `data-checks`: Defines a schedule for an optional background data integrity task. The `table` property is required. The `data-checks` task is described in more detail in the section **[Task Management Commands](https://github.com/dell-oss/Doradus/wiki/Task-Management-Commands (Spider))**

* `value` (required): Defines the task schedule as a five-part cron expression (described below).

* `table`: The `table` property is required for all schedule types except for `app-default`. It declares the table to which the schedule applies.

* `statistic`: This property is only allowed for `stat-refresh` schedules. When present, it assigns the schedule to the named statistic. When the statistic property is absent for a `stat-refresh` schedule, it becomes the default schedule for all statistic refresh tasks in the table.

The schedule `value` property is a cron expression that use the following general format:

`<minute pattern> <hour pattern> <month day pattern> <month pattern> <week day pattern>`

Each of the five patterns defines at which values the corresponding unit matches. A task is started when the current time matches all five of its schedule’s pattern parts (if the task is not already executing). The following rules apply to all patterns:

* An asterisk (`*`) pattern matches all possible values (every minute, every hour, etc.)

* A pattern can be a single number (`5`), a comma-separated list of numbers (`1,3,5`), or a dashed number range (`0-4`). A pattern can also mix of comma-separated and dashed ranges (`1-15,17,20-25`). All numbers must be within range for the corresponding unit (e.g., 0 to 59 for minutes).

* A pattern can optionally define a numeric *interval* adding the suffix `/<interval>`, where `<interval>` is a number. The corresponding part matches every value in range but no more often than the specified interval. For example, the minute pattern `*/15` means every 15 minutes. The hour pattern `3-18/5` matches the 3rd, 8th, 13th, and 18th hour.

Rules for specific patterns are defined below:

* `<minute pattern>`: Values must be in the range `0` to `59`.

* `<hour pattern>`: Values must be in the range `0` to `23`.

* `<month day pattern>`: Values must be in the range `1` to `31`. The special value `L` (uppercase "l") denotes the last day of the month.

* `<month pattern>`: Values must be in the range `1` (January) to `12` (December). Alternatively, 3-letter aliases can be used: `Jan`, `Feb`, `Mar`, `Apr`, `May`, `Jun`, `Jul`, `Aug`, `Sep`, `Oct`, `Nov`, and `Dec`.

* `<week day pattern>`: Values must be in the range `0` (Sunday) to `6` (Monday). Alternatively, 3-letter aliases: can be used: `Mon`, `Tue`, `Wed`, `Thu`, `Fri`, `Sat`, and `Sun`.

Below are some example cron expressions and their meaning:

| **Cron Expression** | **Meaning** |
| --- | --- |
| `\* \* \* \* \* `| Every minute. |
|` 5 \* \* \* \*` | Every 5 # th minute (00:05, 00:10, etc.) |
| `\* 12 \* \* Mon` | Every minute during the 12th hour of every Monday. |
| `59 11 \* \* 1,2,3,4,5` | 11:59AM on every Monday, Tuesday, Wednesday, Thursday and Friday. |
| `\*/15 9-17 \* \* \* `| Every 15 minutes between the 9th and 17th hour of the day (9:00, 9:15, 9:30, 9:45 and so on). The last execution will be at 17:45. |
| `\* 12 1-15,17,20-25 \* \*` | Every minute during the 12th hour of the day, but the day of the month must be between the 1st and the 15th, the 17th, or between the 20th and the 25th. |
