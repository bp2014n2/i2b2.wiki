
###All code files are available in i2b2-db/setup/ecl! 
####Here are some [[useful links|Useful Links for ECL]]!
#Roadmap
- Upgrade HPCC Server to 5.0.41
- Load csv files into HPCC
- Convert the sql files for data loading into ecl files
- Load complete data into HPCC
- [[Create Indices|Indices with HPCC]] ([[Measurements|Measurements on HPCC]])
- automatically [[generate ecl code out of object trees|Converting object tree to ECL]]
- __[[integrate jdbc driver into i2b2|Integrating a custom JDBC Driver in i2b2]]__

##ECL for loading CSV Tables into HPCC

After uploading the csv files and spraying them as i2b2demodata::*.csv, executing these ecl scripts loads them as flat tables with full record access into HPCC. You should execute it on thor:

- load_obs_f.ecl
- load_pat_map.ecl
- load_pat_dim.ecl
- load_pro_dim.ecl
- load_vis_dim.ecl

##ECL from SQL files instering data into i2b2demodata

The modifier_dimension and concept_dimension are provided with data by 
- modifier_dimension.sql (3 inserts), 
- concept_dimension_atc.sql (1934 inserts), 
- concept_dimension_icd.sql (12453 inserts) and 
- concept_dimension_ops.sql (32490 inserts).

With string operations you can extract the data out of these and convert them into ecl scripts:

- modifier_dimension.ecl

The concept_dimension_*.sql files all insert into the concept_dimension table. Unfortunately, the HPCC compiler doesn't seem to be able to read a 1934 + 12453 + 32490 = 46877 lines long ecl script. The limit is somewhere around 14000 lines. So the following ecl scripts will first upload the parts of the concept dimension into different tables:

- concept_dimension_atc.ecl

- concept_dimension_icd.ecl

- concept_dimension_ops_1.ecl

- concept_dimension_ops_2.ecl

- concept_dimension_ops_3.ecl

Now one further script will combine these tables into one. Note the correct way to load tables, which already are on HPCC:

~~~sql
Layout_table := RECORD //get from ecl scripts
   //parameter list
END;
table := DATASET('~i2b2demodata::table',Layout_table,FLAT);
table; //select * from table
~~~

- concept_dimension.ecl

Most of the remaining tables in i2b2demodata are empty. However, the layout definitions will be from benefit when converting the object tree to sql. Therefore you can find an ecl script for each table, creating it as an empty dataset. Some of these tables might not be necessarily created, but the layout definitions will be from benefit anyway.

- archive_observation_fact.ecl

- datamart_report.ecl

- qt_analysis_plugin.ecl

- qt_analysis_plugin_result_type.ecl

- qt_patient_enc_collection.ecl

- qt_patient_set_collection.ecl

- qt_pdo_query_master.ecl

- qt_query_instance.ecl

- qt_query_master.ecl

- qt_query_result_instance.ecl

- qt_xml_result.ecl

- set_upload_status.ecl

- source_master.ecl

- upload_status.ecl

There is also a little remaining data in few tables. After further sql log analysis we will learn whether we need this data or not. For now these are also provided without data. The annotated number describes the number of rows of the table in i2b2 on pg.

- code_lookup.ecl (350)

- encounter_mapping.ecl (12386)

- qt_breakdown_path.ecl (4)

- qt_privilege.ecl (6)

- qt_query_result_type.ecl (9)

- qt_query_status_type.ecl (10)

- set_type.ecl (8)