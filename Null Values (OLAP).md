[Table of Contents](https://github.com/dell-oss/Doradus/wiki/OLAP Databases: Table-of-Contents) | [Previous](https://github.com/dell-oss/Doradus/wiki/Literals (OLAP)) | [Next](https://github.com/dell-oss/Doradus/wiki/IS-NULL-Clause (OLAP))
<br>
[Doradus Query Language](https://github.com/dell-oss/Doradus/wiki/Doradus-Query-Language (OLAP)): Null Values
<hr />
A field that has no value for a given object is _null_. Doradus treats null as a "value" that will not match any literal. For example, the clause `Size=0` will be false if the `Size` field is null. This means that `NOT(clause)` will be true if _`clause`_ references a null field.

For Boolean fields, this may be a little unintuitive: assume a Boolean field `IsInternal` is null for a given object. Then:

```  
IsInternal=true       // false
IsInternal=false      // false
NOT IsInternal=true   // true
NOT IsInternal=false  // true  
```

In other words, a null Boolean field is neither true nor false, so comparison to either value will always be false, and negating such a comparison will always be true.
