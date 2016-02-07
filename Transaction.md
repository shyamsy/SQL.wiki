##Transaction
* unit of work that is performed against a database
* units or sequences of work accomplished in a logical order
* manual fashion by a user or automatically

Club many SQL queries into a group that you want execute

##Properties of Transactions:
**->Atomicity:** All or none

**->Consistency:** ensures that the database properly changes states upon a successfully committed transaction.

**->Isolation:**enables transactions to operate independently of and transparent to each other.

**->Durability:** ensures that the result or effect of a committed transaction persists in case of a system failure

##Transaction Control:
**COMMIT:**save the changes

**ROLLBACK :**rollback the changes

**SAVEPOINT:**creates points within groups of transactions in which to ROLLBACK

**SET TRANSACTION:** Places a name on a transaction.



_Note:_ SQL Server doesn’t automatically roll back a transaction as a result of any failure