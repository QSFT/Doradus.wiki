[Table of Contents](https://github.com/dell-oss/Doradus/wiki/Doradus Administration: Table-of-Contents) | [Previous](https://github.com/dell-oss/Doradus/wiki/Doradus Administration) | [Next](https://github.com/dell-oss/Doradus/wiki/Running Doradus Stand-Alone)
<br>
[Doradus Administration](https://github.com/dell-oss/Doradus/wiki/Doradus%20OLAP%20Databases): Installing and Running Doradus
<hr />
Doradus and Cassandra are both pure Java applications and can run on Windows, Linux, and OS X as console applications. On Windows, both can run as Windows services. Doradus can also be embedded within another application, meaning it runs in the same JVM. Though not documented here, Doradus and Cassandra can be set up to run as daemon services on Linux and OS X.

Doradus currently does not have source or binary bundles ready to download. (Coming soon: Maven builds!) The source code is available on Github: see the README file for general information about the project structure. When Doradus is compiled, it assumes a folder structure such as this:

    /Doradus
       /bin	   - for binary scripts
       /config	- for doradus.yaml and log4j.properties
       /lib	   - for doradus.jar and other dependent jar files

In this example, the folder `/Doradus` is the home folder, referred to throughout this document as `{doradus_home}`. Java 1.7 and Cassandra must be installed independently. In this document, Cassandra’s home folder is referred to as `{cassandra_home}`.

* [Running Doradus Stand-Alone](https://github.com/dell-oss/Doradus/wiki/Running Doradus Stand-Alone)
* [Embedding Doradus In Another Application](https://github.com/dell-oss/Doradus/wiki/Embedding Doradus In Another Application)
