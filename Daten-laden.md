Get Dataset from S3

### Drop indizes and key constraints

~~~sql
ALTER TABLE i2b2demodata.observation_fact DROP CONSTRAINT observation_fact_pk;
ALTER TABLE i2b2demodata.patient_mapping DROP CONSTRAINT patient_mapping_pk;
ALTER TABLE i2b2demodata.provider_dimension DROP CONSTRAINT provider_dimension_pk;
ALTER TABLE i2b2demodata.patient_dimension DROP CONSTRAINT patient_dimension_pk;
ALTER TABLE i2b2demodata.visit_dimension DROP CONSTRAINT visit_dimension_pk;
ALTER TABLE i2b2demodata.avk_fdb_t_leistungskosten DROP CONSTRAINT avk_fdb_t_leistungskosten_pkey;

DROP INDEX i2b2demodata.OF_IDX_ClusteredConcept;
DROP INDEX i2b2demodata.OF_IDX_ALLObservation_Fact;
DROP INDEX i2b2demodata.OF_IDX_Start_Date;
DROP INDEX i2b2demodata.OF_IDX_Modifier;
DROP INDEX i2b2demodata.OF_IDX_Encounter_Patient;
DROP INDEX i2b2demodata.OF_IDX_UPLOADID;
DROP INDEX i2b2demodata.OF_IDX_SOURCESYSTEM_CD;
DROP INDEX i2b2demodata.OF_TEXT_SEARCH_UNIQUE;
DROP INDEX i2b2demodata.pd_idx_name_char;
DROP INDEX i2b2demodata.pd_idx_uploadid;
DROP INDEX i2b2demodata.AVK_IDX_PSM;
~~~

### Import i2b2 data
~~~sql
TRUNCATE i2b2demodata.observation_fact; 
COPY i2b2demodata.observation_fact(ENCOUNTER_NUM, PATIENT_NUM, CONCEPT_CD, PROVIDER_ID, START_DATE, MODIFIER_CD, INSTANCE_NUM, VALTYPE_CD, TVAL_CHAR, NVAL_NUM, VALUEFLAG_CD, QUANTITY_NUM, UNITS_CD, END_DATE, LOCATION_CD, OBSERVATION_BLOB, CONFIDENCE_NUM, UPDATE_DATE, DOWNLOAD_DATE, IMPORT_DATE, SOURCESYSTEM_CD, UPLOAD_ID) FROM '/path/to/observation_fact.csv' DELIMITER '|' CSV;

TRUNCATE i2b2demodata.patient_mapping;
COPY i2b2demodata.patient_mapping(PATIENT_IDE, PATIENT_IDE_SOURCE, PATIENT_NUM, PATIENT_IDE_STATUS, PROJECT_ID, UPLOAD_DATE, UPDATE_DATE, DOWNLOAD_DATE, IMPORT_DATE, SOURCESYSTEM_CD, UPLOAD_ID) FROM '/path/to/patient_mapping.csv' DELIMITER '|' CSV;

TRUNCATE i2b2demodata.provider_dimension;
COPY i2b2demodata.provider_dimension(PROVIDER_ID, PROVIDER_PATH, NAME_CHAR, PROVIDER_BLOB, UPDATE_DATE, DOWNLOAD_DATE, IMPORT_DATE, SOURCESYSTEM_CD, UPLOAD_ID) FROM '/path/to/provider_dimension.csv' DELIMITER '|' CSV;

TRUNCATE i2b2demodata.patient_dimension;
COPY i2b2demodata.patient_dimension(PATIENT_NUM, VITAL_STATUS_CD, BIRTH_DATE, DEATH_DATE, SEX_CD, AGE_IN_YEARS_NUM, LANGUAGE_CD, RACE_CD, MARITAL_STATUS_CD, RELIGION_CD, ZIP_CD, STATECITYZIP_PATH, INCOME_CD, PATIENT_BLOB, UPDATE_DATE, DOWNLOAD_DATE, IMPORT_DATE, SOURCESYSTEM_CD, UPLOAD_ID) FROM '/path/to/patient_dimension.csv' DELIMITER '|' CSV;

