Load dataset from S3 Bucket
From eha-hpcc download **26-11-2014/datensatz.zip** and extract it local

### Drop indizes and key constraints

~~~sql
ALTER TABLE i2b2demodata.observation_fact DROP CONSTRAINT observation_fact_pk;
ALTER TABLE i2b2demodata.patient_mapping DROP CONSTRAINT patient_mapping_pk;
ALTER TABLE i2b2demodata.provider_dimension DROP CONSTRAINT provider_dimension_pk;
ALTER TABLE i2b2demodata.patient_dimension DROP CONSTRAINT patient_dimension_pk;


DROP INDEX i2b2demodata.OF_IDX_ClusteredConcept;
DROP INDEX i2b2demodata.OF_IDX_ALLObservation_Fact;
DROP INDEX i2b2demodata.OF_IDX_Start_Date;
DROP INDEX i2b2demodata.OF_IDX_Modifier;
DROP INDEX i2b2demodata.OF_IDX_Encounter_Patient;
DROP INDEX i2b2demodata.OF_IDX_UPLOADID;
DROP INDEX i2b2demodata.OF_IDX_SOURCESYSTEM_CD;
DROP INDEX i2b2demodata.OF_TEXT_SEARCH_UNIQUE;
~~~

### Import i2b2 data
~~~sql
TRUNCATE i2b2demodata.observation_fact; 
COPY i2b2demodata.observation_fact(ENCOUNTER_NUM, PATIENT_NUM, CONCEPT_CD, PROVIDER_ID, START_DATE, MODIFIER_CD, INSTANCE_NUM, VALTYPE_CD, TVAL_CHAR, NVAL_NUM, VALUEFLAG_CD, QUANTITY_NUM, UNITS_CD, END_DATE, LOCATION_CD, OBSERVATION_BLOB, CONFIDENCE_NUM, UPDATE_DATE, DOWNLOAD_DATE, IMPORT_DATE, SOURCESYSTEM_CD, UPLOAD_ID) FROM '/path/to/datamart/observation_fact.csv' DELIMITER '|' CSV;

TRUNCATE i2b2demodata.patient_mapping;
COPY i2b2demodata.patient_mapping(PATIENT_IDE, PATIENT_IDE_SOURCE, PATIENT_NUM, PATIENT_IDE_STATUS, PROJECT_ID, UPLOAD_DATE, UPDATE_DATE, DOWNLOAD_DATE, IMPORT_DATE, SOURCESYSTEM_CD, UPLOAD_ID) FROM '/path/to/datamart/patient_mapping.csv' DELIMITER '|' CSV;

TRUNCATE i2b2demodata.provider_dimension;
COPY i2b2demodata.provider_dimension(PROVIDER_ID, PROVIDER_PATH, NAME_CHAR, PROVIDER_BLOB, UPDATE_DATE, DOWNLOAD_DATE, IMPORT_DATE, SOURCESYSTEM_CD, UPLOAD_ID) FROM '/path/to/datamart/provider_dimension.csv' DELIMITER '|' CSV;

TRUNCATE i2b2demodata.patient_dimension;
COPY i2b2demodata.patient_dimension(PATIENT_NUM, VITAL_STATUS_CD, BIRTH_DATE, DEATH_DATE, SEX_CD, AGE_IN_YEARS_NUM, LANGUAGE_CD, RACE_CD, MARITAL_STATUS_CD, RELIGION_CD, ZIP_CD, STATECITYZIP_PATH, INCOME_CD, PATIENT_BLOB, UPDATE_DATE, DOWNLOAD_DATE, IMPORT_DATE, SOURCESYSTEM_CD, UPLOAD_ID) FROM '/path/to/stammdaten/patient_dimension.csv' DELIMITER '|' CSV;

\i Your/Path/testdata/datamart/concept_dimension.sql
\i Your/Path/testdata/datamart/modifier_dimension.sql
~~~

###Creating Ontologies
####Windows

Open psql shell

#####Preparation  
    \i Your/Path/testdata/ontology/ontology.sql"

