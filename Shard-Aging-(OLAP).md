[Table of Contents](https://github.com/dell-oss/Doradus/wiki/OLAP Databases: Table-of-Contents) | [Previous](https://github.com/dell-oss/Doradus/wiki/Cross-shard-Relationships:-Xlinks (OLAP)) | [Next](https://github.com/dell-oss/Doradus/wiki/Doradus-Query-Language (OLAP))
<br>
[OLAP Data Model](https://github.com/dell-oss/Doradus/wiki/OLAP-Data-Model): Shard Aging
<hr />
When at least one shard is assigned an expiration date, Doradus OLAP automatically creates a background `data-aging` task that checks for and deletes expired segments once per day. Optionally, the schedule of an application's `data-aging` task can be explicitly controlled in the schema via the aging-check-frequency application option.