#SQL Server- String Functions
##CHAR()
SELECT CHAR(65)
##ASCII()

**SELECT ASCII(4)**

DECLARE @counter int = 1;
DECLARE @colString varchar(10) = 'AA%#&    ';

WHILE @counter <= DATALENGTH(@colString)
   BEGIN
   SELECT CHAR(ASCII(SUBSTRING(@colString, @counter, 1))) as [Character],
   ASCII(SUBSTRING(@colString, @counter, 1)) as [ASCIIValue]
     
   SET @counter = @counter + 1
   END
GO

##CHARINDEX()
SELECT CHARINDEX('sub','stringSUBstring')

SELECT CHARINDEX('NotIn','stringsubstring')

SELECT CHARINDEX('sub','stringSUBstringSUB',8)


##DIFFERENCE() 
###will return 0,1,2,3 or 4
SELECT DIFFERENCE('sub','stringSUBstringSUB',)

##LEFT()
SELECT LEFT('string',4)

##RIGHT()
SELECT RIGHT('string',4)

##LOWER()
SELECT LOWER('STring')

##UPPER()
SELECT UPPER('STring')

##LTRIM()
SELECT LTRIM('  STring  ')

##RTRIM()
SELECT RTRIM('  STring  ')

**SELECT LTRIM(RTRIM('  STring  '))**

##REPLACE()
SELECT REPLACE('string','st','The Lord of the ')

##REPLICATE()
SELECT REPLICATE('Ha',100)

##REVERSE
SELECT REVERSE('Malayalam')

##STR
SELECT STR(3.14159265359,6,5)

#NUMERIC Functions
##ABS()
SELECT  ABS(5)
SELECT  ABS(-5)

##CEILING()
SELECT CEILING(8.1)
SELECT CEILING(-8.1)

##FLOOR()
SELECT FLOOR(8.1)
SELECT FLOOR(-8.1)