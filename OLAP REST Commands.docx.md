# OLAP REST Commands

This section describes the REST commands supported by a Doradus OLAP database.

## REST API Overview

The Doradus REST API is managed by an embedded Jetty server. All REST commands support XML and JSON messages for requests and/or responses as used by the command. Doradus supports both unsecured HTTP and HTTP over TLS (HTTPS), optionally with mandatory client authentication. See the **Doradus Administration** document for details on configuring TLS.

The REST API is accessible by virtually all programming languages and platforms. GET commands can also be entered by a browser, though a plug-in may be required to format JSON or XML results. The `curl` command-line tool is also useful for testing REST commands.

Unless otherwise specified, all REST commands are synchronous and block until they complete. Object queries can use stateless paging for large result sets.

### Common REST Headers

Most REST calls require extra HTTP headers. The most common headers used by Doradus are:

* **`Content-Type`**: Describes the MIME type of the input entity, optionally with a `Charset` parameter. The MIME types supported by Doradus are `text/xml` (the default) and `application/json`.

* **`Content-Length`**: Identifies the length of the input entity in bytes. The input entity cannot be longer than `max_request_size`, defined in the doradus.yaml file.

* **`Accept`**: Indicates the desired MIME type of an output (response) entity. If no `Accept` header is provided, it defaults to input entity’s MIME type, or `text/xml` if there is no input entity.

* **`Content-Encoding`**: Specifies that the input entity is compressed. Only `Content-Encoding: gzip` is supported.

* **`Accept-Encoding`**: Requests the output entity to be compressed. Only `Accept-Encoding: gzip` is supported. When Doradus compresses the output entity, the response includes the header `Content-Encoding: gzip`.

* **`X-API-Version`**: Requests a specific API version for the command. Currently, `X-API-Version: 2` is supported.

Header names and values are case-insensitive.

### Common REST URI Parameters

Mainly for testing REST commands in a browser, the following URI query parameters can be used:

* **`api=N`**: Requests a specific API version for the command. Currently, `api=2` is supported. This parameter overrides the `X-API-Version` header if present.

* **`format=[json|xml]`**: Requests the output message format in JSON or XML, overriding the `Accept` header if present.

These parameters can be used together or independently. They can be added to any other parameters already used by the REST command, if any. Examples:

	GET /_applications?format=json	GET /Email/_shards?format=xml&api=2	GET /Email/Person/_query?q=LastName:Smith&shards=2014-01-01&s=5&api=2&format=json

### Common JSON Rules

In JSON, Boolean values can be text or JSON Boolean constants. In both cases, values are case-insensitive. The following two members are considered identical:

	"AutoTables": "true"	"AutoTables": TRUE

Numeric values can be provided as text literals or numeric constants. The following two members are considered identical:

	"Size": 70392	"Size": "70392"

Null or empty values can be provided using either the JSON keyword `NULL` (case-insensitive) or an empty string. For example:

	"Occupation": null	"Occupation": ""

In JSON output messages, Doradus always quotes literal values, including Booleans and numbers. Null values are always represented by a pair of empty quotes.

### Common REST Responses

When the Doradus Server starts, it listens to its REST port and accepts commands right away. However, if the underlying Cassandra database cannot be contacted (e.g., it is still starting and not yet accepting commands), REST commands that use the database will return a `503 Service Unavailable` response such as the following:

	HTTP/1.1 503 Service Unavailable	Content-length: 43	Content-type: Text/plain

	Database is not reachable. Waiting to retry

When a REST command succeeds, a `200 OK` or `201 Created` response is typically returned. Whether the response includes a message entity depends on the command.

When a command fails due to user error, the response is usually `400 Bad Request` or `404 Not Found`. These responses usually include a plain text error message (similar to the `503` response shown above).

When a command fails due to a server error, the response is typically `500 Internal Server Error`. The response includes a plain text message and may include a stack trace of the error.

## OLAP REST Command Summary

The REST API commands supported by Doradus OLAP are summarized below:

