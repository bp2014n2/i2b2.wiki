#Mapping

##SELECT column1, column2 FROM table WHERE column3 = value;

Layout_table := RECORD;
 //colummns
END;
table := DATASET('~i2b2demodata::table',Layout_table,FLAT);
newTable := table(column3 = value);
OUTPUT(newTable,{column1,column2});

##INSERT INTO table(columns..) VALUES (values...);

Layout_table := RECORD;
 //colummns
END;
table := DATASET('~i2b2demodata::table',Layout_table,FLAT);
newTable := table + DATASET([{values...},...],Layout_table,FLAT); //even multiple insertations at once possible
OUTPUT(newTable,,'~i2b2demodata::table_inserted',OVERWRITE);
