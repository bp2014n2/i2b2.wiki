[[HPCC ECL for i2b2]]
###Approach
Based upon the hierarchical structure of the object tree the ECL code is generated. Since SQL has a syntax that allows nested queries by using subqueries, a recursive approach is used to generate the ECL code. 
The object tree framework includes an abstract class Expression, which represents as well single columns as "ands" or subselects. E.g. each binary expression, as "and" or "equals to", can have another expression on each side of its operator. 
Expressions are used for SelectItems, thus as representation for anything between "SELECT" and "FROM" in a sql query, for FromItems to represent tables or subselects after the "FROM", but also for the "WHERE".

###Conditions
In any case you need a layout declaration for each table you work with (except they have the same record structure). For example:
~~~ecl
Layout_ConDim := RECORD
  STRING700 concept_path;
  STRING50 concept_cd;
  STRING2000 name_char;
  STRING concept_blob;
  STRING25 update_date;
  STRING25 download_date;
  STRING25 import_date;
  STRING50 sourcesystem_cd;
  UNSIGNED5 upload_id;
END;
~~~
#Mapping
##SELECT .. FROM .. WHERE .. ORDER BY
~~~sql
//SQL
SELECT column1, column2 FROM i2b2demodata.table WHERE column3 = value1 ORDER BY column4;

//ECL
Layout_table := RECORD;
 //colummns
END;
table := DATASET('~i2b2demodata::table',Layout_table,FLAT);
newTable := SORT(table(column3 = value1), column4);
OUTPUT(newTable,{column1,column2});
~~~
##INSERT INTO .. VALUES
~~~sql
//SQL
INSERT INTO i2b2demodata.table(columns..) VALUES (values...);

//ECL
Layout_table := RECORD;
 //colummns
END;
table := DATASET('~i2b2demodata::table',Layout_table,FLAT);
newTable := table + DATASET([{values...},...],Layout_table,FLAT); //even multiple insertations at once possible
OUTPUT(newTable,,'~i2b2demodata::table_inserted',OVERWRITE);
~~~
##UPDATE .. SET .. WHERE
~~~sql
//SQL
UPDATE i2b2demodata.table SET column1 = value1 WHERE column2 = value2;

//ECL
Layout_table := RECORD;
 //colummns
END;
table := DATASET('~i2b2demodata::table',Layout_table,FLAT);
table_rest := table(column2 != value2);
table_to_update := table(column2 = value2);
//not yet don
updated_table := PROJECT//..transform..project..
newTable := table_rest + updated_table;
OUTPUT(newTable,,'~i2b2demodata::newTable');
~~~
##CREATE TABLE ..
In ecl you can already provide data here, so you don't have to insert it later.
~~~sql
//SQL
CREATE TABLE table(columns...);

//ECL
Layout_table := RECORD;
 //colummns
END;                     1 row               another row
table := DATASET([{'val11','val21',...},{'val21','val22',...},...],Layout_table,FLAT); // empty: []
OUTPUT(table,,'~i2b2demodata::table');
~~~
##SELECT .. FROM .. WHERE .. IN (SUBQUERY1) AND ( .. IN (SUBQUERY2))
~~~sql
//SQL
SELECT myColumnA FROM myTableA WHERE myColumnB IN (SELECT myColumnC FROM myTableB)

//ECL
Layout_table := RECORD;
 //colummns
END;
myTableA := DATASET('~i2b2demodata::myTableA',Layout_myTableA,FLAT);
myTableB := DATASET('~i2b2demodata::myTableB',Layout_myTableB,FLAT);
OUTPUT(Table(myTableA(myColumnB in set(Table(myTableB, {myColumnC}))), {myColumnA}));