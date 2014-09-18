[Table of Contents](https://github.com/dell-oss/Doradus/wiki/OLAP Databases: Table-of-Contents) | [Previous](https://github.com/dell-oss/Doradus/wiki/Cross-shard-Relationships:-Xlinks (OLAP)) | [Next](https://github.com/dell-oss/Doradus/wiki/Doradus-Query-Language (OLAP))
<br>
[OLAP Data Model](https://github.com/dell-oss/Doradus/wiki/OLAP-Data-Model): Shard Aging
<hr />
When at least one shard is assigned an expiration date, Doradus OLAP automatically creates a background `data-aging` task that checks for and deletes expired segments once per day. Optionally, the schedule of an application's `data-aging` task can be explicitly controlled in the schema. This is done in the `schedules` section of the schema, as in the following XML example:

```
<application name="Email">
	<tables>
		...
	</tables>
	<schedules>
		<schedule type="data-aging" value="0 5 * * *"/>
	</schedules>
</application>
```

In JSON:

```
{"Email": {
	"tables": {
		...
	},
	"schedules": [
		{"type": "data-aging", "value": "0 5 * * *"}
	]
}}

```

The `type` property must be `data-aging` since this is the only task type supported by OLAP. The `value` property is a cron expression: in this example, the expression means "once per day at 05:00". A cron expression can use the following general format:

`<minute pattern> <hour pattern> <month day pattern> <month pattern> <week day pattern>`

Each of the five patterns defines at which values the corresponding unit matches. A task is started when the current time matches all five of its schedule's pattern parts (if the task is not already executing). The following rules apply to all patterns:

- An asterisk (`*`) pattern matches all possible values (every minute, every hour, etc.)
- A pattern can be a single number (`5`), a comma-separated list of numbers (`1,3,5`), or a dashed number range (`0-4`). A pattern can also mix of comma-separated and dashed ranges (`1-15,17,20-25`). All numbers must be within range for the corresponding unit (e.g., 0 to 59 for minutes).
- A pattern can optionally define a numeric interval adding the suffix `/`, where `<interval>`  is a number. The corresponding part matches every value in range but no more often than the specified interval. For example, the minute pattern `*/15` means every 15 minutes. The hour pattern `3-18/5` matches the 3rd, 8th, 13th, and 18th hour.

Rules for specific patterns are defined below:



- `<minute pattern>`: Values must be in the range `0` to `59`.
- `<hour pattern>`: Values must be in the range `0` to `23`.
- `<month day pattern>`: Values must be in the range `1` to `31`. The special value `L` (uppercase “l”) denotes the last day of the month.
- `<month pattern>`: Values must be in the range `1` (January) to `12` (December). Alternatively, 3-letter aliases can be used: `Jan`, `Feb`, `Mar`, `Apr`, `May`, `Jun`, `Jul`, `Aug`, `Sep`, `Oct`, `Nov`, and `Dec`.
- `<week day pattern>`: Values must be in the range `0` (Sunday) to `6` (Monday). Alternatively, 3-letter aliases: can be used: `Mon`, `Tue`, `Wed`, `Thu`, `Fri`, `Sat`, and `Sun`.

Below are some example cron expressions and their meaning:

| **Cron Expression** | **Meaning** |
| --- | --- |
| `* * * * *` | Every minute. |
| `5 * * * *` | Every 5th minute (00:05, 00:10, etc.) |
| `* 12 * * Mon` | Every minute during the 12th hour of every Monday. |
| `59 11 * * 1,2,3,4,5` | 11:59AM on every Monday, Tuesday, Wednesday, Thursday and Friday. |
| `*/15 9-17 * * *` | Every 15 minutes between the 9th and 17th hour of the day (9:00, 9:15, 9:30, 9:45 and so on). The last execution will be at 17:45. |
| `* 12 1-15,17,20-25 * *` | Every minute during the 12th hour of the day, but the day of the month must be between the 1st and the 15th, the 17th, or between the 20th and the 25th. |