Query execution in `edu.harvard.i2b2.crc.dao.setfinder.QueryExecutorHelperDao`

For each query has been generated an sql file, which performs all necessary preparation queries in order to measure the different levels. Use \timing to get execution times and sum them up.

### Preparation

Create tables for i2b2

~~~sql
DROP TABLE IF EXISTS QUERY_GLOBAL_TEMP;
DROP TABLE IF EXISTS DX;
--drop table MASTER_QUERY_GLOBAL_TEMP;

CREATE TEMP TABLE QUERY_GLOBAL_TEMP (
    ENCOUNTER_NUM int,
    PATIENT_NUM int,
    INSTANCE_NUM int,
    CONCEPT_CD varchar(50),
    START_DATE TIMESTAMP,
    PROVIDER_ID varchar(50),
    PANEL_COUNT int,
    fact_count int,
    fact_panels int
);

CREATE TEMP TABLE DX (
    ENCOUNTER_NUM int,
    PATIENT_NUM int, 
    INSTANCE_NUM int, 
    CONCEPT_CD varchar(50), 
    START_DATE TIMESTAMP, 
    PROVIDER_ID varchar(50), 
    temporal_start_date TIMESTAMP, 
    temporal_end_date TIMESTAMP
);

--Actual query from QT_QUERY_MASTER

select count(distinct patient_num) as patient_num_count
from DX;
~~~

### Filter – Level 1 (Einfach)
Finde Patienten, die
* bei einer Fachgruppe in Behandlung waren (z.B. „01“), ohne zeitliche Einschränkung

998331 Patienten

#### SQL

Looking for the sql file? Download it from S3.

```sql
insert into QUERY_GLOBAL_TEMP (patient_num, panel_count)
with t as (  
    select f.patient_num  
    from i2b2demodata.observation_fact f 
    where f.provider_id IN (
        select provider_id
        from i2b2demodata.provider_dimension
        where provider_path LIKE '\\PROVIDER\\01\\%'
    )   
    group by  f.patient_num  
)  
select t.patient_num, 0 as panel_count
from t;
```
```sql 
insert into DX (patient_num)
select *
from (
    select distinct patient_num
    from QUERY_GLOBAL_TEMP
    where panel_count = 0
) q;
```

### Filter – Level 2 (Medium):
Finde Patienten, die
* eine Rückenschmerz-Diagnose M54, als Gesicherte Diagnose (=ambulant) in 2011 haben 
* UND bei Fachgruppe 10 (=Orthopäde)  in Behandlung waren, in 2011
* UND eine Diagnose F3x, als Gesicherte Diagnose (=ambulant) in 2012 haben 
* ABER KEINE Diagnose F3x, als Gesicherte Diagnose (=ambulant) in 2011 haben 

531 Patienten

#### SQL

Looking for the sql file? Download it from S3.