#####Loading ontologies

    \i Your/Path/testdata/ontology/atc-meta.sql"
    \i Your/Path/testdata/ontology/fg-meta.sql"
    \i Your/Path/testdata/ontology/icd-meta.sql"
    \i Your/Path/testdata/ontology/modifier-meta.sql"

#####Preparation

    \i Your/Path/testdata/stammdaten/stammdaten.sql"

#####Loading ontologies

     \i Your/Path/testdata/stammdaten/alter-meta.sql"
     \i Your/Path/testdata/stammdaten/region-meta.sql"
     \i Your/Path/testdata/stammdaten/geschlecht-meta.sql"  
 
####Mac
#####Preparation
    psql -d i2b2 -f ontology.sql

#####Loading ontologies 
    psql -d i2b2 -f atc-meta.sql 
    psql -d i2b2 -f icd-meta.sql
    psql -d i2b2 -f modifier-meta.sql
    psql -d i2b2 -f fg-meta.sql

#####Preparation
    psql -d i2b2 -f stammdaten.sql

#####Loading ontologies
     psql -d i2b2 -f  alter-meta.sql
     psql -d i2b2 -f region-meta.sql
     psql -d i2b2 -f  geschlecht-meta.sql 

### Add indizes and key constraints
~~~sql
ALTER TABLE i2b2demodata.observation_fact ADD CONSTRAINT observation_fact_pk PRIMARY KEY (PATIENT_NUM, CONCEPT_CD, MODIFIER_CD, START_DATE, ENCOUNTER_NUM, INSTANCE_NUM, PROVIDER_ID);

ALTER TABLE i2b2demodata.patient_mapping ADD CONSTRAINT patient_mapping_pk PRIMARY KEY(PATIENT_IDE, PATIENT_IDE_SOURCE, PROJECT_ID);

ALTER TABLE i2b2demodata.provider_dimension ADD CONSTRAINT provider_dimension_pk PRIMARY KEY(PROVIDER_PATH, PROVIDER_ID);

ALTER TABLE i2b2demodata.patient_dimension ADD CONSTRAINT patient_dimension_pk PRIMARY KEY(PATIENT_NUM);
~~~

~~~sql
/* add index on concept_cd */
CREATE  INDEX OF_IDX_ClusteredConcept ON i2b2demodata.OBSERVATION_FACT
(
	CONCEPT_CD 
);

/* add an index on most of the observation_fact fields */
CREATE INDEX OF_IDX_ALLObservation_Fact ON i2b2demodata.OBSERVATION_FACT
(
	PATIENT_NUM ,
	ENCOUNTER_NUM ,
	CONCEPT_CD ,
	START_DATE ,
	PROVIDER_ID ,
	MODIFIER_CD ,
	INSTANCE_NUM,
	VALTYPE_CD ,
	TVAL_CHAR ,
	NVAL_NUM ,
	VALUEFLAG_CD ,
	QUANTITY_NUM ,
	UNITS_CD ,
	END_DATE ,
	LOCATION_CD ,
	CONFIDENCE_NUM
);
/* add additional indexes on observation_fact fields */
CREATE INDEX OF_IDX_Start_Date ON i2b2demodata.OBSERVATION_FACT(START_DATE, PATIENT_NUM);
CREATE INDEX OF_IDX_Modifier ON i2b2demodata.OBSERVATION_FACT(MODIFIER_CD);
CREATE INDEX OF_IDX_Encounter_Patient ON i2b2demodata.OBSERVATION_FACT(ENCOUNTER_NUM, PATIENT_NUM, INSTANCE_NUM);
CREATE INDEX OF_IDX_UPLOADID ON i2b2demodata.OBSERVATION_FACT(UPLOAD_ID);
CREATE INDEX OF_IDX_SOURCESYSTEM_CD ON i2b2demodata.OBSERVATION_FACT(SOURCESYSTEM_CD);
CREATE UNIQUE INDEX OF_TEXT_SEARCH_UNIQUE ON i2b2demodata.OBSERVATION_FACT(TEXT_SEARCH_INDEX);
~~~