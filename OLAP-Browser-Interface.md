[Table of Contents](https://github.com/dell-oss/Doradus/wiki/OLAP Databases: Table-of-Contents) | [Previous](https://github.com/dell-oss/Doradus/wiki/Task-Management-Commands) | Next
<br>
[OLAP REST Commands](https://github.com/dell-oss/Doradus/wiki/OLAP-REST-Commands): OLAP Browser Interface
<hr />
Primarily for testing and debugging, OLAP supports a data browsing URI which is intended to be used via a browser:

	GET /_olapp

(Notice the double "p".) This URI returns a web page that summarizes the currently-defined applications, their shards, and the tables present in each shard. Example:

![](https://raw.githubusercontent.com/wiki/dell-oss/Doradus/images/OlappBrowserExample.png)

Links in this page can be followed to interactively query data within each shard and perform simple queries.
