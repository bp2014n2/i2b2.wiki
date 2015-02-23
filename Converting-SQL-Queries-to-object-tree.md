## Basics

In order to translate SQL to ECL we take advantage of an intermediate step, an object tree. By that we are able on one hand to work simultaneously on that problem, but on the other hand we can also use an abstraction to reduce the complexity of generating ECL code.

This converting is performed by the JSqlParser. Until the current state of developing every query could be represented with that object tree.

The next step will be implementing the generation of the ECL code based upon the object tree.
[[Converting object tree to ECL]]

## Used Sample SQL Statement Types

    - SELECT .. nextval(..) .. COUNT( .. ) AS .. FROM .. WHERE .. IN
        (SELECT .. FROM .. WHERE ..) AND ( .. IN  (SELECT .. FROM .. WHERE ..)) 
        GROUP BY .. ORDER BY .. LIMIT
    - INSERT INTO .. VALUES .. RETURNING *
    - INSERT INTO .. WITH T AS ( 
        SELECT .. FROM .. ) 
    - INSERT INTO .. SELECT .. FROM ( SELECT DISTINCT .. FROM .. WHERE .. ) q
    - UPDATE .. SET .. WHERE ..
    - DROP TABLE ..
    - CREATE TABLE ..
    

## Sample queries

`select * from i2b2demodata.qt_query_result_type order by result_type_id`

`select  query_master_id,name,user_id,group_id,create_date,delete_date,null as request_xml,delete_flag,generated_sql, null as i2b2_request_xml,  master_type_cd, null as plugin_id from i2b2demodata.qt_query_master  where user_id = 'demo' and delete_flag = 'N'  order by create_date desc   limit 20`

`select * from i2b2demodata.qt_privilege where protection_label_cd = $1 and plugin_id is NULL`

`INSERT INTO i2b2demodata.QT_QUERY_MASTER (QUERY_MASTER_ID, NAME, USER_ID, GROUP_ID,MASTER_TYPE_CD,PLUGIN_ID,CREATE_DATE,DELETE_DATE,REQUEST_XML,DELETE_FLAG,GENERATED_SQL,I2B2_REQUEST_XML, PM_XML) VALUES ($1,$2,$3,$4,$5,$6,$7,$8,$9,$10,$11,$12,$13) RETURNING *`

`select nextval('qt_query_instance_query_instance_id_seq')`

`UPDATE i2b2demodata.QT_QUERY_INSTANCE set USER_ID = $1, GROUP_ID = $2,BATCH_MODE = $3,STATUS_TYPE_ID = $4,  MESSAGE = $5 where query_instance_id = $6`

`select * from i2b2demodata.qt_query_status_type where status_type_id = $1`

`update i2b2demodata.qt_query_result_instance set set_size = $1, real_set_size = $2 , obfusc_method = $3, status_type_id =$4, end_date = $5, message = $6  where result_instance_id = $7`

`UPDATE i2b2demodata.QT_QUERY_MASTER set  GENERATED_SQL = $1, MASTER_TYPE_CD = $2 where query_master_id = $3`
`parameters: $1 = 'insert into QUERY_GLOBAL_TEMP (patient_num, panel_count)
  with t as ( 
   select  f.patient_num  
  from i2b2demodata.observation_fact f 
  where  
  f.concept_cd IN (select concept_cd from  i2b2demodata.concept_dimension   where concept_path LIKE ''\\Diagnoses\\(A00-B99) Cert~ugmm\\%'')  
   AND  (f.MODIFIER_CD IN  (select MODIFIER_CD from i2b2demodata.MODIFIER_DIMENSION where MODIFIER_PATH LIKE ''\\Principal Diagnosis\\%''))  
  group by  f.patient_num 
   ) 
  select  t.patient_num, 0 as panel_count  from t 
  <*>
   insert into DX (  patient_num   ) select * from ( select distinct  patient_num  from QUERY_GLOBAL_TEMP where panel_count = 0 ) q', $2 = NULL, $3 = '1'`

`drop table QUERY_GLOBAL_TEMP`
`drop table DX`

`CREATE TEMP  TABLE QUERY_GLOBAL_TEMP (  ENCOUNTER_NUM int,  PATIENT_NUM int, INSTANCE_NUM int, CONCEPT_CD varchar(50), START_DATE TIMESTAMP, PROVIDER_ID varchar(50),  PANEL_COUNT int,  fact_count int,  fact_panels int )`

`insert into QUERY_GLOBAL_TEMP (patient_num, panel_count)
  with t as ( 
   select  f.patient_num  
  from i2b2demodata.observation_fact f 
  where  
  f.concept_cd IN (select concept_cd from  i2b2demodata.concept_dimension   where concept_path LIKE '\\Diagnoses\\(A00-B99) Cert~ugmm\\%')  
   AND  (f.MODIFIER_CD IN  (select MODIFIER_CD from i2b2demodata.MODIFIER_DIMENSION where MODIFIER_PATH LIKE '\\Principal Diagnosis\\%'))  
  group by  f.patient_num 
   ) 
  select  t.patient_num, 0 as panel_count  from t `

`insert into DX (  patient_num   ) select * from ( select distinct  patient_num  from QUERY_GLOBAL_TEMP where panel_count = 0 ) q`

`select count(distinct patient_num) as patient_num_count from DX`

`select * from i2b2demodata.qt_privilege where protection_label_cd = $1 and plugin_id is NULL`

`SELECT nextval('qt_xml_result_xml_result_id_seq') `

`SELECT patient_num, concept_cd, count(*) AS count
    FROM (
      SELECT patient_num, substring(concept_cd from '((ATC|ICD):.{3})') AS concept_cd
      FROM i2b2demodata.observation_fact
      WHERE concept_cd IN (
        SELECT concept_cd
        FROM i2b2demodata.concept_dimension
        WHERE concept_cd SIMILAR TO '(ICD|ATC):%')
      AND (start_date >= '2007-01-01T00:00:00' AND start_date <= '2008-01-01T00:00:00')
      AND (true 
      OR patient_num IN (
        SELECT patient_num
        FROM i2b2demodata.qt_patient_set_collection
        WHERE result_instance_id = 1))) observations
    GROUP BY patient_num, concept_cd`
