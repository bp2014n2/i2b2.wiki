Query execution in `edu.harvard.i2b2.crc.dao.setfinder.QueryExecutorHelperDao`

For each query has been generated an sql file, which performs all necessary preparation queries in order to measure the different levels. Use \timing to get execution times and sum them up.

### Preparation

Create tables for i2b2

~~~sql
drop table QUERY_GLOBAL_TEMP;
drop table DX;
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

[File download](https://s3.eu-central-1.amazonaws.com/eha-hpcc/level1.sql?X-Amz-Date=20141128T134447Z&X-Amz-Expires=300&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Signature=8ee460548a707754e9ed1ed123ff7f25b986fb955241641c10b7c64c9a9a21dd&X-Amz-Credential=ASIAJQIIGA2MDKMLD7NA/20141128/eu-central-1/s3/aws4_request&X-Amz-SignedHeaders=Host&x-amz-security-token=AQoDYXdzEBca4ALihI9jqYXuXw3e5RrXOJ89zV9rsuOBgIZ%2BT38q5DLn5ZtKxEQgNOMY1MZkIlNOmQBMAqb5EWsSyMv5nLSHs1QMsgnQeYcyzuQBWehopD/wTbDIrV2PgjG7KHp2DAQylX68WqP5zFnVUWHRbM1/VCjJDu4t4d0aiJomMgwT5jw0M51qJSdvnPSWkk7Hev1WDxcHl4ExojZogFxafiwpPXb8DkfDwx3R6yyZXMDt036jXxq2%2Br5c8qZfPfDko%2BmETEEC%2B37KTx/7WO%2BREQHnuK/lftvTIvOYtTYRuDpBeMTaBs8t2bZoCKdOcOzCMqqVveQjexuRDxq0LwB9LYrOheIIak8WBv1d7f6G6iGmejHGRRG61FPREYukzkFsEZxlgyFJla0KjDMrHX7o4hkNcHyew6XVRr88wVJuamjKij5B4qB2uv3cDn116GomDMZjYRpLPnba1jYCdP8Qz3qrjPa%2BIJP44aMF)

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

[File download](https://s3.eu-central-1.amazonaws.com/eha-hpcc/level2.sql?X-Amz-Date=20141128T134709Z&X-Amz-Expires=300&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Signature=0fbd1e81f85596785922822710bb1f46f53ae23b3e09739b2c3b3b68f1af0304&X-Amz-Credential=ASIAJQIIGA2MDKMLD7NA/20141128/eu-central-1/s3/aws4_request&X-Amz-SignedHeaders=Host&x-amz-security-token=AQoDYXdzEBca4ALihI9jqYXuXw3e5RrXOJ89zV9rsuOBgIZ%2BT38q5DLn5ZtKxEQgNOMY1MZkIlNOmQBMAqb5EWsSyMv5nLSHs1QMsgnQeYcyzuQBWehopD/wTbDIrV2PgjG7KHp2DAQylX68WqP5zFnVUWHRbM1/VCjJDu4t4d0aiJomMgwT5jw0M51qJSdvnPSWkk7Hev1WDxcHl4ExojZogFxafiwpPXb8DkfDwx3R6yyZXMDt036jXxq2%2Br5c8qZfPfDko%2BmETEEC%2B37KTx/7WO%2BREQHnuK/lftvTIvOYtTYRuDpBeMTaBs8t2bZoCKdOcOzCMqqVveQjexuRDxq0LwB9LYrOheIIak8WBv1d7f6G6iGmejHGRRG61FPREYukzkFsEZxlgyFJla0KjDMrHX7o4hkNcHyew6XVRr88wVJuamjKij5B4qB2uv3cDn116GomDMZjYRpLPnba1jYCdP8Qz3qrjPa%2BIJP44aMF)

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

Benchmark: Ca. 25 min mit der EVA/SAS (Ergebnis: ~110T)

0 Patienten

### SQL

[File download](https://s3.eu-central-1.amazonaws.com/eha-hpcc/level3.sql?X-Amz-Date=20141128T134834Z&X-Amz-Expires=300&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Signature=1665599aa66c6413b84efff4e1a53849ed1785138ee87640a1d1ec987a47ac35&X-Amz-Credential=ASIAJQIIGA2MDKMLD7NA/20141128/eu-central-1/s3/aws4_request&X-Amz-SignedHeaders=Host&x-amz-security-token=AQoDYXdzEBca4ALihI9jqYXuXw3e5RrXOJ89zV9rsuOBgIZ%2BT38q5DLn5ZtKxEQgNOMY1MZkIlNOmQBMAqb5EWsSyMv5nLSHs1QMsgnQeYcyzuQBWehopD/wTbDIrV2PgjG7KHp2DAQylX68WqP5zFnVUWHRbM1/VCjJDu4t4d0aiJomMgwT5jw0M51qJSdvnPSWkk7Hev1WDxcHl4ExojZogFxafiwpPXb8DkfDwx3R6yyZXMDt036jXxq2%2Br5c8qZfPfDko%2BmETEEC%2B37KTx/7WO%2BREQHnuK/lftvTIvOYtTYRuDpBeMTaBs8t2bZoCKdOcOzCMqqVveQjexuRDxq0LwB9LYrOheIIak8WBv1d7f6G6iGmejHGRRG61FPREYukzkFsEZxlgyFJla0KjDMrHX7o4hkNcHyew6XVRr88wVJuamjKij5B4qB2uv3cDn116GomDMZjYRpLPnba1jYCdP8Qz3qrjPa%2BIJP44aMF)