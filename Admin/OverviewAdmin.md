Doradus Administration

# Overview

This document provides configuration and operation guidelines for the Doradus database management system. It provides information on the following topics:

* Deploying Doradus in a minimal environment.

* Expanding the deployment to accommodate additional capacity.

* Security considerations and configuration.

* Cassandra and Doradus configuration options.

* Monitoring Doradus and Cassandra via JMX.

The following documents are also available:

* **Doradus Data Model and Query Language**: Provides a detailed description of the core Doradus data model, query language (DQL), and object and aggregate query commands.

* **Doradus OLAP Database**: Describes the features, data model extensions, and REST commands specific to the Doradus OLAP service.

* **Doradus Spider Database**: Describes the features, data model extensions, and REST commands specific to the Doradus Spider service.

## Recent Changes

The following changes were made to reflect new features for the v2.2 release:

* Doradus now uses Cassandra 2.x and can use either the Thrift or CQL API. Information has been added to configure both Cassandra and Doradus to use CQL.
