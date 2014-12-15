[Table of Contents](https://github.com/dell-oss/Doradus/wiki/OLAP Databases: Table-of-Contents) | [Previous](https://github.com/dell-oss/Doradus/wiki/Fields-Parameter (OLAP)) | [Next](https://github.com/dell-oss/Doradus/wiki/Query-Results (OLAP))
<br>
[OLAP Object Queries](https://github.com/dell-oss/Doradus/wiki/OLAP-Object-Queries): Order Parameter
<hr />
The order parameter sorts the perspective objects by a specified field. In the simplest case, a scalar field belonging to the perspective table is chosen. Example:

	GET /Email/Message/\_query?q=Tags=Customer&range=0&o=Size

This sorts selected messages by Size in ascending order. The suffix ASC can be added after the sort field to explicitly request ascending order. Alternatively, the suffice DESC can be added to request descending sort order:

	GET /Email/Message/\_query?q=Tags=Customer&range=0&o=Size+DESC

If the sort field is MV, the smallest (ascending) or largest (descending) value for each object is chosen to decide the object's sort position.

The sort field can also belong to an object linked to the perspective table. When an extended field is used for sorting, the same field should also be requested in the query's field list. Example:

	GET /Email/Message/\_query?q=NOT Sender.Person.Name IS NULL&range=0  
	&o=Sender.Person.Name&f=Sender.Person.Name

This query returns all messages where `Sender.Person.Name` is not null, sorted by the sender's name, which is also returned.