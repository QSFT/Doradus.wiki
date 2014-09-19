[Table of Contents](https://github.com/dell-oss/Doradus/wiki/Spider Databases: Table-of-Contents) | [Previous](https://github.com/dell-oss/Doradus/wiki/Statistic-Commands (Spider)) | [Next]
<br>
[Spider REST Commands](https://github.com/dell-oss/Doradus/wiki/Spider-REST-Commands): Task Management Commands
<hr />

Doradus Spider uses two kinds of background tasks. *Scheduled *tasks such as data aging and statistics refreshing are defined in an application’s schema and execute automatically based on their assigned schedule. Through REST commands, scheduled tasks can be temporarily suspended from normal execution and later resumed. A scheduled task can also be started immediately, or, if it currently executing, it can be stopped.

*On-demand* tasks are requested via REST commands and executed once to perform a data cleanup function. Once started, an on-demand task can be stopped before it finishes via a REST command.

Both scheduled and on-demand tasks can be monitored via REST commands. This section describes the task management REST commands supported by Doradus Spider.

On multi-node clusters, tasks are distributed between Doradus server instances so that the background task workload is shared. Task execution is influenced by parameters defined in the doradus.yaml file. See the **Doradus Administration** document for information about configuring these parameters.

### Start Data Cleanup Task

As described in the section [Application Management Commands](https://github.com/dell-oss/Doradus/wiki/Application-Management-Commands (Spider)), Doradus Spider adds and deletes stores (ColumnFamilies) as needed for new and obsolete tables. However, Spider does not automatically reorganize data for some changes such as removing a field or changing its type. Leaving obsolete data in the database may be acceptable for some situations. However, if you decide that obsolete data should be removed or re-indexed, you can use a REST command to request a one-time (on-demand) data cleanup task.

A data cleanup task is started by issuing the following REST command:

`POST /_tasks/{application}/{table}/{task}/{field}[?{params}]`

Where:

* `{application}` is the Spider application name,

* `{table}` is the table name that owns the data to be cleaned-up,

* `{task}` is the type of data cleanup task desired,

* `{field}` is the name of the existing or deleted field to be cleaned-up,

* `{params}` is an optional set of parameters passed for some cleanup tasks.

If the POST request is successful, a `200 OK` is returned with a simple text message such as "Task added". The on-demand task can then be monitored with the Get Task Status command or stopped with a Stop Data Cleanup Task command (described later).

The possible values for `{task}` and the associated cleanup task process are described in the following sections.

#### Delete-link Task

Examples:

`POST /_tasks/Msgs/Message/delete-link/ExternalRecipients`

or:

	POST /_tasks/Msgs/Message/delete-link/ExternalRecipients
		?inverse=MessageAsExternalRecipient&table=Participant

This cleanup task deletes all values for a deleted link field. It is not needed when a table containing a link is deleted at the same time as the link’s inverse table is deleted. However, it is needed in the following two cases:

1. The table containing a link field is deleted, but the inverse link’s table was not deleted. In this case, old data remains for the inverse link. This task can be used to delete the obsolete data for the inverse link.

2. Both a link field and its inverse field were deleted, but neither link’s owning table was deleted. In this case, old data remains for both links. This task can be used to delete obsolete data for both links.

For case 1), the delete-link task should be requested without `{params}` (first example above). The cleanup task scans the table for values belonging to the given link name and deletes them, but it does not attempt to find and delete inverse values.

For case 2), the delete-link task should be given one link as the `{field}` parameter, and `{params}` should be used to specify the `inverse` link name and its owning `table` name (second example). The cleanup task scans the perspective table for link values and deletes them. For each value found, it also deletes the link inverse value with the given `inverse` name from the given `table`.

#### Delete-scalar Task

Example:

`POST /_tasks/Msgs/Message/delete-scalar/ThreadID`

This cleanup task deletes all values and all index data for a scalar field. It can be used to remove obsolete data for a deleted scalar, or it can be used to nullify values for a current scalar (e.g., if its type has changed). The specified `{field}` does not have to exist in the current schema. The cleanup tasks scans all objects in the table and removes both field values and index data found for the field.

#### Re-index Task

Example:

`POST /_tasks/Msgs/Message/re-index/Tags`

This cleanup task can be used for a scalar field whose type has changed. This includes scalar fields that were originally undeclared in the schema, assigned values (which were indexed with the `TextAnalyzer`), and later declared in the schema with a type other than Text. The specified `{field}` must be defined in the current schema, and it must be a scalar field. The cleanup task scans all existing object values and re-indexes the field with the analyzer currently defined for it.

### Stop Data Cleanup Task

An executing cleanup task can be stopped with either of the following REST commands:

	DELETE /_tasks/{application}/{table}/{task-type}
	DELETE /_tasks/{application}/{table}/{task-type}/{field}

Where `{application}` is the name of a Spider application, `{table}` is the name of a table the application owns, and `{task-type}` is `delete-link`, `delete-scalar`, or `re-index`. If there are multiple cleanup tasks of the same type running for the same table, the cleanup task’s `{field}` name can be provided to stop only the corresponding task. Otherwise, all tasks of the given `{task-type}` are stopped.

If one or more tasks were found and stopped, a `200 OK` response is returned with a plain text message "Task(s) interrupted". If no executing tasks were found to stop, a `404 Not Found` response is returned.

### Get Task Status

The following REST commands list the status, respectively, of (1) all tasks defined for the Doradus instance, (2) all tasks defined for a given application, (3) all tasks for a given table, and (4) all tasks of a given type for a specified table:

	GET /_tasks
	GET /_tasks/{application}
	GET /_tasks/{application}/{table}
	GET /_tasks/{application}/{table}/{task}

Where `{application}` is the name of an application, `{table}` is the name of a table owned by the application, and `{task}` is a scheduled task type owned by the table. When provided, `{task}` must be one of `data-aging`, `stat-refresh`, or `data-checks`. Tasks matching the given request, if any, are returned in a response such as the following. In XML:

	<tasks>
		<task name="Msgs/Message/data-aging">
			<schedule>0 3 * * SAT</schedule>
			<state>Undefined</state>
		</task>
			<task name="Msgs/Message/stat-refresh">
			<schedule>*/30 * * * *</schedule>
			<state>Succeeded</state>
			<last-scheduled-time>Wed Mar 26 14:00:00 PDT 2014</last-scheduled-time>
			<last-started-time>Wed Mar 26 14:00:06 PDT 2014</last-started-time>
			<last-finished-time>Wed Mar 26 14:00:07 PDT 2014</last-finished-time>
		</task>
			<task name="Msgs/Message/delete-scalar/MessageID">
			<state>Succeeded</state>
			<last-scheduled-time>Wed Mar 26 14:47:00 PDT 2014</last-scheduled-time>
			<last-started-time>Wed Mar 26 14:47:14 PDT 2014</last-started-time>
			<last-finished-time>Wed Mar 26 14:47:16 PDT 2014</last-finished-time>
		</task>
	</tasks>

In JSON:

	{"tasks": {
		"Msgs/Message/data-aging": {
			"schedule":"0 3 * * SAT",
			"state": "Undefined"
		},
		"Msgs/Message/stat-refresh": {
			"schedule": "*/30 * * * *",
			"state": "Succeeded",
			"last-scheduled-time": "Wed Mar 26 14:00:00 PDT 2014",
			"last-started-time": "Wed Mar 26 14:00:06 PDT 2014",
			"last-finished-time": "Wed Mar 26 14:00:07 PDT 2014"
		},
		"Msgs/Message/delete-scalar/MessageID": {
			"state": "Succeeded",
			"last-scheduled-time": "Wed Mar 26 14:47:00 PDT 2014",
			"last-started-time": "Wed Mar 26 14:47:14 PDT 2014",
			"last-finished-time": "Wed Mar 26 14:47:16 PDT 2014"
		}
	}}

As shown, each task has a hierarchical name that follows the format:

`{application}/{table}/{task}[/{name}]`

`{task}` can be one any of the scheduled task types (`data-aging`, `data-checks`, or `stat-refresh`) or an on-demand task type (`delete-link`, `delete-scalar`, or `re-index`). The `{name}` is a statistic name for the `stat-refresh` task or the scalar or link field name for an on-demand cleanup task. For schedulable tasks, the respons includes the `schedule` definition of each task.

### Modify Task

The following REST commands modify the current status of, respectively, (1) all commands owned by a given application, (2) all tasks owned by a given table, and (3) a table-level task of a given type:

	PUT /_tasks/{application}?{command}
	PUT /_tasks/{application}/{table}?{command}
	PUT /_tasks/{application}/{table}/{task}?{command}

Where `{application}` is the name of an application, `{table}` is the name of a table owned by the application, and `{task}` is a scheduled task type owned by the table. When provided, `{task}` must be one of `data-aging`, `stat-refresh`, or `data-checks`. The given `{command}` must be one of the following:

* `start`: Immediately starts the affected task if it is not already running. This command can only be used for a single task at a time.

* `interrupt` (synonym: `stop`): Sends a signal to the affected task(s) to stop running. Actual behavior may depend on the task itself, but normally the task should check the interruption flag from time to time and stop execution when interrupted.

* `suspend`: Stops scheduling of the affected task(s). Already-running tasks keep running until finished or interrupted.

* `resume`: Resumes scheduling of the affected task(s) according to their defined schedules.

If successful, the Modify Task command returns a `200 OK` response. A `400 Bad Request` response is returned if the command is not recognized.