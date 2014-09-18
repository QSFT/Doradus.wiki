[Table of Contents](https://github.com/dell-oss/Doradus/wiki/OLAP Databases: Table-of-Contents) | [Previous](https://github.com/dell-oss/Doradus/wiki/Find-Duplicates-Command (OLAP)) | [Next](https://github.com/dell-oss/Doradus/wiki/OLAP-Browser-Interface)
<br>
[OLAP REST Commands](https://github.com/dell-oss/Doradus/wiki/OLAP-REST-Commands): Task Management Commands
<hr />
Doradus OLAP performs automatic data aging by assigning an `expire-date` to shards via the Merge Shard command. When an application has at least one shard with an expire-date, a background data-aging task is automatically created, and its default schedule is to look for expired shards once per day at midnight. When the data-aging task executes, it looks for and deletes shards older than their assigned `expire-date`. (Deleting expired shards is efficient and does not require many resources.)

For most applications, the default data aging policy is sufficient. However, an application can change the schedule at which its data-aging task is performed by including a schedule declaration in its schema. In addition, the Doradus Task Manager service provides REST commands that allow dynamic interrogation and modification of tasks. These commands are described in this section.

### Get Task Status

The following commands get the current status of all tasks currently known to the Task Manager:

`GET /_tasks`

Alternatively, the tasks for a specific application or task can be obtained. Since OLAP applications use a single data-aging task, the following commands are all equivalent:

	GET /_tasks/{application}
	GET /_tasks/{application}/*
	GET /_tasks/{application}/*/data-aging

where {application} is an application name. The Get Task Status commands return a tasks document with one task group for each task containing its name, schedule, and most recent execution information. An example in XML:

```
<tasks>
	<task name="Email/*/data-aging">
		<schedule>0 0 3 * *</schedule>
		<state>Succeeded</state>
		<last-scheduled-time>Tue Feb 18 13:48:00 PST 2014</last-scheduled-time>
		<last-started-time>Tue Feb 18 13:49:02 PST 2014</last-started-time>
		<last-finished-time>Tue Feb 18 13:49:03 PST 2014</last-finished-time>
	</task>
		<task name="OLAPEvents/*/data-aging">
		<schedule>0 0 * * *</schedule>
		<state>Undefined</state>
	</task>
</tasks>
```

In JSON:

	{"tasks": [
		{"task": {
			"name": "Email/*/data-aging",
			"schedule": "0 0 3 * *",
			"state": "Succeeded",
			"last-scheduled-time": "Tue Feb 18 13:48:00 PST 2014",
			"last-started-time": "Tue Feb 18 13:49:02 PST 2014",
			"last-finished-time": "Tue Feb 18 13:49:03 PST 2014"
		}},
		{"task": {
			"name": "OLAPEvents/*/data-aging",
			"schedule": "0 0 * * *",
			"state": "Undefined"
		}}
	]}

This example shows the status of data-aging tasks for two OLAP applications:

* `Email/*/data-aging`: This is the data-aging task for the `Email` application. Its schedule is "`0 0 3 * *`" (every day at 03:00). It was last execution was successful with the timestamps shown.

* `OLAPEvents/*/data-aging`: This is the data-aging task for the `OLAPEvents` application. It has the default schedule "`0 0 0 * *`" (every day at midnight) and has not yet executed.

### Modify Task

An OLAP application’s data-aging task can be modified with a PUT command that has no input entity. Because each OLAP application has a single data-aging task, the following commands are all equivalent:

	PUT /_tasks/{application}?{command}
	PUT /_tasks/{application}/*?{command}
	PUT /_tasks/{application}/*/data-aging?{command}

The possible values for `{command}` and its effect are:

* `start`:  Immediately starts the data-aging task (if not already running).

* `interrupt` (synonym: `stop`): Sends a signal to stop the data-aging task if it is running. The time it takes for the task to respond to an `interrupt` command is variable.

* `suspend`: Stops the data-aging task from being scheduled. If it is already running, the task keeps running until it is finished or interrupted.

* `resume`: Resumes scheduling of the data-aging task according to its schedule.

If successful, the command returns a `200 OK` response.