| **REST Command** | **Method and URI** |
| --- | --- |
| **Application Management Commands** 
| Create Application | `POST/\_applications` |
| Modify Application | `PUT/\_applications/{application}` |
| List Application | `GET/\_applications/{application}` |
| List All Applications | `GET/\_applications` |
| Delete Application | `DELETE/\_applications/{application}/{key}` |
| **Object Update Commands** |
| Add Batch | `POST/{application}/{shard}` |
| Delete Batch | `DELETE/{application}/{shard}` |
| **Shard Management Commands** |
| List Shards | `GET/{application}/\_shards` |
| Get Shard Statistics | `GET/{application}/\_shards/{shard}` |
| Merge Shard | `POST/{application}/\_shards/{shard}` |
| Delete Shard | `DELETE/{application}/\_shards/{shard}` |
| **Query Commands** |
| Object Query via URI | `GET/{application}/{table}/\_query?{params}` |
| Object Query via Entity | `GET/{application}/{table}/\_query` <br> `PUT/{application}/{table}/\_query` |
| Aggregate Query via URI | `GET/{application}/{table}/\_aggregate?{params}` |
| Aggregate Query via Entity | `GET/{application}/{table}/\_aggregat` <br> `PUT/{application}/{table}/\_aggregate` |
| Find Duplicates | `GET/{application}/{table}/\_duplicates?{params}` |
| **Task Management Commands** |
| Get All Tasks Status | `GET/\_tasks` |
| Get Application Task Status | `GET/\_tasks/{application}` |
| Modify Application Task Status | `PUT/\_tasks/{application}?{command}` |
| **OLAP Browser Interface** |
| OLAP Browser Home | `GET/\_olapp` |


Details on each command are described in the following sections.

## Application Management Commands

REST commands that create, modify, and list applications are sent to the `_applications` resource. Application management REST commands supported by Doradus OLAP are described in this section.

### Create Application

A new application is created by sending a POST request to the `_applications` resource:

	POST /_applications

The request must include the application’s schema as an input entity in XML or JSON format. If the request is successful, a `200 OK` response is returned with no message body.

Because Doradus supports *idempotent* updates, using this command for an existing application is not an error and treated as a Modify Application command. If the identical schema is added twice, the second command is treated as a no-op.

OLAP supports all core Doradus data model concepts with the following restrictions:

* The only application-level option supported is `StorageService`, which can be explicitly set to `OLAPService` if there are multiple storage services supported by the server.

* The only task schedule type supported by OLAP is `data-aging`. This task schedule defines how often the data aging task looks for and deletes expired shards.

See **The Email Sample Application** section for an example schema in XML and JSON.

### Modify Application

An existing application’s schema is modified with the following REST command:

	POST /_application/{application}

where `{application}` is the application’s name. The request must include the application’s modified schema in XML or JSON as specified by the request’s `content-type` header. Because an application’s name cannot be changed, {application} must match the application name in the schema. If the request is successful, a `200 OK` response is returned with no message body.

Modifying an application *replaces* its current schema. If any previously-defined tables or fields are omitted in the new schema, those tables/fields can no longer be referenced in queries, but existing data is not modified or deleted. Data is deleted only when an object is explicitly deleted, the owning shard is explicitly deleted, or  shard is automatically deleted due to data aging.

### List Application

A list of all application schemas is obtained with the following command:

	 GET /_applications 

The schemas are returned in the format specified by the `Accept` header.

The schema of a specific application is obtained with the following command:

	 GET /_applications/{application}

where `{application}` is the application’s name.

### Delete Application

An existing application—including all of its data—is deleted with the following command:

	DELETE /_applications/{application}/{key}

where `{application}` is the application’s name. The `{key}` must match the application’s defined key as a safety mechanism.

## Object Update Commands

This section describes REST commands for adding, updating, and deleting objects in OLAP applications. Doradus uses idempotent update semantics, which means repeating an update is a no-op. If a REST update command fails due to a network failure or similar error, it is safe to perform the same command again.

### Add Batch

A batch of new, updated, and/or deleted objects is loaded into a specific shard of an application using the following REST command:

	POST /{application}/{shard}[?Overwrite={true|false}]

where `{application}` is the application name and `{shard}` is the shard to which the batch is to be added. Shard names are text strings and are not predefined: a shard is started when the first batch is added to it.

The optional `Overwrite` parameter (case-insensitive) indicates whether or not the batch should replace existing field values. The default is `true`, which means any field that already has a value for the corresponding object replaces the existing value. If multiple batches are added to the same shard with `Overwrite=true`, the last value added when the shard is merged takes precedence. If `Overwrite` is set to `false`, values in the corresponding batch are only additive: they never replace existing field values when the shard is merged.

