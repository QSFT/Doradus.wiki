[Table of Contents](https://github.com/dell-oss/Doradus/wiki/Doradus Administration: Table-of-Contents) | [Previous](https://github.com/dell-oss/Doradus/wiki/List All Tenants) | [Next](https://github.com/dell-oss/Doradus/wiki/List Tenant)
<br>
[Multi-Tenant Configuration](https://github.com/dell-oss/Doradus/wiki/Multi-Tenant Configuration): List Tenant
<hr />
Details of a specific tenant can be listed with the following REST command:

`GET /_tenants/{tenant}`

Where {tenant} is the tenant name. This command returns all tenant details includes its name, the list all tenant user IDs and passwords, and any special options used to create the tenant. An example in XML is shown below:

<tenant name="Bibliotecha">

<users>

<user name="Uqyam0my7ivcm" password="r13dc42ppyu8"></user>

</users>

</tenant>