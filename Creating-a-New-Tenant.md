[Table of Contents](https://github.com/dell-oss/Doradus/wiki/Doradus Administration: Table-of-Contents) | [Previous](https://github.com/dell-oss/Doradus/wiki/Managing Tenants) | [Next](https://github.com/dell-oss/Doradus/wiki/List All Tenants)
<br>
[Multi-Tenant Configuration](https://github.com/dell-oss/Doradus/wiki/Multi-Tenant Configuration): Creating a New Tenant
<hr />
A new tenant is created with the REST command:

POST /_tenants

This command must include a message body that minimally identifiers the new tenant’s name. Optionally, the command can define one or more tenant users and/or tenant options. An example in XML is shown below:

<tenant name="HelloKitty">

<users>

<user name="Katniss" password="Everdeen"/>

</users>

<options>

<option name="ReplicationFactor">3</option>

</options>

</tenant>

In JSON:

{"HelloKitty": {

"users": {

"Katniss": {"password": "Everdeen"}

},

"options": {

"ReplicationFactor": "3"

}

}}

Only the new tenant name (`HelloKitty`) is required. Optionally, one or more tenant user/password can be defined (e.g., `Katniss`/`Everdeen`) with a `users` group. A tenant `options` group is also allowed, though the only option currently supported is `ReplicationFactor`. When set, this option overrides the `replication_factor` defined with the `ks_defaults` parameter (in doradus.yaml).

When a `POST /_tenants` command is received, if the given tenant already exists, a `409 Conflict` error response is returned. (This means tenant creation is not idempotent—a POST of the same request will produce an error.) If the tenant does not already exist, the following occurs:

A new keyspace is created using the tenant name. If the option `ReplicationFactor` is specified, it is used for the new keyspace. All other defaults come from the doradus.yaml parameter `ks_defaults`.

If no tenant users are specified, a new random user ID and password are chosen for the tenant.

CQL commands are issued to create all new tenant user IDs/passwords and authorize them for full access to the new keyspace. The Cassandra user is named `{tenant}_{user}` so that user names are unique across tenants. The Cassandra user can be used for direct access to Cassandra.

The keyspace is initialized by creating the `Applications` and `Tasks` ColumnFamilies.

The tenant’s definition is written to the `Applications` CF so it can be recovered if needed.

The POST command returns the new tenant’s full definition, including name, user IDs/passwords, and options using the same document format shown above.