The Add Batch command must include an input entity that contains the objects to be added, updated, and/or deleted. The format of an example input message in XML as shown below:

```<batch>	<docs>		<doc _table="Message">			<field name="_ID">92XJeDwQ8lD3/RS4yM5gTg==</field>			<field name="Size">10334</field>			<field name="Tags">				<add>					<value>Confidential</value>					<value>Sensitive</value>				</add>			</field>			...		</doc>		<doc _table="Message" _deleted="true">			<field name="_ID">95lfrCiljbiKOQK9UH7LYg==</field>		</doc>		<doc _table="Person">			<field name="_ID">x3OKbjCmKw47wEHaqV0nLQ==</field>			<field name="FirstName">John</field>			<field name="Manager">				<add>					<value>LjJEtDcwp1ltqJWJ980+HQ==</value>				</add>			</field>			...		</doc>		...	</docs></batch>```

In JSON:

	{"batch": {		"docs": [			{"doc": {				"_table": "Message",				"_ID": "92XJeDwQ8lD3/RS4yM5gTg==",				"Size": "10334",				"Tags": {				"add": ["Confidential", "Sensitive"]				},				...			}},			{"doc": {				"_table": "Message",				"_deleted": "true",				"_ID": "95lfrCiljbiKOQK9UH7LYg=="			}},			{"doc": {				"_table": "Person",				"_ID": "x3OKbjCmKw47wEHaqV0nLQ==",				"FirstName": "John",				"Manager": {				"add": ["LjJEtDcwp1ltqJWJ980+HQ=="]				},				...			}},			...		]	}}

As shown, messages from multiple tables can be mixed in the same batch. The `_table` property identifies the table that the object will be inserted to, updated in, or deleted from. An object is added the first time fields are assigned to its `_ID`. Assigning an SV scalar field for an existing object replaces its current value. MV scalar and link field values are added in `add` groups. An object is deleted by giving its `_ID` value and setting the system field `_deleted` to `true`.

The only restrictions on Doradus OLAP updates are:

* Once assigned a value, a field cannot be set to null.

* There is no way to remove values from an MV scalar or link field. (However, deleting an object automatically updates affected inverse links.)

Batches are persisted but not processed until the containing shard is merged. When the shard is merged, all adds, updates, and deletes are merged with existing objects in the shard. If the same object is updated in multiple batches, the updates are merged; conflicts, such setting the same SV scalar field to different values, are resolved by using the update in the most recently-added batch.

The ideal batch size is application-specific and depends on several factors:

* If the number of objects per batch is too large or too small, merging the batches into a single segment will take longer, slowing down the overall load time.

* Because an object batch temporarily resides in memory, both the client and the Doradus server require memory proportional to the size of the batch. Using REST API compression helps with server memory because object batches are parsed and loaded from the compressed message entity.

### Delete Batch

Objects can be deleted in the Add Batch command, but they can also be deleted en masse with the following REST command:

	DELETE /{application}/{shard}

where `{application}` is the application name and `{shard}` is the shard from which objects are to be deleted. The command must include an input entity that only contains the `_table` and `_ID` of each object to be deleted. Example:

```<batch>	<docs>		<doc _table="Message">			<field name="_ID">92XJeDwQ8lD3/RS4yM5gTg==</field>		</doc>		<doc _table="Message">			<field name="_ID">95lfrCiljbiKOQK9UH7LYg==</field>		</doc>		<doc _table="Person">			<field name="_ID">x3OKbjCmKw47wEHaqV0nLQ==</field>		</doc>		...	</docs></batch>```

In JSON:

	{"batch": {		"docs": [			{"doc": {				"_table": "Message",				"_ID": "92XJeDwQ8lD3/RS4yM5gTg=="			}},			{"doc": {				"_table": "Message",				"_ID": "95lfrCiljbiKOQK9UH7LYg=="			}},			{"doc": {				"_table": "Person",				"_ID": "x3OKbjCmKw47wEHaqV0nLQ=="			}},			...		]	}}

Only the `_table` and `_ID` of each doc element is required. If any other fields are assigned values, they are ignored. As with the Add Batch command, the delete batch is stored but not processed until the corresponding shard is merged.

## Shard Management Commands

Doradus OLAP provides the following commands to list, merge, and delete shards.

### List Shards

The list of all known shards of a given application can be obtained with the following REST command:

	GET /{application}/_shards

