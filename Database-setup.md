## General

We will use postgres from the command line via _psql_  
On Mac you need to create a role postgres before using the databases  
`createuser -s -r postgres`  
On Windows and Mac you need to add _psql_ to your path and append `-U postgres` to every command  
On Linux prepend every psql command with `sudo -u postgres`

## 1. Prerequisites

You need to install

- ant (`sudo apt-get install ant` on Linux)
- an unzip program (`sudo apt-get install unzip` on Linux)

## 2. Installation

Download links

- [Windows](http://www.enterprisedb.com/products-services-training/pgdownload#windows)
- [Mac](http://postgresapp.com/)

Linux command line  
`sudo apt-get install postgresql`

## 3. Database setup

### First steps

At first, set a password for user postgres  
`psql`  
Type `\password` and set your password  
Exit with `\q`

Create the i2b2 database  
`psql -c "CREATE DATABASE i2b2;"`

To setup users and schemas, download [this](http://54.93.194.56/setup_postgres.sql) SQL-script  
`wget http://54.93.194.56/setup_postgres.sql`  
Run it via  
`psql -d i2b2 -f "setup_postgres.sql"`

### Load data
Download, save and unzip the [i2b2 sample data](http://54.93.194.56/i2b2createdb-1702.zip)  

~~~
wget http://54.93.194.56/i2b2createdb-1702.zip
unzip i2b2createdb-1702.zip
~~~

Open a command prompt and cd to _path/to/edu.harvard.i2b2.data/Release_1-7/NewInstall_  
`cd edu.harvard.i2b2.data/Release_1-7/NewInstall`  
Execute the following commands and pay attention that each succeeds

~~~
cd Crcdata
ant -f data_build.xml create_crcdata_tables_release_1-7
ant -f data_build.xml create_procedures_release_1-7
ant -f data_build.xml db_demodata_load_data
cd ../Hivedata
ant -f data_build.xml create_hivedata_tables_release_1-7
ant -f data_build.xml db_hivedata_load_data
cd ../Imdata
ant -f data_build.xml create_imdata_tables_release_1-7
ant -f data_build.xml db_imdata_load_data
cd ../Metadata
ant -f data_build.xml create_metadata_tables_release_1-7
ant -f data_build.xml db_metadata_load_data
cd ../Pmdata
ant -f data_build.xml create_pmdata_tables_release_1-7
ant -f data_build.xml create_triggers_release_1-7
ant -f data_build.xml db_pmdata_load_data
cd ../Workdata
ant -f data_build.xml create_workdata_tables_release_1-7
ant -f data_build.xml db_workdata_load_data
~~~

Your database setup should be complete

### Allow external access (for linux server)
Log in as root user  
`sudo su`  
Execute the following commands

~~~
echo "host    all             all             54.93.194.56/32         md5" >> /etc/postgresql/9.3/main/pg_hba.conf
echo "host    all             all             141.89.224.0/21         md5" >> /etc/postgresql/9.3/main/pg_hba.conf
sed "s/#listen_addresses = '\*'/listen_addresses = '*'/g" /etc/postgresql/9.3/main/postgresql.conf -i
/etc/init.d/postgresql restart
exit
~~~

## 4. Load dataset

Load dataset from S3 Bucket
From eha-hpcc download **26-11-2014/datensatz.zip** and extract it local

### Drop indizes and key constraints

~~~ 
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
~~~ 
TRUNCATE i2b2demodata.observation_fact; 
COPY i2b2demodata.observation_fact(ENCOUNTER_NUM, PATIENT_NUM, CONCEPT_CD, PROVIDER_ID, START_DATE, MODIFIER_CD, INSTANCE_NUM, VALTYPE_CD, TVAL_CHAR, NVAL_NUM, VALUEFLAG_CD, QUANTITY_NUM, UNITS_CD, END_DATE, LOCATION_CD, OBSERVATION_BLOB, CONFIDENCE_NUM, UPDATE_DATE, DOWNLOAD_DATE, IMPORT_DATE, SOURCESYSTEM_CD, UPLOAD_ID) FROM '/path/to/datamart/observation_fact.csv' DELIMITER '|' CSV;

TRUNCATE i2b2demodata.patient_mapping;
COPY i2b2demodata.patient_mapping(PATIENT_IDE, PATIENT_IDE_SOURCE, PATIENT_NUM, PATIENT_IDE_STATUS, PROJECT_ID, UPLOAD_DATE, UPDATE_DATE, DOWNLOAD_DATE, IMPORT_DATE, SOURCESYSTEM_CD, UPLOAD_ID) FROM '/path/to/datamart/patient_mapping.csv' DELIMITER '|' CSV;

TRUNCATE i2b2demodata.provider_dimension;
COPY i2b2demodata.provider_dimension(PROVIDER_ID, PROVIDER_PATH, NAME_CHAR, PROVIDER_BLOB, UPDATE_DATE, DOWNLOAD_DATE, IMPORT_DATE, SOURCESYSTEM_CD, UPLOAD_ID) FROM '/path/to/datamart/provider_dimension.csv' DELIMITER '|' CSV;

TRUNCATE i2b2demodata.patient_dimension;
COPY i2b2demodata.patient_dimension(PATIENT_NUM, VITAL_STATUS_CD, BIRTH_DATE, DEATH_DATE, SEX_CD, AGE_IN_YEARS_NUM, LANGUAGE_CD, RACE_CD, MARITAL_STATUS_CD, RELIGION_CD, ZIP_CD, STATECITYZIP_PATH, INCOME_CD, PATIENT_BLOB, UPDATE_DATE, DOWNLOAD_DATE, IMPORT_DATE, SOURCESYSTEM_CD, UPLOAD_ID) FROM '/path/to/stammdaten/patient_dimension.csv' DELIMITER '|' CSV;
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
    psql -q i2b2 -f ontology.sql

#####Loading ontologies 
    psql -q i2b2 -f atc-meta.sql 
    psql -q i2b2 -f icd-meta.sql
    psql -q i2b2 -f modifier-meta.sql
    psql -q i2b2 -f fg-meta.sql

#####Preparation
    psql -q i2b2 -f stammdaten.sql

#####Loading ontologies
     psql -q i2b2 -f  alter-meta.sql
     psql -q i2b2 -f region-meta.sql
     psql -q i2b2 -f  geschlecht-meta.sql 

### Add indizes and key constraints
~~~
ALTER TABLE i2b2demodata.observation_fact ADD CONSTRAINT observation_fact_pk PRIMARY KEY (PATIENT_NUM, CONCEPT_CD, MODIFIER_CD, START_DATE, ENCOUNTER_NUM, INSTANCE_NUM, PROVIDER_ID);

ALTER TABLE i2b2demodata.patient_mapping ADD CONSTRAINT patient_mapping_pk PRIMARY KEY(PATIENT_IDE, PATIENT_IDE_SOURCE, PROJECT_ID);

ALTER TABLE i2b2demodata.provider_dimension ADD CONSTRAINT provider_dimension_pk PRIMARY KEY(PROVIDER_PATH, PROVIDER_ID);

ALTER TABLE i2b2demodata.patient_dimension ADD CONSTRAINT patient_dimension_pk PRIMARY KEY(PATIENT_NUM);
~~~

~~~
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