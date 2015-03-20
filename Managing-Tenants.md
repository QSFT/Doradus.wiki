[Table of Contents](https://github.com/dell-oss/Doradus/wiki/Doradus Administration: Table-of-Contents) | [Previous](https://github.com/dell-oss/Doradus/wiki/Multi Tenant Operation) | [Next](https://github.com/dell-oss/Doradus/wiki/Creating a New Tenant)
<br>
[Multi-Tenant Configuration](https://github.com/dell-oss/Doradus/wiki/Multi-Tenant Configuration): Managing Tenants
<hr />
The REST commands to create, modify, and delete tenants are considered privileged operations, hence they must be accompanied with valid super user credentials. REST commands use *basic authorization* (basic auth), which means credentials are passed using the `Authorization` header:

Authorization: Basic xxx

Where xxx is the user ID and password, separated by a colon, and then base64 encoded. For example, if the super user and password are `cassandra:Cassandra`, the header would look like this:

Authorization: Basic Y2Fzc2FuZHJhOmNhc3NhbmRyYQo=