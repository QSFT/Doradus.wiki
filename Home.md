Welcome to the Doradus wiki! Below are links to topics about Doradus. We'll add new articles, FAQs, and whatnot over time.

See the README file in the root folder for an overview of Doradus and general information such as how to build Doradus, dependencies, and how to start the server. More pages with client examples are coming -- links to these will be posted here.

# General Information

- Doradus History: [The Doradus Story](https://github.com/dell-oss/Doradus/wiki/The-Doradus-Story)
- Contributors: [Doradus Contributors](https://github.com/dell-oss/Doradus/wiki/Contributors)

# What's Cooking?

We're currently working on the Doradus 2.2 release (v2.2). New features planned for this release are summarized below:

- New data types: OLAP will support *float* and *double*, which are 32- and 64-bit floating point types. Floating point constants will be supported in DQL, and queries will return floating-point values when appropriate.

- Additional MV scalar types: OLAP will allow all scalar field types to be multi-valued. MV scalar fields are treated as *sets*, meaning duplicates are not preserved.

- Cassandra upgrade: Doradus will support the Cassandra 2.x release, and the CQL API will be available as an alternative to Thrift. (We'll eventually phase-out support for Thrift as the CQL interface becomes proven.)

- Performance and memory improvements: Several things are being done to improve query/load performance and reduce memory requirements, especially in OLAP.

- Regression tests: With v2.2, the test-processor module was converted to pure Java. It is being added to the open source tree along with our regression tests. We run the regression tests with each build, and we add tests for new features and bugs as needed.

v2.2 will also include bug fixes and other minor new features. Some of these features are already implemented. All of them should be complete by end of July.

A note on CQL: Support for the CQL API should be considered experimental until we get more testing with it. CQL also imposes a one-time backward compatibility break: If you have a pre-v2.2 Doradus database, it will work with v2.2 but only using the Thrift API. If you want to try CQL, you have to start with an empty Cassandra database, start Doradus, and let it create the new Keyspace and ColumnFamilies. Once created, the database can use either Thrift or CQL interchangeably. Initial results show that CQL may be a little faster than CQL.

# License

Doradus uses the Apache License version 2.0. See LICENSE.txt or the [Apache License](http://www.apache.org/licenses/) page for details.

A number of open source third party libraries are also used. See NOTICE.txt for details.

Doradus is Copyright 2014, Dell Inc. For now, we're only allowing Doradus team members to push updates, but anyone can download and fork the code.