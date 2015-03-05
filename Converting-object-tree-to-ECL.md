[[HPCC ECL for i2b2]]

####[[Mapping from SQL to ECL|https://github.com/bp2014n2/i2b2/wiki/Converting-object-tree-to-ECL#mapping]]
####[[Example|https://github.com/bp2014n2/i2b2/wiki/Converting-object-tree-to-ECL#example---test-query-level-2]]

###Approach
Based upon the hierarchical structure of the object tree the ECL code is generated. Since SQL has a syntax that allows nested queries by using subqueries, a recursive approach is used to generate the ECL code. 
The object tree framework includes an abstract class Expression, which represents as well single columns as "ands" or subselects. E.g. each binary expression, as "and" or "equals to", can have another expression on each side of its operator. 
Expressions are used for SelectItems, thus as representation for anything between "SELECT" and "FROM" in a sql query, for FromItems to represent tables or subselects after the "FROM", but also for the "WHERE".

###Current status
| Query Type | Test result |
|------------|-------------|
| select * from mySchema.myTable | ✓ |
| select myColumn from mySchema.myTable | ✓ |
| select distinct * from mySchema.myTable | ✓ |
| select distinct myColumn from mySchema.myTable | ✓ |
| select myColumnA, myColumnB as myNewColumnB from mySchema.myTable | ✓ |
| select * from mySchema.myTable where myColumn = 'foo' | ✓ |
| select myColumn from mySchema.myTable where myColumn = 'foo' | ✓ |
| select myColumn from mySchema.myTable where myColumn is NULL | ✓ |
| select * from mySchema.myTable where myColumn like 'foo%' | ✓ |
| select * from mySchema.myTable where myColumn like 'foo' | ✓ |
| select * from mySchema.myTable order by myColumn | ✓ |
| select myColumn from mySchema.myTable order by myColumn | ✓ |
| select distinct myColumn from mySchema.myTable order by myColumn | ✓ |
| select myColumn from myTable group by myColumn order by count(*) | ✓ |
| select myColumn from mySchema.myTable group by myColumn | ✓ |
| select count(myColumn) from mySchema.myTable group by myColumn | ✓ |
| select myColumn from mySchema.myTable group by myColumn order by count(*) | ✓ |
| select count(*) from mySchema.myTable | ✓ |
| select count(myColumn) from mySchema.myTable | ✓ |
| select myColumn from mySchema.myTable limit 1 | ✓ |
| select myColumn from mySchema.myTableA, mySchema.myTableB where myTableA.columnA = myTableB.columnB |  |
| select myColumnA from (select myColumnA, myColumnB from myTable) | ✓ |
| select myColumnA from myTableA where myColumnB in (select myColumnC from myTableB) | ✓ |
| select nextval('mySequence') |  |
| insert into myTable values (valueA, valueB, valueC) |  |
| insert into myTable (myColumnA) values (valueA) |  |
| insert into myTable (myColumnA, myColumnB) values (valueA, valueB) |  |
| insert into myTable (myColumnA, myColumnB) values (valueA, valueB) returning * |  |
| insert into myTable (myColumnA) with x as (select myColumnC from anotherTable) select x.myColumnB from x |  |
| insert into myTable (myColumnA) select * from (select myColumnB from anotherTable) |  |
| update myTable set myColumn = 'myValue' |  |
| update myTable set myColumnA = 'myValue' where myColumnB = 'anotherValue' |  |
| drop myTable |  |
| create table newTable (myColumnA myTypeA, myColumnB myTypeB |  |
| create temp table newTable (myColumnA myTypeA, myColumnB myTypeB |  |

###Conditions
In any case you need a layout declaration for each table you work with (except they have the same record structure). For example:
~~~sql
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
##SELECT .. FROM .. WHERE .. ORDER BY .. LIMIT ..;
~~~sql
//SQL
SELECT column1, column2 FROM i2b2demodata.myTable WHERE column3 = value1 ORDER BY column4 LIMIT n;;

//ECL
Layout_table := RECORD
  //columns
END;
OUTPUT(CHOOSEN(SORT( DATASET('~i2b2demodata::myTable',Layout_table,FLAT)(column3 = value1), column4),n),{column1,column2});
~~~
##INSERT INTO .. VALUES
~~~sql
//SQL
INSERT INTO i2b2demodata.myTable(columns..) VALUES (values...);

//ECL
Layout_table := RECORD;
 //colummns
END;
myTable:= DATASET('~i2b2demodata::myTable',Layout_table,FLAT);
newTable := myTable+ DATASET([{values...},...],Layout_table,FLAT); //even multiple insertations at once possible
OUTPUT(newTable,,'~i2b2demodata::table_inserted',OVERWRITE);
STD.File.DeleteLogicalFile('myTable');
STD.File.RenameLogicalFile('table_inserted', 'myTable')
~~~
##UPDATE .. SET .. WHERE
~~~sql
//SQL
UPDATE i2b2demodata.myTable SET column1 = value1 WHERE column2 = value2;

//ECL
Layout_table := RECORD;
 //colummns
END;
myTable:= DATASET('~i2b2demodata::myTable',Layout_table,FLAT);
table_updated := TABLE(TABLE(myTable(column2 = value2),{column2, col..}),{type1 column1 := value1, column2, col...});
table_rest := myTable(column2 != value2);
newTable := table_updated + table_rest;
OUTPUT(newTable,,'~i2b2demodata::newTable');
STD.File.DeleteLogicalFile('myTable');
STD.File.RenameLogicalFile('newTable', 'myTable')
~~~
##CREATE TABLE ..
In ecl you can already provide data here, so you don't have to insert it later.
~~~sql
//SQL
CREATE TABLE i2b2demodata.myTable(columns...);

//ECL
Layout_table := RECORD;
 //colummns
END;                     1 row               another row
myTable:= DATASET([{'val11','val21',...},{'val21','val22',...},...],Layout_table,FLAT); // empty: []
OUTPUT(myTable,,'~i2b2demodata::myTable');
~~~
##DROP TABLE ..
~~~sql
//SQL
DROP TABLE i2b2demodata.myTable;

//ECL
STD.File.DeleteLogicalFile('~i2b2demodata::myTable',TRUE)
~~~
#Example - Test Query 'Level 2'

###Sequence of 10 SQL queries
The RECORD definitions are left out here, as they need too much space for this purpose. See the whole ecl scripts [[here|somewhere]]!
####Query 1
__SQL__
~~~sql
DROP TABLE IF EXISTS QUERY_GLOBAL_TEMP;
~~~
__ECL__
~~~sql
IMPORT STD;
IF(STD.File.SuperFileExists('~i2b2demodata::query_global_temp'),
  STD.File.DeleteSuperFile('~i2b2demodata::query_global_temp'),
  STD.File.DeleteLogicalFile('~i2b2demodata::query_global_temp',TRUE));
~~~
####Query 2
__SQL__
~~~sql
DROP TABLE IF EXISTS DX;
~~~
__ECL__
~~~sql
IMPORT STD;
IF(STD.File.SuperFileExists('~i2b2demodata::dx'),
  STD.File.DeleteSuperFile('~i2b2demodata::dx'),
  STD.File.DeleteLogicalFile('~i2b2demodata::dx',TRUE));
~~~
####Query 3
__SQL__
~~~sql
CREATE TEMP TABLE QUERY_GLOBAL_TEMP
 (ENCOUNTER_NUM int,
  PATIENT_NUM int,
  INSTANCE_NUM int,
  CONCEPT_CD varchar(50),
  START_DATE TIMESTAMP,
  PROVIDER_ID varchar(50),
  PANEL_COUNT int,
  fact_count int,
  fact_panels int);
~~~
__ECL__
~~~sql
IMPORT STD;
query_global_temp_record := RECORD
  UNSIGNED5 encounter_num;
  UNSIGNED5 patient_num;
  UNSIGNED5 instance_num,
  STRING50 concept_cd;
  STRING25 start_date;
  STRING50 provider_id;
  UNSIGNED5 panel_count;
  UNSIGNED5 fact_count;
  UNSIGNED5 fact_panels;
END;
OUTPUT(DATASET([],query_global_temp_record),,'~i2b2demodata::output_empty',OVERWRITE);
SEQUENTIAL(STD.File.CreateSuperFile('~i2b2demodata::query_global_temp'),
STD.File.StartSuperFileTransaction(),
STD.File.AddSuperFile('~i2b2demodata::query_global_temp','~i2b2demodata::output_empty'),
STD.File.FinishSuperFileTransaction());
~~~
####Query 4
__SQL__
~~~sql
CREATE TEMP TABLE DX
 (ENCOUNTER_NUM int,
  PATIENT_NUM int,
  INSTANCE_NUM int,
  CONCEPT_CD varchar(50),
  START_DATE TIMESTAMP,
  PROVIDER_ID varchar(50),
  temporal_start_date TIMESTAMP,
  temporal_end_date TIMESTAMP);
~~~
__ECL__
~~~sql
dx_record := RECORD
  UNSIGNED5 encounter_num;
  UNSIGNED5 patient_num;
  UNSIGNED5 instance_num;
  STRING50 concept_cd;
  STRING25 start_date;
  STRING50 provider_id;
  STRING25 temporal_start_date;
  STRING25 temporal_end_date;
END;
OUTPUT(DATASET([],dx_record),,'~i2b2demodata::dx',OVERWRITE);
~~~
####Query 5
__SQL__
~~~sql
insert into QUERY_GLOBAL_TEMP (patient_num, panel_count)  
  with t as
    (select f.patient_num  from i2b2demodata.observation_fact f
      where f.concept_cd IN
        (select concept_cd  from i2b2demodata.concept_dimension
          where concept_path LIKE '\\ICD\\F00-F99\\F30-F39\\%')
      AND (f.MODIFIER_CD IN 
        (select MODIFIER_CD  from i2b2demodata.MODIFIER_DIMENSION
          where MODIFIER_PATH LIKE '\\Diagnosesicherheit\\%'))
      AND (valtype_cd = 'T' AND tval_char IN ('G'))
      AND (f.start_date >= '2012-01-01T00:00:00' 
         AND f.start_date <= '2013-01-01T00:00:00')
      group by  f.patient_num)
  select t.patient_num, 0 as panel_count from t;
~~~
__ECL__
~~~sql
IMPORT STD;
query_global_temp_record := RECORD
  UNSIGNED5 encounter_num;
  UNSIGNED5 patient_num;
  UNSIGNED5 instance_num,
  STRING50 concept_cd;
  STRING25 start_date;
  STRING50 provider_id;
  UNSIGNED5 panel_count;
  UNSIGNED5 fact_count;
  UNSIGNED5 fact_panels;
END;
observation_fact_record := RECORD
 UNSIGNED5 encounter_num;
 UNSIGNED5 patient_num;
 STRING50 concept_cd;
 STRING50 provider_id;
 STRING25 start_date;
 STRING100 modifier_cd;
 UNSIGNED5 instance_num;
 STRING50 valtype_cd;
 STRING255 tval_char;
 DECIMAL18_5 nval_num;
 STRING50 valueflag_cd;
 DECIMAL18_5 quantity_num;
 STRING50 vunits_cd;
 STRING25 end_date;
 STRING50 location_cd;
 STRING observation_blob;
 DECIMAL18_5 confidence;
 STRING25 update_date;
 STRING25 download_date;
 STRING25 import_date;
 STRING50 sourcesystem_cd;
 UNSIGNED5 upload_id;
END;
concept_dimension_record := RECORD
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
modifier_dimension_record := RECORD
  STRING700 modifier_path;
  STRING50 modifier_cd;
  STRING2000 name_char;
  STRING modifier_blob;
  STRING25 update_date;
  STRING25 download_date;
  STRING25 import_date;
  STRING50 sourcesystem_cd;
  UNSIGNED5 upload_id;
END;
observation_fact := DATASET('~i2b2demodata::observation_fact',observation_fact_record,FLAT);
concept_dimension := DATASET('~i2b2demodata::concept_dimension',concept_dimension_record,FLAT);
modifier_dimension := DATASET('~i2b2demodata::modifier_dimension',modifier_dimension_record,FLAT);
query_global_temp := DATASET('~i2b2demodata::query_global_temp',query_global_temp_record,FLAT);
t := TABLE(observation_fact(
    (concept_cd IN SET(concept_dimension(concept_path[1..21]='\\ICD\\F00-F99\\F30-F39\\'),concept_cd)) 
    AND (modifier_cd IN SET(modifier_dimension(modifier_path[1..20]='\\Diagnosesicherheit\\'),modifier_cd)) 
    AND (valtype_cd = 'T') 
    AND (tval_char = 'G') 
    AND (start_date >= '2012-01-01T00:00:00' AND start_date <= '2013-01-01T00:00:00')),
  {patient_num},patient_num);
inserts := TABLE(t,
  {UNSIGNED5 encounter_num := '',
   patient_num,
   UNSIGNED5 instance_num := '',
   STRING50 concept_cd := '',
   STRING25 start_date := '',
   STRING50 provider_id := '',
   UNSIGNED5 panel_count := 0,
   UNSIGNED5 fact_count := '',
   UNSIGNED5 fact_panels := ''});
OUTPUT(query_global_temp + inserts,,'~i2b2demodata::query_global_temp_20150305150833',OVERWRITE);
SEQUENTIAL(
STD.File.StartSuperFileTransaction(),
STD.File.ClearSuperFile('~i2b2demodata::query_global_temp'),
STD.File.DeleteLogicalFile((STRING)'~' + Std.File.GetSuperFileSubName('~i2b2demodata::query_global_temp', 1)),
STD.File.AddSuperFile('~i2b2demodata::query_global_temp','~i2b2demodata::query_global_temp_20150305150833'),
STD.File.FinishSuperFileTransaction());
~~~
####Query 6
__SQL__
~~~sql
update QUERY_GLOBAL_TEMP  set panel_count = 1  
  where QUERY_GLOBAL_TEMP.panel_count = 0
  and exists
    (select 1 from
      (select f.patient_num  from i2b2demodata.observation_fact f  
        where f.concept_cd IN
          (select concept_cd  from i2b2demodata.concept_dimension
            where concept_path LIKE '\\ICD\\M00-M99\\M50-M54\\M54\\%')
        AND (f.MODIFIER_CD IN
          (select MODIFIER_CD from i2b2demodata.MODIFIER_DIMENSION
            where MODIFIER_PATH LIKE '\\Diagnosesicherheit\\%'))
        AND (valtype_cd = 'T' AND tval_char IN ('G'))
        AND (f.start_date >= '2011-01-01T00:00:00' 
          AND f.start_date <= '2012-01-01T00:00:00')
        group by f.patient_num) t
      where QUERY_GLOBAL_TEMP.patient_num = t.patient_num);
~~~
__ECL__
~~~sql
IMPORT STD;
query_global_temp_record := RECORD
  UNSIGNED5 encounter_num;
  UNSIGNED5 patient_num;
  UNSIGNED5 instance_num,
  STRING50 concept_cd;
  STRING25 start_date;
  STRING50 provider_id;
  UNSIGNED5 panel_count;
  UNSIGNED5 fact_count;
  UNSIGNED5 fact_panels;
END;
observation_fact_record := RECORD
 UNSIGNED5 encounter_num;
 UNSIGNED5 patient_num;
 STRING50 concept_cd;
 STRING50 provider_id;
 STRING25 start_date;
 STRING100 modifier_cd;
 UNSIGNED5 instance_num;
 STRING50 valtype_cd;
 STRING255 tval_char;
 DECIMAL18_5 nval_num;
 STRING50 valueflag_cd;
 DECIMAL18_5 quantity_num;
 STRING50 vunits_cd;
 STRING25 end_date;
 STRING50 location_cd;
 STRING observation_blob;
 DECIMAL18_5 confidence;
 STRING25 update_date;
 STRING25 download_date;
 STRING25 import_date;
 STRING50 sourcesystem_cd;
 UNSIGNED5 upload_id;
END;
concept_dimension_record := RECORD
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
modifier_dimension_record := RECORD
  STRING700 modifier_path;
  STRING50 modifier_cd;
  STRING2000 name_char;
  STRING modifier_blob;
  STRING25 update_date;
  STRING25 download_date;
  STRING25 import_date;
  STRING50 sourcesystem_cd;
  UNSIGNED5 upload_id;
END;
observation_fact := DATASET('~i2b2demodata::observation_fact',observation_fact_record,FLAT);
concept_dimension := DATASET('~i2b2demodata::concept_dimension',concept_dimension_record,FLAT);
modifier_dimension := DATASET('~i2b2demodata::modifier_dimension',modifier_dimension_record,FLAT);
query_global_temp := DATASET('~i2b2demodata::query_global_temp',query_global_temp_record,FLAT);
oldFile := (STRING)'\'~'+Std.File.GetSuperFileSubName('~i2b2demodata::query_global_temp', 1)+'\'';
valid_pns := SET(observation_fact((concept_cd IN valid_con_cds2) 
	AND (modifier_cd IN valid_mod_cds) 
	AND (valtype_cd = 'T') 
	AND (tval_char = 'G') 
	AND (start_date >= '2011-01-01T00:00:00')
	AND (start_date <= '2012-01-01T00:00:00')),patient_num);
updates := TABLE(TABLE(query_global_temp(patient_num IN valid_pns),{patient_num}),
  {UNSIGNED5 encounter_num := '',
   patient_num,
   UNSIGNED5 instance_num := '',
   STRING50 concept_cd := '',
   STRING25 start_date := '',
   STRING50 provider_id := '',
   UNSIGNED5 panel_count := 1,
   UNSIGNED5 fact_count := '',
   UNSIGNED5 fact_panels := ''});
OUTPUT(query_global_temp(patient_num NOT IN valid_pns) + updates,,'~i2b2demodata::output_20150305150836',OVERWRITE);
SEQUENTIAL(
Std.File.StartSuperFileTransaction(),
Std.File.ReplaceSuperFile(SuperFile, oldFile, '~i2b2demodata::output_20150305150836'),
Std.File.FinishSuperFileTransaction(),
Std.File.DeleteLogicalFile(oldFile));
~~~
####Query 7
__SQL__
~~~sql
update QUERY_GLOBAL_TEMP set panel_count = 2
  where QUERY_GLOBAL_TEMP.panel_count = 1
  and exists 
    (select 1 from 
      (select f.patient_num  from i2b2demodata.observation_fact f
        where f.provider_id IN
          (select provider_id  from i2b2demodata.provider_dimension
            where provider_path LIKE '\\PROVIDER\\ARZT\\10\\%')
        AND (f.start_date >= '2011-01-01T00:00:00'
          AND f.start_date <= '2012-01-01T00:00:00')
        group by  f.patient_num) t
     where QUERY_GLOBAL_TEMP.patient_num = t.patient_num);
~~~
__ECL__
~~~sql
IMPORT STD;
query_global_temp_record := RECORD
  UNSIGNED5 encounter_num;
  UNSIGNED5 patient_num;
  UNSIGNED5 instance_num,
  STRING50 concept_cd;
  STRING25 start_date;
  STRING50 provider_id;
  UNSIGNED5 panel_count;
  UNSIGNED5 fact_count;
  UNSIGNED5 fact_panels;
END;
observation_fact_record := RECORD
 UNSIGNED5 encounter_num;
 UNSIGNED5 patient_num;
 STRING50 concept_cd;
 STRING50 provider_id;
 STRING25 start_date;
 STRING100 modifier_cd;
 UNSIGNED5 instance_num;
 STRING50 valtype_cd;
 STRING255 tval_char;
 DECIMAL18_5 nval_num;
 STRING50 valueflag_cd;
 DECIMAL18_5 quantity_num;
 STRING50 vunits_cd;
 STRING25 end_date;
 STRING50 location_cd;
 STRING observation_blob;
 DECIMAL18_5 confidence;
 STRING25 update_date;
 STRING25 download_date;
 STRING25 import_date;
 STRING50 sourcesystem_cd;
 UNSIGNED5 upload_id;
END;
provider_dimension_record := RECORD
  STRING50 provider_id;
  STRING700 provider_path;
  STRING850 name_char;
  STRING provider_blob;
  STRING25 update_date;
  STRING25 download_date;
  STRING25 import_date;
  STRING50 sourcesystem_cd;
  UNSIGNED5 upload_id;
END;
observation_fact := DATASET('~i2b2demodata::observation_fact',observation_fact_record,FLAT);
provider_dimension := DATASET('~i2b2demodata::provider_dimension',provider_dimension_record,FLAT);
query_global_temp := DATASET('~i2b2demodata::query_global_temp',query_global_temp_record,FLAT);
oldFile := (STRING)'\'~'+Std.File.GetSuperFileSubName('~i2b2demodata::query_global_temp', 1)+'\'';
valid_pns := SET(observation_fact((provider_id IN valid_pro_ids)
	AND (start_date >= '2011-01-01T00:00:00')
	AND (start_date <= '2012-01-01T00:00:00')),patient_num);
updates := TABLE(TABLE(query_global_temp(patient_num IN valid_pns),{patient_num}),
  {UNSIGNED5 encounter_num := '',
   patient_num,
   UNSIGNED5 instance_num := '',
   STRING50 concept_cd := '',
   STRING25 start_date := '',
   STRING50 provider_id := '',
   UNSIGNED5 panel_count := 1,
   UNSIGNED5 fact_count := '',
   UNSIGNED5 fact_panels := ''});
OUTPUT(query_global_temp(patient_num NOT IN valid_pns) + updates,,'~i2b2demodata::output_20150305150840',OVERWRITE);
SEQUENTIAL(
Std.File.StartSuperFileTransaction(),
Std.File.ReplaceSuperFile(SuperFile, oldFile, '~i2b2demodata::output_20150305150840'),
Std.File.FinishSuperFileTransaction(),
Std.File.DeleteLogicalFile(oldFile));
~~~
####Query 8
__SQL__
~~~sql
update QUERY_GLOBAL_TEMP  set panel_count = -1  where QUERY_GLOBAL_TEMP.panel_count = 2  and exists (  select 1  from (  select f.patient_num  from i2b2demodata.observation_fact f  where f.concept_cd IN (  select concept_cd  from i2b2demodata.concept_dimension  where concept_path LIKE '\\ICD\\F00-F99\\F30-F39\\%')  AND (f.MODIFIER_CD IN (  select MODIFIER_CD  from i2b2demodata.MODIFIER_DIMENSION  where MODIFIER_PATH LIKE '\\Diagnosesicherheit\\%'))  AND (valtype_cd = 'T' AND tval_char IN ('G'))  AND (f.start_date >= '2011-01-01T00:00:00' AND f.start_date <= '2012-01-01T00:00:00')  group by f.patient_num) t  where QUERY_GLOBAL_TEMP.patient_num = t.patient_num);
~~~
__ECL__
~~~sql
STD.File.DeleteLogicalFile('~i2b2demodata::query_global_temp',TRUE);
~~~
####Query 9
__SQL__
~~~sql
insert into DX (patient_num)  select * from (  select distinct patient_num  from QUERY_GLOBAL_TEMP  where panel_count = 2) q;
~~~
__ECL__
~~~sql
STD.File.DeleteLogicalFile('~i2b2demodata::query_global_temp',TRUE);
~~~
####Query 10
__SQL__
~~~sql
select count(distinct patient_num) as patient_num_count from DX;
~~~
__ECL__
~~~sql
dx_record := RECORD
  UNSIGNED5 encounter_num;
  UNSIGNED5 patient_num;
  UNSIGNED5 instance_num;
  STRING50 concept_cd;
  STRING25 start_date;
  STRING50 provider_id;
  STRING25 temporal_start_date;
  STRING25 temporal_end_date;
END;
TABLE(DATASET('~i2b2demodata::dx',dx_record,Flat),{patient_num_count := COUNT(GROUP)},patient_num);
~~~

| Query | SQL | ECL |
|-------|-----|-----|
| 1 |  |  |
| 2 |  |  |
| 3 |  |  |
| 4 |  |  |
| 5 |  |  |
| 6 |  |  |
| 7 |  |  |
| 8 |  |  |
| 9 |  |  |
| 10 |  |  |