Each shard that has at least one batch posted are listed, even if the shard has not yet been merged. A typical response in XML:

```
<result>	<application name="Email">		<shards>			<value>2004-11-16</value>			<value>2005-08-03</value>			<value>2005-10-10</value>			<value>2005-11-01</value>			<value>2005-12-20</value>			<value>2006-01-17</value>			<value>2006-02-01</value>		</shards>	</application></result>```

In JSON:

	{"result": {		"Email": {			"shards": [				"2004-11-16",				"2005-08-03",				"2005-10-10",				"2005-11-01",				"2005-12-20",				"2006-01-17",				"2006-02-01"			]		}	}}

### Get Shard Statistics

Statistics for a specific shard can be retrieved with the following REST command:

	GET /{application}/_shards/{shard}

Statistics will be available for a shard only if at least one batch has been loaded for it and the shard has been merged. A typical response in XML is shown:

```<stats memory="0.984 MB" storage="1.654 MB" documents="28455">	<tables>		<table documents="370" memory="0.010 MB" name="Domain">			<numFields>				<field type="BOOLEAN" min="0" max="1" min_pos="1" bits="1" memory="0.000 MB" name="IsInternal"/>				</numFields>			<textFields>				<field valuesCount="370" doclistSize="370" isSingleValued="true" memory="0.001 MB" name="Name"/>			</textFields>			<linkFields>				<field linkedTableName="Address" inverseLink="Domain" doclistSize="1884" isSingleValued="false" memory="0.009 MB" name="Addresses"/>			</linkFields>		</table>		<table documents="6030" memory="0.272 MB" name="Message">		...		</table>		...	</tables></stats>```

In JSON:

	{"stats": {		"memory": "0.984 MB",		"storage": "1.654 MB",		"documents": "28455",		"tables": {			"Domain": {				"documents": "370",				"memory": "0.010 MB",				"numFields": {					"IsInternal": {"type": "BOOLEAN", "min": "0", "max": "1", "min_pos": "1", "bits": "1", "memory": "0.000 MB"}				},				"textFields": {					"Name": {"valuesCount": "370", "doclistSize": "370", "isSingleValued": "true", "memory": "0.001 MB"}				},				"linkFields": {					"Addresses": {"linkedTableName": "Address", "inverseLink": "Domain", "doclistSize": "1884", "isSingleValued": "false", "memory":"0.009 MB"}				}			},			"Message": {				...			},			...		}	}}

The command response provides statistics about data contained in the given shard such as the total number of objects, the number of objects per table, the name value range of scalar fields, and so forth.

### Merge Shard

All batches that have been loaded for a given shard are merged with the following REST command:

	POST /{application}/_shards/{shard}[?expire-date=<timestamp>]

where `{application}` is the owning application's name and `{shard}` is the shard name. The command requires no input entity. It merges all segments synchronously and returns when the merge is complete.

The Merge Shard command optionally assigns an expiration date to the shard via the `expire-date` parameter. The given `<timestamp>` must be in the format of a timestamp (`YYYY-MM-DD HH:MM:SS`); trailing elements can be omitted. Example:

	POST /Email/_shards/2014-01-01?expire-date=2015-01-01

If the `expire-date` is not given, the shard will have no expiration date, even if it was previously assigned one. If the command is successful, a `200 OK` response is returned, and all updates will be visible to queries.

Note that only one process can submit a merge request for a given shard at a time. If a merge request is submitted for a shard that is already undergoing a merge request, the second request immediately receives an error.

### Delete Shard

A shard can be explicitly deleted with the following command:

	DELETE /{application}/_shards/{shard}

All of the shard's data is removed, even if it was previously assigned an `expire-date` that has not yet passed. If the request is successful, a `200 OK` response is returned.

## Object Query Commands

Doradus OLAP supports two commands for submitting object queries. Details of object query parameters and the output formats returned by object queries are described in the section **OLAP Object Queries**.

### Object Query via URI

An object query can submit all query parameters in the URI of a GET request. The general form is:

	GET /{application}/{table}/_query?{params}

where `{application}` is the application name, `{table}` is the perspective table to be queried, and `{params}` are URI parameters, separated by ampersands (&) and encoded as necessary. The following parameters are supported:



- **`q=text`** (required): A DQL query expression that defines which objects to select. Examples:

		q=*		// selects all objects		q=FirstName:Doug		q=NONE(InternalRecipients.Person.WHERE(LastName=Smith)).Department=Sales

