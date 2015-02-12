#Roadmap
- Upgrade HPCC Server to 5.0.41
- Load csv files into HPCC
- Convert the sql files for data loading into ecl files
- Load complete data into HPCC
- automatically generate ecl code out of object trees ([[Converting object tree to ECL]])

##ECL for loading CSV Tables into HPCC

After uploading the csv files and spraying them as i2b2demodata::*.csv, executing these ecl scripts loads them as flat tables with full record access into HPCC. You should execute it on thor:

[[load_obervation_fact.ecl]]

[[load_patient_mapping.ecl]]

[[load_patient_dimension.ecl]]

[[load_provider_dimension.ecl]]

##ECL from SQL files instering data into i2b2demodata

The modifier_dimension and concept_dimension are provided with data by 
- [[modifier_dimension.sql]](3 inserts), 
- [[concept_dimension_atc.sql]](1934 inserts), 
- [[concept_dimension_icd.sql]](12453 inserts) and 
- [[concept_dimension_ops.sql]](32490 inserts).

With string operations you can extract the data out of these and convert them into ecl scripts:

[[modifier_dimension.ecl]]

The concept_dimension_*.sql files all insert into the concept_dimension table. Unfortunately, the HPCC compiler doesn't seem to be able to read a 1934 + 12453 + 32490 = 46877 lines long ecl script. The limit is somewhere around 14000 lines. So the following ecl scripts will first upload the parts of the concept dimension into different tables:

[[concept_dimension_atc.ecl]]

[[concept_dimension_icd.ecl]]

[[concept_dimension_ops_1.ecl]]

[[concept_dimension_ops_2.ecl]]

[[concept_dimension_ops_3.ecl]]

Now one further script will combine these tables into one. Note the correct way to load tables, which already are on HPCC:

~~~ecl
Layout_table := RECORD //get from ecl scripts
   //parameter list
END;
table := DATASET('~i2b2demodata::table',Layout_table,FLAT);
table; //select * from table
~~~

[[concept_dimension.ecl]]

6 of the remaining tables in i2b2demodata are empty but can be provided with the following script, which creates empty tables in the correct Layout:

[[i2b2demodata_empty_tables.ecl]]