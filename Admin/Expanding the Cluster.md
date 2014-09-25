[Table of Contents](https://github.com/dell-oss/Doradus/wiki/Doradus Administration: Table-of-Contents) | [Previous](https://github.com/dell-oss/Doradus/wiki/Two Node Configuration) | [Next](https://github.com/dell-oss/Doradus/wiki/Multi-Data Center Deployments)
<br>
[Deployment Guidelines](https://github.com/dell-oss/Doradus/wiki/Doradus%20OLAP%20Databases): Expanding the Cluster
<hr />

Additional nodes can be added to a cluster to increase processing and storage capacity. With a 3-node cluster, the recommended configuration is to use RF=2. Cassandra will distribute the data evenly within the cluster using a random partition scheme. An example 3-node cluster is illustrated below:

![](https://raw.githubusercontent.com/wiki/dell-oss/Doradus/images/image_4.png)

**Figure 5 – Expanded Cluster: 3 Nodes, RF=2**

In this configuration, every record is stored on a primary node according to its key, but RF=2 causes the record to be replicated to one other node. Hence, each node will have roughly 2/3’s of the database’s total records. Full database services are available if any single process or node fails. Each Doradus instance is configured to distribute requests among all Cassandra instances.

Going further up the scalability ladder, below is an example of a 5-node configuration with RF=3:

![](https://raw.githubusercontent.com/wiki/dell-oss/Doradus/images/image_5.png)

**Figure 6 – Expanded Cluster: 5 Nodes, RF=3**

In this example, RF=3 means that every record will be stored on a primary node and then replicated to two other nodes. This means each node has roughly 3/5’s of all data. Up to 2 nodes can fail and all database services will remain available. This provides increased scalability and fault tolerance.