* **`s=size`** (optional): Limits the number of objects returned. If absent, the page size defaults to the `search_default_page_size` option in the doradus.yaml file. The page size can be set to 0 to disable paging, causing all results to be returned in a single page. Examples:

		s=50		s=0		// return all objects

* **`f=fields`** (optional): A comma-separated list of fields to return for each selected object. Without this parameter, all scalar fields of each object are returned. Link paths can use parenthetical or dotted qualification. Link fields can use `WHERE` filtering and per-object value limits in square brackets. Examples:

		f=*		f=_all		f=Size,Sender.Person.*		f=InternalRecipients[3].Person.DirectReports.WHERE(LastName=Smith)[5].FirstName		f=Name,Manager(Name,Manager(Name))

* **`o=field [ASC|DESC]`** (optional): Orders the results by the specified *field*, which must be a scalar field belonging to the perspective table. Without this parameter, objects are returned in an internally-defined order. When an order field is specified, by default objects are sorted in ascending of the field’s value. Optionally, the field name can be followed by ASC to explicitly request ascending order or DESC to request descending order. Examples:

		o=FirstName		o=LastName DESC

* **`k=count`**  (optional): Causes the first *count* objects in the query results to be skipped. Without this parameter, the first page of objects is returned. Examples:

		k=100		k=0		// returns first page

* **`shards=shards`** (required*): A comma-separated list of shard names. Only the specified shards are searched. Either this or the `range` parameter must be provided. Examples:

		shards=2010-01-01		shards=13Q1,13Q2,13Q3

* **`range=shard-from[,shard-to]`** (required*): A starting shard name and optional ending shard name that defines the range of shards to search. If the ending `shard-to` name is omitted, all shards whose name is greater than or equal to the `shard-from` name are searched. Either this or the `shards` parameter must be provided, but not both. Examples:

		range=2013-11-01,2013-12-31	// "2013-11-01" <= shard name <= "2013-12-31"		range=2013-01-01	// "2013-01-01" <= shard name		range=2013	// "2013" <= shard name

To retrieve a secondary page, the same query text should be submitted along with the `&k` parameter to specify the number of objects to skip. Doradus OLAP will re-execute the query and skip the specified number of objects.

The following object query selects people whose `LastName` is Powell and returns their full name, their manager's name, and their direct reports' name. The shard named `2014-01-01` is queried:

	GET /Email/Person/_query?q=LastName=Powell&f=Name,Manager(Name),DirectReports(Name)	&range=2014-01-01

A typical result in XML is shown below:

```<results>	<totalobjects>2</totalobjects>	<docs>		<doc>			<field name="Name">Karen Powell</field>			<field name="_ID">gfNqhYF7LgBAtKTdIx3BKw==</field>			<field name="DirectReports">				<doc>					<field name="Name">PartnerMarketing EMEA</field>					<field name="_ID">mKjYJmmLPoTVxJu2xdFmUg==</field>				</doc>			</field>			<field name="Manager">				<doc>					<field name="Name">David Cuss</field>					<field name="_ID">nLOCpa7aH/Y3zDrnMqG6Fw==</field>				</doc>			</field>		</doc>		<doc>			<field name="Name">Rob Powell</field>			<field name="_ID">sHUm0PEKu3gQDDNIHHWv1g==</field>			<field name="DirectReports"/>			<field name="Manager">				<doc>					<field name="Name">Bill Stomiany</field>					<field name="_ID">tkSQlrRqaeHsGvRU65g9HQ==</field>				</doc>			</field>		</doc>	</docs></results>```

The same result in JSON:

	{"results": {		"totalobjects": "2",		"docs": [			{"doc": {				"Name": "Karen Powell",				"_ID": "gfNqhYF7LgBAtKTdIx3BKw==",				"DirectReports": [					{"doc": {						"Name": "PartnerMarketing EMEA",						"_ID": "mKjYJmmLPoTVxJu2xdFmUg=="					}}				],				"Manager": [					{"doc": {						"Name": "David Cuss",						"_ID": "nLOCpa7aH/Y3zDrnMqG6Fw=="					}}				]			}},			{"doc": {				"Name": "Rob Powell",				"_ID": "sHUm0PEKu3gQDDNIHHWv1g==",				"DirectReports" :[],				"Manager": [					{"doc": {						"Name": "Bill Stomiany",						"_ID": "tkSQlrRqaeHsGvRU65g9HQ=="					}}				]			}}		]	}}

