#Mapping
##Conditions
In any case you need a layout declaration, when you work with a table. For example:
~~~ecl

~~~
##SELECT .. FROM .. WHERE .. ORDER BY
~~~sql
//SQL
SELECT column1, column2 FROM table WHERE column3 = value1 ORDER BY column4;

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
INSERT INTO table(columns..) VALUES (values...);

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
UPDATE table SET column1 = value1 WHERE column2 = value2;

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