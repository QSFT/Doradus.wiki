[Table of Contents](https://github.com/dell-oss/Doradus/wiki/OLAP Databases: Table-of-Contents) | [Next](https://github.com/dell-oss/Doradus/wiki/Architecture (OLAP))
<hr />
This document describes the Doradus OLAP database, which is a Doradus server configured to use the OLAP storage service to manage data. A Doradus OLAP database offers unique performance and storage advantages that benefit specific types of applications. This document describes the unique features of Doradus OLAP, its data model, and its REST commands.



Doradus OLAP builds upon the Doradus core data model and query language (DQL). This document provides an overview of these topics and provides OLAP-specific examples. The following documents are also available:

- **[Doradus Spider Database](https://github.com/dell-oss/Doradus/wiki/Doradus-Spider-Databases)**: Describes the features, data model extensions, and REST commands specific to the Doradus Spider Database.
- **[Doradus Administration](https://github.com/dell-oss/Doradus/wiki/Doradus-Administration)**: Describes how to install and configure Doradus for various deployment scenarios, and it describes the JMX commands provided by the Doradus Server.

This document is organized into the following sections:

- **[Architecture](https://github.com/dell-oss/Doradus/wiki/Architecture (OLAP))**: An overview of the Doradus architecture. The Doradus OLAP and Doradus Spider databases are compared.
- **[OLAP Database Overview](https://github.com/dell-oss/Doradus/wiki/OLAP-Database-Overview)**: An overview of an OLAP database including its architecture, unique features, the types of applications it is best suited for, and an example application schema.
- **[OLAP Data Model](https://github.com/dell-oss/Doradus/wiki/OLAP-Data-Model)**: Describes core Doradus data model concepts and extensions specific to Doradus OLAP such as xlinks.
- **[Doradus Query Language (DQL)](https://github.com/dell-oss/Doradus/wiki/Doradus-Query-Language (OLAP))**: A detailed description of DQL: perspectives, clauses, link paths, etc.
- **[OLAP Object Queries](https://github.com/dell-oss/Doradus/wiki/OLAP-Object-Queries)**: Describes the Object Query type including parameters and output results in XML and JSON.
- **[OLAP Aggregate Queries](https://github.com/dell-oss/Doradus/wiki/OLAP-Aggregate-Queries)**: Describes the Aggregate Query type including parameters and output results in XML and JSON.
- **[OLAP REST Commands](https://github.com/dell-oss/Doradus/wiki/OLAP-REST-Commands)**: Describes the REST commands supported by OLAP databases for schema definition, updates, queries, and shard management.

## **Recent Changes**

The following changes were made to reflect new features for the v2.3 release:

* In object queries, the order parameter (&o) now supports multiple sort fields. Example: `&o=LastName,FirstName.`
* The application schema `key` property is now optional. A key is only needed in a schema change or delete request when the applications was originally defined with a key.
* The transitive function (^) now allows postfix `WHERE` filters as in `Manager^.WHERE(LastName=Smith)`.
* Doradus OLAP provides new REST commands that allow deeper inspection of shard statistics.
* Aggregate queries support new `FIRST` and `LAST` grouping functions, which limit group results based on group names instead of metric values.
* Aggregate queries that use the `TOP`, `BOTTOM`, `FIRST`, or `LAST` functions can be “flattened” by adding the REST parameter `&flat=true`. This allows a more predicable output size for multi-level queries.
* Object queries now support paged queries using the continuation parameters “continue at” (&e) and “continue greater than” (&g).
