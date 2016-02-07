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






##Lock Escalation