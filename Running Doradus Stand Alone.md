[Table of Contents](https://github.com/dell-oss/Doradus/wiki/Doradus Administration: Table-of-Contents) | [Previous](https://github.com/dell-oss/Doradus/wiki/Installing and Running Doradus) | [Next](https://github.com/dell-oss/Doradus/wiki/Embedding Doradus In Another Application)
<br>
[Installing and Running Doradus](https://github.com/dell-oss/Doradus/wiki/Doradus%20OLAP%20Databases): Running Doradus Stand Alone
<hr />

Doradus can be run as a console application with a script in the `{doradus_home}/bin` directory such as this:

`java -cp "../lib/*:../config/*" com.dell.doradus.core.DoradusServer`

This is assumes Java 1.7 is visible in the script’s `path`. The files `doradus.yaml` and `log4j.properties` must be visible in the JVM’s resource path, although their location can be set with the JVM defines `-Ddoradus.config` and `-Dlog4j.configuration` respectively. Example:

	java -Dlog4j.configuration=file:/Doradus/mylog4j.properties \
		-Ddoradus.config=file:/Doradus/mydoradus.yaml \
		...

Most `doradus.yaml` parameters can be overridden with command line arguments by prepending a "-" to the parameter name. For example, `doradus.yaml` defines `restport: 1123`, which sets the REST API listening port number. To override this to 5711, add the command line argument:

<pre>
java -cp "../lib/*:../config/*" com.dell.doradus.core.DoradusServer <b>-restport 5711</b>
</pre>

For list value parameters, separate the values with commas and no spaces immediately after the argument name.  For example:

<pre>
-tls_cipher_suites TLS_ECDH_RSA_WITH_AES_128_CBC_SHA,TLS_ECDH_RSA_WITH_AES_256_CBC_SHA
</pre>

On Windows, Doradus can also be installed and managed as a service using the Apache Commons Daemon component. See [http://commons.apache.org/proper/commons-daemon/procrun.html](http://commons.apache.org/proper/commons-daemon/procrun.html) for more information.

Doradus assumes that Cassandra is started independently. Doradus connects to Cassandra at the `dbhost` address(es) and `dbport` number defined in `doradus.yaml`. If no configured Cassandra nodes are available when Doradus starts, it will reattempt to connect every 30 seconds. Until a connection is successful, most REST API calls will return a `503 Service Unavailable` response.

Doradus expects Cassandra version 2.0 or higher. It can connect to Cassandra using either the Thrift or CQL API, but there are upgrade limitations for existing databases created with previous Doradus versions. Cassandra API options are described in the section [Doradus Configuration Files](https://github.com/dell-oss/Doradus/wiki/Doradus Configuration Files).