As shown, requested link fields are returned even if when they are empty.

### Object Query via Entity

An object query can be performed by passing all parameters in an input entity. Because some clients do not support HTTP GET-with-entity, the PUT method can be used instead, even though no modifications are made. Both these examples are equivalent:

	GET /{application}/{table}/_query	PUT /{application}/{table}/_query

The entity passed in the command must be a JSON or XML document whose root element  is `search`. The query parameters are given as child elements. URI query parameters map to the following element names:

| **URI Parameter** | **Element name** |
| --- | --- |
| `f` | `fields` |
| `k` | `skip` |
| `o` | `order` |
| `q` | `query` |
| `s` | `size` |
| `shards` | `shards` |
| `range` | `shards-range` |



Here is an example `search` document in XML:

```<search>	<query>LastName=Powell</query>	<fields>Name,Manager(Name),DirectReports(Name)</fields>	<shards>2014-01-01</shards></search>```

The same example in JSON:

	{"search": {		"query": "LastName=Powell",		"fields": "Name,Manager(Name),DirectReports(Name)",		"shards": "2014-01-01"	}}

## Aggregate Query Commands

Doradus OLAP supports two commands for submitting aggregate queries. Details of aggregate query parameters and the output formats returned by queries are described in the section **OLAP Aggregate Queries**.

### Aggregate Query via URI

An aggregate query can submit all parameters in the URI of a GET request. The REST command is:

	`GET /{application}/{table}/_aggregate?{params}`

where `{application}` is the application name, `{table}` is the perspective table, and `{params}` are URI parameters separated by ampersands (&). The following parameters are supported:

* **`m=metric expression list `**(required): A list of one or more metric expressions to calculate for selected objects. A metric expression is an algebraic expression consisting of functions, constants, simple math operators, and parentheses. Each expression is computed across selected objects, optionally subdivided into groups as defined by the grouping parameter. Example metric parameters:

		m=COUNT(*)		m=DISTINCT(Name)		m=SUM(Size)		m=MAX(Sender.Person.LastName)		m=AVERAGE(SendDate)		m=COUNT(*) / COUNT(Sender.Person)		m=COUNT(*) / COUNT(Sender.Person) / (DATEDIFF(DAY,"2010-01-01","2011-12-31") + 1)		m=MAX(Size), MIN(Size), AVERAGE(Size), COUNT(*)		// 4 metric epressions

* **`q=text`** (optional): A DQL query expression that defines which objects to include in metric computations. If omitted, all objects are selected (same as `q=*`). Examples:

		q=*		q=LastName=Smith		q=ALL(InternalRecipients.Person.Domain).IsInternal = false

* **`f=grouping list`** (optional): A list of one or more grouping expressions, which divide computations into single- or multi-level groups. When this parameter is omitted, the corresponding *global query* computes a single value for each metric expression. When provided, the corresponding *grouped query* computes a value for each group value/metric expression combination. Examples:

		f=Tags		f=TOP(3,Sender.Person.Department)		f=BATCH(Size,1000,10000,100000),TOP(5,ExternalRecipients.MessageAddress.Domain.Name)

* **`pair=pair list`**: Defines two fields that are used to compute special *dual role* queries. See the section **Pair Parameter** for a description. Example:

		pair=Sender,InternalRecipients

* **`shards=shards`** (required*): A comma-separated list of shard names. Only the specified shards are searched. Either this or the `range` parameter must be provided. Examples:

		shards=2010-01-01		shards=13Q1,13Q2,13Q2

* **`range=shard-from[,shard-to]`** (required*): A starting shard name and optionally an ending shard name. Only shard names in the specified range are searched. If the ending `shard-to` name is omitted, all shards whose name is greater than or equal to the `shard-from` name are searched. Either this or the `shards` parameter must be provided. Examples:

		range=2013-11-01,2013-12-31		// "2013-11-01" <= shard name <= "2013-12-31"		range=2013-01-01				   // "2013-01-01" <= shard name		range=2013						// "2013" <= shard name