```sql
insert into QUERY_GLOBAL_TEMP (patient_num, panel_count)
with t as ( 
 select  f.patient_num  
from i2b2demodata.observation_fact f 
where  
f.concept_cd IN (select concept_cd from  i2b2demodata.concept_dimension   where concept_path LIKE '\\ICD\\M54\\%')  
 AND  (f.MODIFIER_CD IN  (select MODIFIER_CD from i2b2demodata.MODIFIER_DIMENSION where MODIFIER_PATH LIKE '\\Diagnosesicherheit\\%')) 
  AND  (  valtype_cd = 'T' AND tval_char   IN ('G') )
  AND  ( f.start_date >=  '2011-01-01T00:00:00' AND f.start_date <=  '2012-01-01T00:00:00' ) 
group by  f.patient_num 
 ) 
select  t.patient_num, 0 as panel_count  from t 
```
```sql
update QUERY_GLOBAL_TEMP set panel_count =1 where QUERY_GLOBAL_TEMP.panel_count =  0 and exists ( select 1 from ( select  f.patient_num  
from i2b2demodata.observation_fact f 
where  
f.concept_cd IN (select concept_cd from  i2b2demodata.concept_dimension   where concept_path LIKE '\\ICD\\F30\\%')  
 AND  (f.MODIFIER_CD IN  (select MODIFIER_CD from i2b2demodata.MODIFIER_DIMENSION where MODIFIER_PATH LIKE '\\Diagnosesicherheit\\%')) 
  AND  (  valtype_cd = 'T' AND tval_char   IN ('G') )
  AND  ( f.start_date >=  '2012-01-01T00:00:00' AND f.start_date <=  '2013-01-01T00:00:00' ) 
group by  f.patient_num ) t where QUERY_GLOBAL_TEMP.patient_num = t.patient_num    ) 
```
```sql
update QUERY_GLOBAL_TEMP set panel_count =1 where QUERY_GLOBAL_TEMP.panel_count =  0 and exists ( select 1 from ( select  f.patient_num  
from i2b2demodata.observation_fact f 
where  
f.concept_cd IN (select concept_cd from  i2b2demodata.concept_dimension   where concept_path LIKE '\\ICD\\F31\\%')  
 AND  (f.MODIFIER_CD IN  (select MODIFIER_CD from i2b2demodata.MODIFIER_DIMENSION where MODIFIER_PATH LIKE '\\Diagnosesicherheit\\%')) 
  AND  (  valtype_cd = 'T' AND tval_char   IN ('G') )
  AND  ( f.start_date >=  '2012-01-01T00:00:00' AND f.start_date <=  '2013-01-01T00:00:00' ) 
group by  f.patient_num ) t where QUERY_GLOBAL_TEMP.patient_num = t.patient_num    ) 
```
```sql
update QUERY_GLOBAL_TEMP set panel_count =1 where QUERY_GLOBAL_TEMP.panel_count =  0 and exists ( select 1 from ( select  f.patient_num  
from i2b2demodata.observation_fact f 
where  
f.concept_cd IN (select concept_cd from  i2b2demodata.concept_dimension   where concept_path LIKE '\\ICD\\F32\\%')  
 AND  (f.MODIFIER_CD IN  (select MODIFIER_CD from i2b2demodata.MODIFIER_DIMENSION where MODIFIER_PATH LIKE '\\Diagnosesicherheit\\%')) 
  AND  (  valtype_cd = 'T' AND tval_char   IN ('G') )
  AND  ( f.start_date >=  '2012-01-01T00:00:00' AND f.start_date <=  '2013-01-01T00:00:00' ) 
group by  f.patient_num ) t where QUERY_GLOBAL_TEMP.patient_num = t.patient_num    ) 
```
```sql
update QUERY_GLOBAL_TEMP set panel_count =1 where QUERY_GLOBAL_TEMP.panel_count =  0 and exists ( select 1 from ( select  f.patient_num  
from i2b2demodata.observation_fact f 
where  
f.concept_cd IN (select concept_cd from  i2b2demodata.concept_dimension   where concept_path LIKE '\\ICD\\F33\\%')  
 AND  (f.MODIFIER_CD IN  (select MODIFIER_CD from i2b2demodata.MODIFIER_DIMENSION where MODIFIER_PATH LIKE '\\Diagnosesicherheit\\%')) 
  AND  (  valtype_cd = 'T' AND tval_char   IN ('G') )
  AND  ( f.start_date >=  '2012-01-01T00:00:00' AND f.start_date <=  '2013-01-01T00:00:00' ) 
group by  f.patient_num ) t where QUERY_GLOBAL_TEMP.patient_num = t.patient_num    ) 
```
```sql
update QUERY_GLOBAL_TEMP set panel_count =1 where QUERY_GLOBAL_TEMP.panel_count =  0 and exists ( select 1 from ( select  f.patient_num  
from i2b2demodata.observation_fact f 
where  
f.concept_cd IN (select concept_cd from  i2b2demodata.concept_dimension   where concept_path LIKE '\\ICD\\F34\\%')  
 AND  (f.MODIFIER_CD IN  (select MODIFIER_CD from i2b2demodata.MODIFIER_DIMENSION where MODIFIER_PATH LIKE '\\Diagnosesicherheit\\%')) 
  AND  (  valtype_cd = 'T' AND tval_char   IN ('G') )
  AND  ( f.start_date >=  '2012-01-01T00:00:00' AND f.start_date <=  '2013-01-01T00:00:00' ) 
group by  f.patient_num ) t where QUERY_GLOBAL_TEMP.patient_num = t.patient_num    ) 
```
```sql
update QUERY_GLOBAL_TEMP set panel_count =1 where QUERY_GLOBAL_TEMP.panel_count =  0 and exists ( select 1 from ( select  f.patient_num  
from i2b2demodata.observation_fact f 
where  
f.concept_cd IN (select concept_cd from  i2b2demodata.concept_dimension   where concept_path LIKE '\\ICD\\F38\\%')  
 AND  (f.MODIFIER_CD IN  (select MODIFIER_CD from i2b2demodata.MODIFIER_DIMENSION where MODIFIER_PATH LIKE '\\Diagnosesicherheit\\%')) 
  AND  (  valtype_cd = 'T' AND tval_char   IN ('G') )
  AND  ( f.start_date >=  '2012-01-01T00:00:00' AND f.start_date <=  '2013-01-01T00:00:00' ) 
group by  f.patient_num ) t where QUERY_GLOBAL_TEMP.patient_num = t.patient_num    ) 
```
```sql
update QUERY_GLOBAL_TEMP set panel_count =1 where QUERY_GLOBAL_TEMP.panel_count =  0 and exists ( select 1 from ( select  f.patient_num  
from i2b2demodata.observation_fact f 
where  
f.concept_cd IN (select concept_cd from  i2b2demodata.concept_dimension   where concept_path LIKE '\\ICD\\F39\\%')  
 AND  (f.MODIFIER_CD IN  (select MODIFIER_CD from i2b2demodata.MODIFIER_DIMENSION where MODIFIER_PATH LIKE '\\Diagnosesicherheit\\%')) 
  AND  (  valtype_cd = 'T' AND tval_char   IN ('G') )
  AND  ( f.start_date >=  '2012-01-01T00:00:00' AND f.start_date <=  '2013-01-01T00:00:00' ) 
group by  f.patient_num ) t where QUERY_GLOBAL_TEMP.patient_num = t.patient_num    ) 
```
```sql
update QUERY_GLOBAL_TEMP set panel_count =2 where QUERY_GLOBAL_TEMP.panel_count =  1 and exists ( select 1 from ( select  f.patient_num  
from i2b2demodata.observation_fact f 
where  
f.provider_id IN (select provider_id from  i2b2demodata.provider_dimension   where provider_path LIKE '\\PROVIDER\\10\\%')  
  AND  ( f.start_date >=  '2011-01-01T00:00:00' AND f.start_date <=  '2012-01-01T00:00:00' ) 
group by  f.patient_num ) t where QUERY_GLOBAL_TEMP.patient_num = t.patient_num    )  
```
```sql
 update QUERY_GLOBAL_TEMP set panel_count = -1  where QUERY_GLOBAL_TEMP.panel_count =  2 and exists ( select 1 from ( select  f.patient_num  
from i2b2demodata.observation_fact f 
where  
f.concept_cd IN (select concept_cd from  i2b2demodata.concept_dimension   where concept_path LIKE '\\ICD\\F32\\%')  
 AND  (f.MODIFIER_CD IN  (select MODIFIER_CD from i2b2demodata.MODIFIER_DIMENSION where MODIFIER_PATH LIKE '\\Diagnosesicherheit\\%')) 
  AND  (  valtype_cd = 'T' AND tval_char   IN ('G') )
  AND  ( f.start_date >=  '2011-01-01T00:00:00' AND f.start_date <=  '2012-01-01T00:00:00' ) 
group by  f.patient_num ) t where QUERY_GLOBAL_TEMP.patient_num = t.patient_num    )  
```
```sql
 update QUERY_GLOBAL_TEMP set panel_count = -1  where QUERY_GLOBAL_TEMP.panel_count =  2 and exists ( select 1 from ( select  f.patient_num  
from i2b2demodata.observation_fact f 
where  
f.concept_cd IN (select concept_cd from  i2b2demodata.concept_dimension   where concept_path LIKE '\\ICD\\F31\\%')  
 AND  (f.MODIFIER_CD IN  (select MODIFIER_CD from i2b2demodata.MODIFIER_DIMENSION where MODIFIER_PATH LIKE '\\Diagnosesicherheit\\%')) 
  AND  (  valtype_cd = 'T' AND tval_char   IN ('G') )
  AND  ( f.start_date >=  '2011-01-01T00:00:00' AND f.start_date <=  '2012-01-01T00:00:00' ) 
group by  f.patient_num ) t where QUERY_GLOBAL_TEMP.patient_num = t.patient_num    )  
```
```sql
 update QUERY_GLOBAL_TEMP set panel_count = -1  where QUERY_GLOBAL_TEMP.panel_count =  2 and exists ( select 1 from ( select  f.patient_num  
from i2b2demodata.observation_fact f 
where  
f.concept_cd IN (select concept_cd from  i2b2demodata.concept_dimension   where concept_path LIKE '\\ICD\\F30\\%')  
 AND  (f.MODIFIER_CD IN  (select MODIFIER_CD from i2b2demodata.MODIFIER_DIMENSION where MODIFIER_PATH LIKE '\\Diagnosesicherheit\\%')) 
  AND  (  valtype_cd = 'T' AND tval_char   IN ('G') )
  AND  ( f.start_date >=  '2011-01-01T00:00:00' AND f.start_date <=  '2012-01-01T00:00:00' ) 
group by  f.patient_num ) t where QUERY_GLOBAL_TEMP.patient_num = t.patient_num    )  
```
```sql
 update QUERY_GLOBAL_TEMP set panel_count = -1  where QUERY_GLOBAL_TEMP.panel_count =  2 and exists ( select 1 from ( select  f.patient_num  
from i2b2demodata.observation_fact f 
where  
f.concept_cd IN (select concept_cd from  i2b2demodata.concept_dimension   where concept_path LIKE '\\ICD\\F33\\%')  
 AND  (f.MODIFIER_CD IN  (select MODIFIER_CD from i2b2demodata.MODIFIER_DIMENSION where MODIFIER_PATH LIKE '\\Diagnosesicherheit\\%')) 
  AND  (  valtype_cd = 'T' AND tval_char   IN ('G') )
  AND  ( f.start_date >=  '2011-01-01T00:00:00' AND f.start_date <=  '2012-01-01T00:00:00' ) 
group by  f.patient_num ) t where QUERY_GLOBAL_TEMP.patient_num = t.patient_num    )  
```
```sql
 update QUERY_GLOBAL_TEMP set panel_count = -1  where QUERY_GLOBAL_TEMP.panel_count =  2 and exists ( select 1 from ( select  f.patient_num  
from i2b2demodata.observation_fact f 
where  
f.concept_cd IN (select concept_cd from  i2b2demodata.concept_dimension   where concept_path LIKE '\\ICD\\F34\\%')  
 AND  (f.MODIFIER_CD IN  (select MODIFIER_CD from i2b2demodata.MODIFIER_DIMENSION where MODIFIER_PATH LIKE '\\Diagnosesicherheit\\%')) 
  AND  (  valtype_cd = 'T' AND tval_char   IN ('G') )
  AND  ( f.start_date >=  '2011-01-01T00:00:00' AND f.start_date <=  '2012-01-01T00:00:00' ) 
group by  f.patient_num ) t where QUERY_GLOBAL_TEMP.patient_num = t.patient_num    )  
```
```sql
 update QUERY_GLOBAL_TEMP set panel_count = -1  where QUERY_GLOBAL_TEMP.panel_count =  2 and exists ( select 1 from ( select  f.patient_num  
from i2b2demodata.observation_fact f 
where  
f.concept_cd IN (select concept_cd from  i2b2demodata.concept_dimension   where concept_path LIKE '\\ICD\\F38\\%')  
 AND  (f.MODIFIER_CD IN  (select MODIFIER_CD from i2b2demodata.MODIFIER_DIMENSION where MODIFIER_PATH LIKE '\\Diagnosesicherheit\\%')) 
  AND  (  valtype_cd = 'T' AND tval_char   IN ('G') )
  AND  ( f.start_date >=  '2011-01-01T00:00:00' AND f.start_date <=  '2012-01-01T00:00:00' ) 
group by  f.patient_num ) t where QUERY_GLOBAL_TEMP.patient_num = t.patient_num    )  
```
```sql
 update QUERY_GLOBAL_TEMP set panel_count = -1  where QUERY_GLOBAL_TEMP.panel_count =  2 and exists ( select 1 from ( select  f.patient_num  
from i2b2demodata.observation_fact f 
where  
f.concept_cd IN (select concept_cd from  i2b2demodata.concept_dimension   where concept_path LIKE '\\ICD\\F39\\%')  
 AND  (f.MODIFIER_CD IN  (select MODIFIER_CD from i2b2demodata.MODIFIER_DIMENSION where MODIFIER_PATH LIKE '\\Diagnosesicherheit\\%')) 
  AND  (  valtype_cd = 'T' AND tval_char   IN ('G') )
  AND  ( f.start_date >=  '2011-01-01T00:00:00' AND f.start_date <=  '2012-01-01T00:00:00' ) 
group by  f.patient_num ) t where QUERY_GLOBAL_TEMP.patient_num = t.patient_num    )  
```
```sql
 insert into DX (  patient_num   ) select * from ( select distinct  patient_num  from QUERY_GLOBAL_TEMP where panel_count = 2 ) q
```

