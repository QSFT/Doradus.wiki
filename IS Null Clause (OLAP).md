[Table of Contents](https://github.com/dell-oss/Doradus/wiki/OLAP Databases: Table-of-Contents) | [Previous](https://github.com/dell-oss/Doradus/wiki/Null-Values (OLAP)) | [Next](https://github.com/dell-oss/Doradus/wiki/Text-Contains-Clauses (OLAP))
<br>
[Doradus Query Language](https://github.com/dell-oss/Doradus/wiki/Doradus-Query-Language (OLAP)): IS Null Clause
<hr />
A scalar or link field can be tested for nullity by using the clause _`field IS NULL`_. Examples:

```  
LastName IS NULL
InternalRecipients IS NULL
Sender.MessageAddress.Person.Manager IS NULL  
```

The last example above uses a link path (described later). See the section [Quantifier Functions](https://github.com/dell-oss/Doradus/wiki/Quantifier-Functions (OLAP)) for examples of how `IS NULL` interacts with implicitly and explicitly quantified link paths.

An `IS NULL` clause can be negated with `NOT` as a clause prefix:

```
NOT LastName IS NULL
NOT InternalRecipients IS NULL
NOT Sender.MessageAddress.Person.Manager IS NULL
```