* **`xshards=shards`** (optional): A comma-separated list of shard names to search for objects referenced by xlinks. If the aggregate query has no xlinks, this parameter is ignored. If this and the `xrange` parameter are both omitted, the scope of xlink searching is the same as the `shards` or `range` parameter. Either this of the `xrange` parameter can be provided, but not both. See the `shards` parameter above for examples.

* **`xrange=shard-from[,shard-to]`** (optional): A starting shard name and optional ending shard name that defines the range of shards to search for objects referenced by xlinks. If the ending `shard-to` name is omitted, all shards whose name is greater than or equal to the `shard-from` name are searched. If the aggregate query has no xlinks, this parameter is ignored. If this and the `xshards` parameter are both omitted, the xlink search scope is the same as defined by the `shards` or `range` parameter. Either this of the `xshards` parameter can be provided, but not both. See the `range` parameter above for examples.

Below is an example aggregate query using URI parameters:

	GET /Email/Message/_aggregate?q=Size>10000&m=COUNT(*)&f=TOP(3,Sender.Person.Department)&range=2014

An example response in XML is:

```<results>	<aggregate metric="COUNT(*)" query="Size>10000" group="TOP(3,Sender.Person.Department)"/>	<totalobjects>1254</totalobjects>	<summary>1254</summary>	<totalgroups>37</totalgroups>	<groups>		<group>			<metric>926</metric>			<field name="Sender.Person.Department">(null)</field>		</group>		<group>			<metric>82</metric>			<field name="Sender.Person.Department">HR</field>		</group>		<group>			<metric>45</metric>			<field name="Sender.Person.Department">Sales Technical Specialists</field>		</group>	</groups></results>```

In JSON:

	{"results": {		"aggregate": {			"metric": "COUNT(*)",			"query": "Size>10000",			"group": "TOP(3,Sender.Person.Department)"		},		"totalobjects": "1254",		"summary": "1254",		"totalgroups": "37",		"groups": [			{"group": {				"metric": "926",				"field": {"Sender.Person.Department": "(null)"}			}},			{"group": {				"metric": "82",				"field": {"Sender.Person.Department": "HR"}			}},			{"group": {				"metric": "45",				"field": {"Sender.Person.Department": "Sales Technical Specialists"}			}}		]	}}

### Aggregate Query via Entity

Aggregate query parameters can be provided in an input entity instead of URI parameters. The same REST command is used except that no URI parameters are provided. Because some browsers/HTTP frameworks do not support HTTP GET-with-entity, this command also supports the PUT method even though no modifications are made. Both of the following are equivalent:

	GET /{application}/{table}/_aggregate	PUT /{application}/{table}/_aggregate

where `{application}` is the application name and `{table}` is the perspective table. The input entity must be a JSON or XML document whose root element is `aggregate-searc``h`. Aggregate query parameters are given as child elements. URI query parameters map to the following element names:

| **URI Parameter** | **Element name** |
| --- | --- |
| `q` | `query` |
| `m` | `metric` |
| `f` | `grouping-fields` |
| `pair` | `pair` |
| `shards` | `shards` |
| `range` | `shards-range` |
| `xshards` | `x-shards` |
| `xrange` | `x-shards-range` |


Below is an example aggregate query request entity in XML:

```<aggregate-search>	<query>Size&gt;10000</query>	<metric>COUNT(*)</metric>	<grouping-fields>TOP(3,Sender.Person.Department)</grouping-fields>	<shards-range>2014</shards-range></aggregate-search>```

In JSON:

	{"aggregate-search": {		"query": "Size>10000",		"metric": "COUNT(*)",		"grouping-fields": "TOP(3,Sender.Person.Department)",		"shards-range": "2014"	}}

## Find Duplicates Command

An object with a given ID can be added to the same table in multiple shards. This is necessary for each shard to be a self-contained graph. But sometimes an application needs to determine which shards have objects with the same ID for a given table. The Find Duplicates command is optimized for this use case has the following form:

`GET /{application}/{table}/_duplicates[?{params}]`

where `{application}` is the application name and `{table}` is the name of the table to search. The optional `{params}` define which shards are searched:

* **`shards=shards`**: A comma-separated list of shard names. Either this or the `range` parameter can be specified, but not both.

* **`range=shard-from[,shard-to]`**: A starting shard name and optional ending shard name. All shards whose name falls between the given shard names (inclusive) are searched. If an ending shard name is not given all shards whose name is greater than or equal to the starting shard name are searched.

