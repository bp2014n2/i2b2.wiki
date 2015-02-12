[[HPCC ECL for i2b2]]
~~~sql
Layout_table1 := RECORD;
 //parameters1
END;
table1 := DATASET([], Layout_table1, FLAT);
OUTPUT(table1,,'~i2b2demodata::table1',OVERWRITE);

Layout_table2 := RECORD;
 //parameters2
END;
table2 := DATASET([], Layout_table2, FLAT);
OUTPUT(table2,,'~i2b2demodata::table2',OVERWRITE);

Layout_table3 := RECORD;
 //parameters3
END;
table3 := DATASET([], Layout_table3, FLAT);
OUTPUT(table3,,'~i2b2demodata::table3',OVERWRITE);

Layout_table4 := RECORD;
 //parameters4
END;
table4 := DATASET([], Layout_table4, FLAT);
OUTPUT(table4,,'~i2b2demodata::table4',OVERWRITE);

Layout_table5 := RECORD;
 //parameters5
END;
table5 := DATASET([], Layout_table5, FLAT);
OUTPUT(table5,,'~i2b2demodata::table5',OVERWRITE);

Layout_table6 := RECORD;
 //parameters6
END;
table6 := DATASET([], Layout_table6, FLAT);
OUTPUT(table6,,'~i2b2demodata::table6',OVERWRITE);
~~~