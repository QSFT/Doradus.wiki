[Table of Contents](https://github.com/dell-oss/Doradus/wiki/Doradus Administration: Table-of-Contents) | Previous | [Next](https://github.com/dell-oss/Doradus/wiki/Installing and Running Doradus)
<hr />
This document provides configuration and operation guidelines for the Doradus database management system. It provides information on the following topics:

* Deploying Doradus in a minimal environment.

* Expanding the deployment to accommodate additional capacity.

* Security considerations and configuration.

* Cassandra and Doradus configuration options.

* Monitoring Doradus and Cassandra via JMX.

The following documents are also available:

* **[Doradus OLAP Databases](https://github.com/dell-oss/Doradus/wiki/Doradus OLAP Databases)**: Describes the features, data model extensions, and REST commands specific to the Doradus OLAP service.

* **[Doradus Spider Databases](https://github.com/dell-oss/Doradus/wiki/Doradus Spider Databases)**: Describes the features, data model extensions, and REST commands specific to the Doradus Spider service.

## Recent Changes

The following changes were made to reflect new features for the v2.2 release:

* Doradus now uses Cassandra 2.x and can use either the Thrift or CQL API. Information has been added to configure both Cassandra and Doradus to use CQL.
