[Table of Contents](https://github.com/dell-oss/Doradus/wiki/Spider Databases: Table-of-Contents) | [Previous](https://github.com/dell-oss/Doradus/wiki/Null-Values (Spider)) | [Next](https://github.com/dell-oss/Doradus/wiki/Text-Contains-Clauses (Spider))
<br>
[Doradus Query Language](https://github.com/dell-oss/Doradus/wiki/Doradus-Query-Language (Spider)): IS Null Clause
<hr />

A scalar or link field can be tested for nullity by using the clause `field IS NULL`. Examples:

	LastName IS NULL
	InternalRecipients IS NULL
	Sender.MessageAddress.Person.Manager IS NULL

The last example above uses a link path (described later). See the section **[Quantifier Functions](https://github.com/dell-oss/Doradus/wiki/Quantifier-Functions (Spider))** for examples of how `IS NULL` interacts with quantified link paths.

An `IS NULL` clause can be negated with `NOT` as a clause prefix:

	NOT LastName IS NULL
	NOT InternalRecipients IS NULL
	NOT Sender.MessageAddress.Person.Manager IS NULL