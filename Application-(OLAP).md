[Table of Contents](https://github.com/dell-oss/Doradus/wiki/OLAP Databases: Table-of-Contents) | [Previous](https://github.com/dell-oss/Doradus/wiki/Identifiers (OLAP)) | [Next](https://github.com/dell-oss/Doradus/wiki/Table (OLAP))
<br>
[OLAP Data Model](https://github.com/dell-oss/Doradus/wiki/OLAP-Data-Model): Application
<hr />
An application is a _tenant_ hosted in a Doradus cluster. An application's name is a unique identifier. An application's data is stored in _tables_, which are isolated from other applications. A cluster can host multiple applications, and each application uses unique URIs to access its data. Example application names are `Email` and `Magellan_1`.

Each application is defined in a _schema_. When the schema is first used to create the application, it is assigned to a specific _storage manager_. Depending on the Doradus server's configuration, multiple storage managers may be available. An application's schema can use core Doradus data model features plus extensions provided by the assigned storage service. Application schemas have the following components:

- **Key**: A user-defined string that acts as a secondary identifier. The key is optional and acts as an extra safety mechanism. In application’s schema is defined with a key, the same key must be provided to modify the schema or delete the application.
- **Options**: The following application-level options can be defined: 
    - `StorageService`: which defines the storage service that will manage the application's data.
    - `aging-check-frequency`: Specifies the data aging check frequency for the application. The value of the `aging-check-frequency` must be in the form “<number> <units>” where <number> is a positive integer and <units> is `MINUTES`, `HOURS`, or `DAYS`. (Singular forms of these mnemonics are also allowed.) At the specified frequency, a background task looks for and deletes expired shards.
- **Tables**: Tables and their fields that the application owns.
- **Task Schedules**: Schedule definitions for application background tasks such as data aging.

The general structure of a schema definition in XML is shown below:

```
<application name="Email">
	<key>EmailKey</key>
	<options>
		// options
	</options>
	<tables>
		// table definitions
	</tables>
	<schedules>
		// schedule definitions
	</schedules>
</application>
```

The general structure of a schema definition in JSON is shown below:

```
{"Email": {
	"key": "EmailKey",
	"options": {
		// options
	},
	"tables": {
		// table definitions
	},
	"schedules": [
		// schedule definitions
	]
}}
```