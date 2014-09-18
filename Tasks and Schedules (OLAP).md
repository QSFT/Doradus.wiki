[Table of Contents](https://github.com/dell-oss/Doradus/wiki/OLAP Databases: Table-of-Contents) | [Previous](https://github.com/dell-oss/Doradus/wiki/Aliases (OLAP)) | [Next](https://github.com/dell-oss/Doradus/wiki/OLAP-Sharding-Model (OLAP))
<br>
[OLAP Data Model](https://github.com/dell-oss/Doradus/wiki/OLAP-Data-Model): Tasks and Schedules
<hr />
Depending upon its assigned storage service, an application may have background _tasks_, which perform functions such as data aging. An application's schema can define schedules that control when its tasks execute. An example schedule declaration is shown below:

```
<application name="Email">
	...
	<schedules>
		<schedule type="data-aging" value="0 0 3 * *"/>
	</schedules>
</application>
```

In JSON, the schedules group is declared as an array:

```
{"Email": {
	...
	"schedules": [
		{"schedule": {"type": "data-aging", "value": "0 0 3 \* \*"}}
	]
}}

```

This example defines a `data-aging` task to execute with the cron expression "`0 3 * * *`", which means "once per day at 03:00".