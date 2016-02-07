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

###/*Create a table using below quesy*/

SET NOCOUNT ON;

IF DB_ID('testdb') IS NULL CREATE DATABASE testdb;

USE testdb;

IF OBJECT_ID('dbo.T1', 'U') IS NOT NULL DROP TABLE dbo.T1;

IF OBJECT_ID('dbo.T2', 'U') IS NOT NULL DROP TABLE dbo.T2;

CREATE TABLE dbo.T1
(

keycol INT NOT NULL PRIMARY KEY,

col1 INT NOT NULL,

col2 VARCHAR(50) NOT NULL

);

INSERT INTO dbo.T1(keycol, col1, col2) VALUES

(1, 101, 'A'),
(2, 102, 'B'),
(3, 103, 'C');

CREATE TABLE dbo.T2 (
keycol INT NOT NULL PRIMARY KEY,
col1 INT NOT NULL,
col2 VARCHAR(50) NOT NULL
);

INSERT INTO dbo.T2(keycol, col1, col2) VALUES
(1, 201, 'X'),
(2, 202, 'Y'),
(3, 203, 'Z');

**/*Transaction example1 */**

BEGIN TRAN

INSERT INTO dbo.T1(keycol, col1, col2) VALUES(4, 101, 'C');

INSERT INTO dbo.T2(keycol, col1, col2) VALUES(4, 201, 'X');

--Rollback

COMMIT TRAN

SELECT * from T1


**/*Transaction Example2*/**

BEGIN TRAN

UPDATE dbo.T1 SET col2 = 'BB' WHERE keycol = 2;

--Rollback

Commit tran

SELECT * from T1


**Run the following query it tab1**

BEGIN TRAN

UPDATE dbo.T1 SET col2 = 'BB' WHERE keycol = 2;

**Then, run the following in tab2**

SET LOCK_TIMEOUT 5000;  --Msg 1222 , Lock request time out period exceeded.

SELECT * FROM dbo.T1

--SET LOCK_TIMEOUT -1 --Default timeout , Unlimited

##SAVEPOINT command

SAVEPOINT SAVEPOINT_NAME

ROLLBACK TO SAVEPOINT_NAME

###Example:
IF OBJECT_ID('CUSTOMERSnew', 'U') IS NOT NULL DROP TABLE CUSTOMERSnew

CREATE TABLE CUSTOMERSnew
(
	ID INT NOT NULL PRIMARY KEY,
	NAME VARCHAR(50),
	AGE INT,
	ADDRESS1 VARCHAR(50),
	SALARY INT
)

INSERT INTO CUSTOMERSnew (ID, NAME, AGE,ADDRESS1,SALARY)
VALUES

(1, 'Nishanth',32, 'Kerala', 2000),
(2 ,'Shyam',25, 'Punjab',1500),
( 3 , 'Venkat', 23, 'AP',2000),
( 4,'Chaitali',25, 'Mumbai',6500),
(5, 'Hardik', 27, 'Bhopal', 8500),
(6 , 'Komal', 22,  'MP', 4500),
(7 ,'Muffy', 24,'Indore',10000)


SELECT * from CUSTOMERSnew

BEGIN TRANSACTION

DELETE FROM CUSTOMERSnew
     WHERE AGE = 25

ROLLBACK 


SELECT * from CUSTOMERSnew


/*SAVEPOINT*/

BEGIN Tran
SAVE TRAN SP1
DELETE FROM CUSTOMERSnew WHERE ID=1;

SAVE TRAN SP2
DELETE FROM CUSTOMERSnew WHERE ID=2;

SAVE TRAN SP3
DELETE FROM CUSTOMERSnew WHERE ID=3;


ROLLBACK tran SP3


##Isolation Levels

Isolation levels allow you to control the consistency level when multiple processes might be running concurrently.

_Four isolation levels based on locking and blocking that implement a pessimistic concurrency model_

1. read committed
2. read uncommitted
3. repeatable read
4. serializable

_two isolation levels based on row versioning that implement an optimistic model_

5. snapshot
6. read committed snapshot

##consistency-related problems

* Dirty reads
* Lost updates
* Nonrepeatable reads (also known as inconsistent analysis)
* Phantoms

##Read Uncommitted
User will not request for shared lock. So he will not be in conflict with session that modify data.
Which means he can read data that is not locked exclusively, and will not interfere with processes that modify the data.

**Disadvantage:** uncommitted changes can be read i.e. dirty reads

Worst isolation level in terms of consistency but the best in terms of concurrency.





##Lock Escalation