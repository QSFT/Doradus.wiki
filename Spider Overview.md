[Table of Contents](https://github.com/dell-oss/Doradus/wiki/Spider Databases: Table-of-Contents) | [Previous](https://github.com/dell-oss/Doradus/wiki/Starting a Spider-Database) | [Next](https://github.com/dell-oss/Doradus/wiki/When Spider Works Best)
<br>
[Spider Database Overview](https://github.com/dell-oss/Doradus/wiki/Spider-Database-Overview): Spider Overview
  <hr />
Doradus is a server application that runs on top of a NoSQL database, providing high-value features that make the database easier to use and more valuable to applications. Doradus currently runs on top of the Cassandra database, though its architecture allows it to use other persistence engines. The architecture also allows different *storage services* to be used, each offering indexing, storage, and query techniques that benefit specific application types.

Spider is a one of the available storage services: the other is the OLAP service. Spider supports the core Doradus data model and query language (DQL) and extends these with the following unique features:

* **Fully-inverted indexing**: Spider offers *field analyzers* that can index all scalar fields of all objects. Dictionaries and term vectors are used for text fields, and trie trees are used for numeric and timestamp fields. These techniques provide efficient searching for full and partial values as well as range searching.

* **Stored-only fields**: Indexing can selectively be disabled for scalar fields so they can be stored and retrieved without consuming indexing space.

* **Dynamic fields**: Fields do not have to be predefined in the schema and can be added dynamically on a per-object basis. Dynamically-added fields are fully indexed. Objects in the same table can have different sets of fields. An object can even have millions of fields.

* **Query extensions**: Spider fully supports DQL object and aggregate queries and provides extensions that leverage fully-inverted indexing. For example, in addition to field-specific *term*, *phrase*, and *equality* clauses, Spider allows "any field" clauses that perform these searches on all fields within a table, including dynamically-added fields.

* **Extended aggregate grouping**: Spider extends Doradus aggregate queries with special *compound* and *composite grouping* features. Compound grouping allows one or more metric functions to be computed with multiple grouping sets using a single pass through the data. Composite grouping performs group-level "roll-up" metric computations for non-leaf groups.

* **Statistics**: Spider allows aggregate queries to be predefined in the schema as *statistics*, which are computed and refreshed in background tasks. Whole or partial statistic sets can then be retrieved quickly via the REST API. This allows complex, longer-running aggregate queries to be computed asynchronously while allowing applications to quickly retrieve the latest values.

* **Table-level sharding**: Traditional inverted indexing techniques experience performance issues when the number of indexed objects grows to millions and beyond. Spider offers table-level, time-based *sharding*, which automatically splits indexing records into time-based shards, which maintain efficient search performance for time-oriented queries. Both scalar and link fields can leverage time-based sharding.

* **Table-level aging**: Spider allows each table to define a timestamp *aging* field, which is used to automatically delete expired objects. Data aging is performed in background tasks with definable schedules.

* **Background tasks**: In addition to statistics refreshing and data aging, Spider uses background tasks to perform data integrity and management tasks. For example, tasks can be requested to re-index a field whose type has changed or to delete obsolete data for a deleted field. All background tasks have independent cron-based schedules, and REST commands are provided to start, stop, and modify individual tasks.