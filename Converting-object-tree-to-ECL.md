#Mapping
##SELECT
~~~ecl
//SQL
SELECT column1, column2 FROM table WHERE column3 = value;

//ECL
Layout_table := RECORD;
 //colummns
END;
table := DATASET('~i2b2demodata::table',Layout_table,FLAT);
newTable := table(column3 = value);
OUTPUT(newTable,{column1,column2});
~~~
##INSERT
~~~ecl
//SQL
INSERT INTO table(columns..) VALUES (values...);

//ECL
Layout_table := RECORD;
 //colummns
END;
table := DATASET('~i2b2demodata::table',Layout_table,FLAT);
newTable := table + DATASET([{values...},...],Layout_table,FLAT); //even multiple insertations at once possible
OUTPUT(newTable,,'~i2b2demodata::table_inserted',OVERWRITE);