TRUNCATE i2b2demodata.visit_dimension;
COPY i2b2demodata.visit_dimension(ENCOUNTER_NUM, PATIENT_NUM, ACTIVE_STATUS_CD, START_DATE, END_DATE, INOUT_CD, LOCATION_CD, LOCATION_PATH, LENGTH_OF_STAY, VISIT_BLOB, UPDATE_DATE, DOWNLOAD_DATE, IMPORT_DATE, SOURCESYSTEM_CD, UPLOAD_ID, AGE_IN_YEARS, TREATMENT) FROM '/path/to/visit_dimension.csv' DELIMITER '|' CSV;

TRUNCATE i2b2demodata.avk_fdb_t_leistungskosten;
COPY i2b2demodata.avk_fdb_t_leistungskosten FROM '/path/to/leistungskosten.csv' DELIMITER '|' CSV;
~~~

### Add indizes and key constraints

~~~sql
ALTER TABLE i2b2demodata.observation_fact ADD CONSTRAINT observation_fact_pk PRIMARY KEY (PATIENT_NUM, CONCEPT_CD, MODIFIER_CD, START_DATE, ENCOUNTER_NUM, INSTANCE_NUM, PROVIDER_ID);
ALTER TABLE i2b2demodata.patient_mapping ADD CONSTRAINT patient_mapping_pk PRIMARY KEY(PATIENT_IDE, PATIENT_IDE_SOURCE, PROJECT_ID);
ALTER TABLE i2b2demodata.provider_dimension ADD CONSTRAINT provider_dimension_pk PRIMARY KEY(PROVIDER_PATH, PROVIDER_ID);
ALTER TABLE i2b2demodata.patient_dimension ADD CONSTRAINT patient_dimension_pk PRIMARY KEY(PATIENT_NUM);
ALTER TABLE i2b2demodata.visit_dimension ADD CONSTRAINT visit_dimension_pk PRIMARY KEY(encounter_num, patient_num);
ALTER TABLE i2b2demodata.avk_fdb_t_leistungskosten ADD CONSTRAINT avk_fdb_t_leistungskosten_pkey PRIMARY KEY(patient_num, datum);

CREATE  INDEX OF_IDX_ClusteredConcept ON i2b2demodata.OBSERVATION_FACT( CONCEPT_CD );
CREATE INDEX OF_IDX_ALLObservation_Fact ON i2b2demodata.OBSERVATION_FACT( PATIENT_NUM , ENCOUNTER_NUM , CONCEPT_CD , START_DATE , PROVIDER_ID , MODIFIER_CD , INSTANCE_NUM, VALTYPE_CD , TVAL_CHAR , NVAL_NUM , VALUEFLAG_CD , QUANTITY_NUM , UNITS_CD , END_DATE , LOCATION_CD , CONFIDENCE_NUM);
CREATE INDEX OF_IDX_Start_Date ON i2b2demodata.OBSERVATION_FACT(START_DATE, PATIENT_NUM);
CREATE INDEX OF_IDX_Modifier ON i2b2demodata.OBSERVATION_FACT(MODIFIER_CD);
CREATE INDEX OF_IDX_Encounter_Patient ON i2b2demodata.OBSERVATION_FACT(ENCOUNTER_NUM, PATIENT_NUM, INSTANCE_NUM);
CREATE INDEX OF_IDX_UPLOADID ON i2b2demodata.OBSERVATION_FACT(UPLOAD_ID);
CREATE INDEX OF_IDX_SOURCESYSTEM_CD ON i2b2demodata.OBSERVATION_FACT(SOURCESYSTEM_CD);
CREATE UNIQUE INDEX OF_TEXT_SEARCH_UNIQUE ON i2b2demodata.OBSERVATION_FACT(TEXT_SEARCH_INDEX);
CREATE  INDEX VD_IDX_AGE_IN_YEARS ON i2b2demodata.VISIT_DIMENSION (AGE_IN_YEARS);
CREATE  INDEX VD_IDX_TREATMENT ON i2b2demodata.VISIT_DIMENSION (TREATMENT);
CREATE  INDEX pd_idx_name_char ON i2b2demodata.PROVIDER_DIMENSION (provider_id COLLATE pg_catalog."default", name_char COLLATE pg_catalog."default");
CREATE  INDEX pd_idx_uploadid ON i2b2demodata.PROVIDER_DIMENSION (upload_id);
CREATE  INDEX AVK_IDX_PSM ON i2b2demodata.avk_fdb_t_leistungskosten(patient_num, datum, summe_aller_kosten);
~~~

### Optimization

We further recommend to partition the observation_fact and visit_dimension tables by year. Furthermore clustering the observation_fact gives another performance boost. Finally, vacuumdb is helpful, too.