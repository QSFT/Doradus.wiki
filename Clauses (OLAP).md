[Table of Contents](https://github.com/dell-oss/Doradus/wiki/OLAP Databases: Table-of-Contents) | [Previous](https://github.com/dell-oss/Doradus/wiki/Query-Perspective (OLAP)) | [Next](https://github.com/dell-oss/Doradus/wiki/Clause-Negation-NOT (OLAP))
<br>
[Doradus Query Language](https://github.com/dell-oss/Doradus/wiki/Doradus-Query-Language (OLAP)): Clauses
<hr />
A DQL query is comprised of one or more Boolean expressions called _clauses_. Each clause examines a field that is related to perspective objects. The clause evaluates to true for a given object if the examined field matches the clause's condition. Example clauses are shown below:

```  
Name:Smith  
FirstName=John  
SendDate:[2001 TO "2005-06-31"]  
NOT Name:Jo*  
ALL(InternalRecipients).ANY(MessageAddress).Domain.Name = "dell.com"  
Manager^(3).LastName:Wright  
```

These examples show a variety of comparison types: qualified and unqualified fields, _contains_ and _equals_, ranges, pattern matching, quantifiers, and transitive searches.
