SQL Notes in Udemy:

\-Non numeric fields should be enclosed in single quotes.

\-NULL is not equal to space or blank

\-count function doesn't count null rows.(ex : if you are performing count on single column and it has total 10 rows out of which 5 rows are null then count returns just 5.

\-select into (select \* into dim\_bk from dim\_table) -- does two things 1.creates structure and then transfer data from dim\_table -> dim\_bk)

\-If you only want structure not data then use (select \* into dim\_bk from dim\_table where 1=2)  where 1=2 throw falls so no data is sent just structure is created.

\-primary key is a unique identifier of a row and it will not accept null and duplicates.

\-primary key should be for only one column.

\-unique allows null but only one null it allows

\-diff btwn primary a=key and unique is pk doesn't allow null whereas unique will allow null and only one null it allows

\-5 constraints - PK,NOT NULL, UNIQUE, DEFAULT, CHECK

\-Auto Increment - identity(1,1) 1 - starting point, 1 is increment value.

\-update tablename set columname1 = value1, columnname2=value2.

\-Delete operation doesn't reset autoincrement function(it continues where it left after deletion) whereas truncate resets autoincrement function(it starts from first even when a table is truncated.

\-stuff('hello',2,3,x) -> hxo (position based replacement of texts)

\-space(1)  ==  ' '

\-if you combine or concatenate anything with null then the result will be null.

\-concat\_ws(space(1),firstname,lastname) ==> concat with separator..

\-charindex(' ',fullname,searchposition) ->returns the position of character space and it is used for splitting the names in one column and when left() cannot be used because dynamic length of first name. ex: left(fullname,charindex(' ',fullname)-1)

\-Getdate()  ->provide curent date approximaton in seconds

\-sysdatetime()  ->provide accurate current date

\-Datefromparts(2023,01,11)  -> it will show where to enter year date and mnth values accordinly so no confusion.

\-Datetimefromparts(2023,01,11,8,20,13,00) ->2023-01-11 8:20:13:00

\-Datepart(MM,Getdate()) -> 07(returns integer as otput)

\-Datename(MM,Getdate()) -> July(rturns text as output(weekday/monthname))  --> if you want to fetch month name from a date then this function is used.

\-format(Getdate(),'MMM') -> Returns month namme in 3 letters. in format - year - yy or yyyy, day - dd or ddd-fri  , mm- minutes,MM- 07(Month num) , mmm - Month name.('yyyy-MM-dd hh:mm:ss'), this functin helps to format based on our need.

\-FORMAT() converts date or number into a formatted string for display purposes.

\-Dateadd(year,1,getdate()) - adds one year.

\-datediff(year,datefromparts(2023,03,01),getdate())

\-EOMONTH(Getdate(),0) - 0 indcates crrent month latdate o the month . EOMOnth(getdte(),1) adds one month and gives the end date of themonth.

\-doconsider while creting int choose appropriate tinyint(1byte),smallint(2byte),int(4 byte) an bigint(8 byte) make sur to se;lect lowest space and also the range of values shuldnt breach for ex 0 - 255 range of tinyint if the value has -1 or 256, it will throw an error.

\-doubleclick on tablename and press alt+f1 -- to get the details about the table

\-in decimal and numeric ->precision means tota nmbe of digit and scale means total number of digt after .   ex; 92.45 precisin - 4, scale -2

decimal(38,4) 38 is precision 4 is scale and scale <=precision it cnnot be more than precision.

decimal - 1-9 , 10-19, 20-28, 29-38 pecision ha storage type.



exact datatype - int, smallint, tinyint, bigint  -- no deimal values

approx datatypes - float , decimal, nmeric, real, money, smallmoney



\-By default char , varchar stones onle one character like 'a','b', unless you specifiy it.

\-char is fixed lenght irrespective of siz of the strig. max size 8000 chars

\-varchar is variabe length respective of size of the string. max size is 8000 chars