Either the `shards` or `range` parameter can be specified, but not both. If neither parameter is specified, all shards are searched. The result of the query is a `results` element containing a `totalobjects` value and a `docs` group, which contains one `doc` element for each object that was found in 2 or more shards. Below is an example:

```<results>	<totalobjects>3</totalobjects>	<docs>		<doc>			<field name="_ID">kUNaqNJ2ymmb07jHY9OPOw==</field>			<field name="shards">2014-01-01,2014-01-02</field>		</doc>	</docs></results>```

## Task Management Commands

Doradus OLAP performs automatic data aging by assigning an `expire-date` to shards via the Merge Shard command. When an application has at least one shard with an expire-date, a background data-aging task is automatically created, and its default schedule is to look for expired shards once per day at midnight. When the data-aging task executes, it looks for and deletes shards older than their assigned `expire-date`. (Deleting expired shards is efficient and does not require many resources.)

For most applications, the default data aging policy is sufficient. However, an application can change the schedule at which its data-aging task is performed by including a schedule declaration in its schema. In addition, the Doradus Task Manager service provides REST commands that allow dynamic interrogation and modification of tasks. These commands are described in this section.

### Get Task Status

The following commands get the current status of all tasks currently known to the Task Manager:

`GET /_tasks`

Alternatively, the tasks for a specific application or task can be obtained. Since OLAP applications use a single data-aging task, the following commands are all equivalent:

	GET /_tasks/{application}	GET /_tasks/{application}/*	GET /_tasks/{application}/*/data-aging

where {application} is an application name. The Get Task Status commands return a tasks document with one task group for each task containing its name, schedule, and most recent execution information. An example in XML:

```<tasks>	<task name="Email/*/data-aging">		<schedule>0 0 3 * *</schedule>		<state>Succeeded</state>		<last-scheduled-time>Tue Feb 18 13:48:00 PST 2014</last-scheduled-time>		<last-started-time>Tue Feb 18 13:49:02 PST 2014</last-started-time>		<last-finished-time>Tue Feb 18 13:49:03 PST 2014</last-finished-time>	</task>		<task name="OLAPEvents/*/data-aging">		<schedule>0 0 * * *</schedule>		<state>Undefined</state>	</task></tasks>```

In JSON:

	{"tasks": [		{"task": {			"name": "Email/*/data-aging",			"schedule": "0 0 3 * *",			"state": "Succeeded",			"last-scheduled-time": "Tue Feb 18 13:48:00 PST 2014",			"last-started-time": "Tue Feb 18 13:49:02 PST 2014",			"last-finished-time": "Tue Feb 18 13:49:03 PST 2014"		}},		{"task": {			"name": "OLAPEvents/*/data-aging",			"schedule": "0 0 * * *",			"state": "Undefined"		}}	]}

This example shows the status of data-aging tasks for two OLAP applications:

* `Email/*/data-aging`: This is the data-aging task for the `Email` application. Its schedule is "`0 0 3 * *`" (every day at 03:00). It was last execution was successful with the timestamps shown.

* `OLAPEvents/*/data-aging`: This is the data-aging task for the `OLAPEvents` application. It has the default schedule "`0 0 0 * *`" (every day at midnight) and has not yet executed.

### Modify Task

An OLAP application’s data-aging task can be modified with a PUT command that has no input entity. Because each OLAP application has a single data-aging task, the following commands are all equivalent:

	PUT /_tasks/{application}?{command}	PUT /_tasks/{application}/*?{command}	PUT /_tasks/{application}/*/data-aging?{command}

The possible values for `{command}` and its effect are:

* `start`:  Immediately starts the data-aging task (if not already running).

* `interrupt` (synonym: `stop`): Sends a signal to stop the data-aging task if it is running. The time it takes for the task to respond to an `interrupt` command is variable.

* `suspend`: Stops the data-aging task from being scheduled. If it is already running, the task keeps running until it is finished or interrupted.

* `resume`: Resumes scheduling of the data-aging task according to its schedule.

If successful, the command returns a `200 OK` response.

## OLAP Browser Interface

Primarily for testing and debugging, OLAP supports a data browsing URI which is intended to be used via a browser:

	GET /_olapp

(Notice the double "p".) This URI returns a web page the summarizes the currently-defined applications, their shards, and the tables present in each shard. Example:

<<<PIC>>>

Links in this page can be followed to interactively query data within each shard an

