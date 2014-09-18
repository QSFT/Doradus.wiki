[Table of Contents](https://github.com/dell-oss/Doradus/wiki/OLAP Databases: Table-of-Contents) | [Previous](https://github.com/dell-oss/Doradus/wiki/Text-Contains-Clauses (OLAP)) | [Next](https://github.com/dell-oss/Doradus/wiki/Equality-Clauses (OLAP))
<br>
[Doradus Query Language](https://github.com/dell-oss/Doradus/wiki/Doradus-Query-Language (OLAP)): Range Clauses
<hr />
Range clauses can be used to select a scalar field whose value falls within a specific range. (Range clauses are not allowed on link fields or the `_ID` field.) The math operators `=`, `<`, `<=`, and `>=` are allowed for numeric fields:

```
Size > 10000
LastName <= Q
```

Doradus also allows _bracketed_ ranges with both _inclusive_ ([]) and _exclusive_ ({ }) bounds. For example:

`Size = [1000 TO 50000}`

This is shorthand for:

`Size >= 1000 AND Size < 50000`

Text fields can also use bracketed range clauses:

`FirstName={Anne TO Fred]`

This clause selects all objects whose `FirstName` is greater than but not equal `Ann` and less than or equal to `Fred`.

For range clauses, ":" and "=" are identical – both perform an _equals_ search. Hence, the previous example is the same as:

`FirstName:{Anne TO Fred]`