### Filter – Level 3 (Komplex)
Finde Patienten, bei denen sich eine Rücken-OP evtl. vermeiden ließe:
Patienten müssen haben:
* Rückenprobleme stationär codiert: ICDs M50, M51, M54 als Haupt-oder Nebendiagnose in 2013
* ODER Rückenprobleme ambulant codiert: ICDs M50, M51, M54 als Gesicherte Diagnose in 2013
* UND müssen zwischen 18 und 70 Jahre alt sein

_[ICD1,ICD2,ICD3 = ODER]_

Patienten dürfen nicht haben:
* Eine Schwangerschafts-Diagnose aus dem Bereich O00 bis O48, als Gesicherte Diagnose (=ambulant) oder Haupt-oder Nebendiagnose (=stationär), in 2013
* ODER Eine Krebs-Diagnose C16,C18,C19,C20,C25,C34,C40,C41,C50,C53,C61,C64,C73,C79,C80, als Gesicherte Diagnose (=ambulant) oder Haupt-oder Nebendiagnose (=stationär), in 2013
* ODER eine Nervenkrankheits-Diagnose G54, G55, M05, M06, M07, M08, M45, M46, M47, M48, M49, M80, M90, als Gesicherte Diagnose (=ambulant) oder Haupt-oder Nebendiagnose (=stationär), in 2013
* ODER eine Knochen/Gelenk-Bruch-Diagnose S22, S23, S33, T02, T08, T09, T91, als Gesicherte Diagnose (=ambulant) oder Haupt-oder Nebendiagnose (=stationär), in 2013
_…und dürfen noch nicht operiert worden sein (aktuell in unseren Daten noch nicht abbildbar)_

### Benchmark
~ 8 Minuten

Resultset (EVA 3.x): ~61T valid patients, see S3

63774 Patienten

### SQL

Looking for the sql file? Download it from S3.