\-nvarhar or nchar  n denotes unicode it consumes 2 bytes of memory max size is 8000/2 = 4000(as it is consuming  bytes per char

\-VARCHAR stores ASCII text using 1 byte per character, while NVARCHAR stores Unicode text using 2 bytes per character and is used for multi-language support.

\-Use NVARCHAR when: Names can be in multiple languages,User input (global apps),Address, comments, chat messages ,Emojis or special symbols.

\-Use NVARCHAR when:Names can be in multiple languages,User input (global apps)Address, comments, chat messages, Emojis or special symbols

\-datatype - UNIQUEIDENTIFIER stores a 16-byte GUID used for global uniqueness, generated using NEWID(), commonly used in distributed systems but cons is it creates index fragmantation.

\-id UNIQUEIDENTIFIER DEFAULT NEWSEQUENTIALID() - Sequential ,Much better for indexes

 Note:Can only be used as DEFAULT and Cannot be called in SELECT

\-bit - 1 or 0, used astrue or false. If u insert 'true' or 'false' sql server converts it into 1 or 0 only

 -implicit type conversion - for ex select '20' + 10  --> here out of sring and numeric numeric has highest power so sql server atomaticaly converts sring to numeric. and rsult will be 30.

\-explicit type conversion  - cast(list\_price as money) / convert(int,listprice)

\-left anti join -Left Anti Join = rows from LEFT table that have NO match in RIGHT table(ex: p.prodct\_key = f.product\_key - p is left table f is righttable select p tablecolumns and mention where f.productkey is null)

\-full outer join = inner+ left+right join

\- Highest to lowest peference order --- Date->Decimal->Number->string->bit (SQL always converts the lower-preference data type into the higher one.)

\- fact, dimesion - snowflake and star schema

\-Custom sorting if u want to order the column not by asc or desc then use case statement in order by area.

\-union is not performance efficient than union all so if you are sure that there are no duplicates then yo can go with union all.

\-if there is no column in a specific table while prforming union we can pass null in the select statement

\-the result of union will always be sorted.

\-intersect retuns only common rows between two tables whereas union will return unique rows in both the tables,even though there is no match.

\-diff btwn intersect and join is intersect povids results based on all the columns matching whereas join only povied based on the columncondition provided.

\- rules for unon intersect and exists - Same columns → Same order → Compatible types → ORDER BY last

\-EXCEPT is logically similar to a left anti join, but not the same. EXCEPT removes duplicates, compares whole rows, and treats NULLs as equal, whereas left anti join keeps duplicates and depends on join conditions.”

\-dimension table - parent table and fact table - child table

\- if there is a record in fact table not present in dimension table it is called as orphan record.

\- In order to create a foreign key there should be a primary key in the parent table.

\- in order to insert 6 in fact table but 6 is not present in dimension table primary key then it will not allow

\- Exists - correlated subquery where outer query is referenced inside the subquery -- Ask chatgpt very imp

\- Correlated subquery = inner query depends on outer row. Non-correlated subquery = inner query is independent.

\- Outer column inside subquery = per-row execution. No outer column inside subquery = one-time execution

\- Row\_nmber() - unique values

\- Rank() - Positional (1,1,1,4)

\- Dense\_Rank() - Numerical (1,1,1,2)

\- LAG(Qty,1,0)   -- goes one step backwards 0 is default value

\- Lead(Qty,1,0) --- goes one step ahead 0 is default value

\- first\_value()

\- last\_value() - slightly trickier check chatgpt and know the difference btw firstvalue and lastvalue

\- Alter is useful for changing the structure of the table (columns and datatypes) and constraints.

\- offset 10 rows fetch first 10 rows only - skips 10 rows and fetches 10 rows alone (OFFSET tells SQL how many rows to SKIP before returning results.)

\-ISNULL decides the data type first and then converts values.

\-COALESCE decides the data type smartly and then returns the value.

\-ISNULL cotains only twoarguments and it helps for replaing null value with the other non null value

\- coalesce contains more than one argument and it replace null with first non null occurrence in the list.

\- MERGE lets you INSERT, UPDATE, or DELETE in one statement by comparing two tables.

\- IDENTITY\_INSERT ON = “I give the ID myself.” IDENTITY\_INSERT OFF = “SQL gives the ID automatically.”

\- It is used when you must keep the SAME ID values while inserting data when auto\_incremet feature is "on".

\- UPSERT - Update already existing records and insert if new records

\- Group by ROLLUP gives you subtotals and a grand total automatically. If one column - > grnd total , if 2 or more columns sub totals and grand total.

\- If I want to print grand total in nullplace first format the datatype from int to text and then u can use grand total, since converting grand total returns error.

\- GROUP BY CUBE generates aggregates for all possible combinations of the grouping columns.

\-PIVOT is used to rotate rows into columns for reporting purposes.

\-Pivot needs 1 aggregation column + 1 pivot column + 1 grouping column. PIVOT transforms rows into columns using an aggregation.

\- CTE Recursion - practise

\- Variables - 1. Declare @x int, set @x = 100, select @x.

\- variables are used in stored procedures for sending values dynamically

\- begin and end are used in if else statement or while loop when there are multiple lines and want to pack then under one thing.

\- stored procedures can make users send values dynamically to the procedure.

\- We can convert a table into json format, to convert we need to use **for json path** keyword at the end of the sql query.

* JSON Format - Root('Employees') -> It shows the top hierarhy , **Include\_null\_values** -> it also shows if anything is null also, **without\_array\_wrapper** - It removes the surrounding JSON array and outputs a single JSON object instead of an array.

\- if you want to show table in nested json format then u need to mention detail.productname like that in the column name that . is responsible to create nested column

\- Output clause : output.inserted\*, output.deleted\* --> it gives the output as a result of the execution.The OUTPUT clause is used to see what rows were affected by an INSERT, UPDATE, or DELETE statement.

\-Even if a column didn’t change (like EmpID), it will appear in inserted because OUTPUT always shows the full row that was updated. Only the columns you actually changed are updated in the table, but OUTPUT can show any column from inserted or deleted for reference, logging, or auditing

\-example - INSERT INTO Emp (Name) **OUTPUT inserted.Name** VALUES ('A');

\-example - UPDATE Emp SET Name = 'B' **OUTPUT deleted.Name** AS OldName, **inserted.Name** AS NewName WHERE Name = 'A'; - in update alone we have deleted and inserted.

\-example - DELETE FROM Emp **OUTPUT deleted.Name** WHERE Name = 'B';

* MERGE + OUTPUT = do changes + see the changes immediately(see an example In chatgpt)
* SCD = a method to manage changes in dimension data over time(why it is called as SCD means, it slowly changes over time not frequent changes like fact tables.
* SCD 1 Overwriting - Target table and stage table - we use merge statement to update target table using source table.
* SCD Type 2 process: Insert new records → StartDate = today, EndDate = NULL, Active = 1, Expire old records → EndDate = yesterday, Active = 0, Insert new version of updated records → StartDate = today, EndDate = NULL, Active = 1

\-Indexes make data retrieval fast by avoiding full table scans.

\-Indexes improve read performance but increase storage, maintenance, and slow down data modifications(Insert/Delete/Update).

\-A non-clustered index is a separate lookup structure that stores key values and pointers to the actual table rows.

\-A clustered index is a part of table which defines the physical order of data rows in a table.

\-A primary key creates an index. That index sorts the data ONLY if it is a clustered index.

\-The main index types are clustered, non-clustered, and unique; other indexes are specialized variations of these.

\-Disabling an index stops the database from using it, which speeds up data modifications but slows down queries.

\-Clustered index arranges the table, non-clustered index helps you find rows inside it.

\-It throws an error because a primary key depends on its index to quickly check and prevent duplicate or null values, so disabling the index would break the rule itself.

* Include parameter in non clustered index helps in adding extra columns to the index so SQL doesn’t need to go back to the table.
* Unique parameter in NC Index make sures that the column shouldn't have duplicate values
* Table with clustered index is called as clustered table
* Table which doesn't have clustered index is called as heap
* A page is a small fixed-size block where SQL Server stores data on disk. SQL Server does not read one row at a time.It always reads one page at a time.Size of one page = 8 KB.A page can contain many rows. SQL Server reads \& writes pages, not rows.
* An extent is just a group of pages kept together.

\-When 3 values (100,200,null) avg will be 150 and instead of null if there is '', then type conversion happens blank becomes zero if the column type is int and therefore average changes to 100+200+0/3

