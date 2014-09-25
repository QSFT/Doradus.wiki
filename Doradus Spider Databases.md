[Table of Contents](https://github.com/dell-oss/Doradus/wiki/Spider Databases: Table-of-Contents) | Previous | [Next](https://github.com/dell-oss/Doradus/wiki/Architecture (Spider))
<hr />
This document describes the Doradus Spider database, which is a Doradus server configured to use the Spider storage service to manage data. The Spider storage manager provides flexible indexing and update features that benefit specific types of applications. This document describes the unique features of the Spider service, including its data model, query language, and REST API commands.

Doradus Spider builds upon the Doradus core data model and query language (DQL). This document provides an overview of these topics and provides Spider-specific examples. The following documents are also available:

* **[Doradus OLAP Databases](https://github.com/dell-oss/Doradus/wiki/Doradus OLAP Databases)**: Describes the features, data model extensions, and REST commands specific to Doradus OLAP, which is an alternative storage service to Doradus Spider.

* **[Doradus Administration](https://github.com/dell-oss/Doradus/wiki/Doradus-Administration)**: Describes how to install and configure Doradus for various deployment scenarios, and operational topics such as security, monitoring, and the JMX API.

This document is organized into the following sections:

* **[Architecture](https://github.com/dell-oss/Doradus/wiki/Architecture (Spider))**: An overview of the Doradus architecture. The Doradus OLAP and Doradus Spider databases are compared.

* **[Spider Database Overview](https://github.com/dell-oss/Doradus/wiki/Spider-Database-Overview)**: An overview of the Spider database including its unique features and the type of applications it is best suited for.

* **[Spider Data Model](https://github.com/dell-oss/Doradus/wiki/Spider-Data-Model)**: Describes core Doradus data model concepts and describes the extensions specific to Doradus Spider.

* **[Doradus Query Language (DQL)](https://github.com/dell-oss/Doradus/wiki/Doradus-Query-Language (Spider))**: A detailed description of DQL concepts including extensions specific to Doradus Spider databases.

* **[Spider Object Queries](https://github.com/dell-oss/Doradus/wiki/Spider-Object-Queries)**: Describes the Object Query type including parameters and output results in XML and JSON.

* **[Spider Aggregate Queries](https://github.com/dell-oss/Doradus/wiki/Spider-Aggregate-Queries)**: Describes the Aggregate Query type including parameters and output results in XML and JSON.

* **[Spider REST Commands](https://github.com/dell-oss/Doradus/wiki/Spider-REST-Commands)**: Describes the REST commands supported by Spider databases for application management, updates, queries, and task management.

## Recent Changes

The following changes were made to reflect new features for the v2.2 release:

* The `TOP` and `BOTTOM` functions allow the limit parameter to be 0, which causes all groups to be returned. This allows all groups to be returned in metric-value order instead of grouping-field-value order.

* Link paths in query selection expressions can now begin with a `WHERE` filter. Such outer or "zero level" `WHERE` filters are applied to perspective objects.

* The semantics of using `IS NULL` clauses with link paths has changed. The section **Quantifiers with IS NULL** reflects the new behavior.

* In an aggregate function that uses a text grouping field, the `INCLUDE` and `EXCLUDE` functions now treat the included/excluded values as case-insensitive. Also, text values can use wildcards `?` and `*`.