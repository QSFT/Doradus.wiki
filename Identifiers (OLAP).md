[Table of Contents](https://github.com/dell-oss/Doradus/wiki/OLAP Databases: Table-of-Contents) | [Previous](https://github.com/dell-oss/Doradus/wiki/Motivation (OLAP)) | [Next](https://github.com/dell-oss/Doradus/wiki/Application (OLAP))
<br>
[OLAP Data Model](https://github.com/dell-oss/Doradus/wiki/OLAP-Data-Model): Identifiers
<hr />
Applications, tables, fields, and other definitions must have a name, called an _identifier_. With Doradus, identifiers must begin with a letter and consist only of letters, numbers, and underscores (_). Letters can be upper- or lower-case, however identifiers are case-sensitive (e.g., `Email, Log_Data, H1L4`). An exception to the first-letter rule are _alias_ names, which must begin with a dollar sign (e.g., `$SalesEmails`).

Pre-defined _system identifiers_ begin with an underscore. Because user-defined identifiers cannot begin with an underscore, all system identifiers are reserved. Example system identifiers are `_ID`, `_all`, and `_applications`.