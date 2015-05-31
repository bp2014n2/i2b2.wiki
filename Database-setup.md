## General

We will use postgres from the command line via _psql_  
On Mac you need to create a role postgres before using the databases  
`createuser -s -r postgres`  
On Windows and Mac you need to add _psql_ to your path and append `-U postgres` to every command  
On Linux prepend every psql command with `sudo -u postgres`
All scripts are found in the [bp2014n2/i2b2-db](https://github.com/bp2014n2/i2b2-db) repository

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

To setup users and schemas run  
`psql -d i2b2 -f "setup_postgres.sql"`

### Load data
Download, save and unzip the [i2b2 sample data](http://54.93.194.56/i2b2createdb-1704.zip)  

~~~bash
wget http://54.93.194.56/i2b2createdb-1702.zip
unzip i2b2createdb-1702.zip
~~~

Open a command prompt and cd to _path/to/edu.harvard.i2b2.data/Release_1-7/NewInstall_  
`cd edu.harvard.i2b2.data/Release_1-7/NewInstall`  
Execute the following commands and pay attention that each succeeds

~~~bash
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

Next, we need to add a cost table

~~~bash
psql -d i2b2 -c "CREATE TABLE i2b2demodata.avk_fdb_t_leistungskosten (patient_num integer NOT NULL,  datum date NOT NULL,summe_aller_kosten real,  arztkosten real,  zahnarztkosten real,  apothekenkosten real,  krankenhauskosten real,  hilfsmittel real,  heilmittel real,  dialysesachkosten real,  krankengeld real);"
psql -d i2b2 -c "ALTER TABLE i2b2demodata.avk_fdb_t_leistungskosten OWNER TO i2b2demodata;"
~~~

Now, we can load our ontologies and other necessary data, except the actual data

~~~bash
psql -d i2b2 -c "TRUNCATE i2b2demodata.encounter_mapping;"
psql -d i2b2 -c "TRUNCATE i2b2demodata.observation_fact;"
psql -d i2b2 -c "TRUNCATE i2b2demodata.patient_dimension;"
psql -d i2b2 -c "TRUNCATE i2b2demodata.patient_mapping;"
psql -d i2b2 -c "TRUNCATE i2b2demodata.provider_dimension;"
psql -d i2b2 -c "TRUNCATE i2b2demodata.visit_dimension;"
psql -d i2b2 -c "ALTER TABLE i2b2demodata.visit_dimension ADD COLUMN AGE_IN_YEARS INT NULL;"
psql -d i2b2 -c "ALTER TABLE i2b2demodata.visit_dimension ADD COLUMN TREATMENT INT NULL;"
psql -d i2b2 -c "TRUNCATE i2b2demodata.concept_dimension;"
psql -d i2b2 -f setup/atc-concept-dimension.sql
psql -d i2b2 -f setup/icd-concept-dimension.sql
psql -d i2b2 -f setup/ops-concept-dimension.sql
psql -d i2b2 -f setup/ontology.sql
psql -d i2b2 -f setup/atc-meta.sql
psql -d i2b2 -f setup/icd-meta.sql
psql -d i2b2 -f setup/modifier_dimension.sql
psql -d i2b2 -f setup/modifier-meta.sql
psql -d i2b2 -f setup/fg-meta.sql
psql -d i2b2 -f setup/kh-meta.sql
psql -d i2b2 -f setup/ops-meta.sql
psql -d i2b2 -f setup/visit-meta.sql
psql -d i2b2 -f setup/insert_basecodes.sql
psql -d i2b2 -f setup/stammdaten.sql
psql -d i2b2 -f setup/alter-meta.sql
psql -d i2b2 -f setup/region-meta.sql
psql -d i2b2 -f setup/geschlecht-meta.sql
psql -d i2b2 -f setup/setup_table_access_table.sql
psql -d i2b2 -f setup/breakdown_statistics.sql
psql -d i2b2 -f setup/setup_girix.sql
~~~
Your database setup should be complete

### Allow external access (for linux server)
Log in as root user  
`sudo su`  
Execute the following commands

~~~
echo "host    all             all             54.93.194.56/32         md5" >> /etc/postgresql/9.4/main/pg_hba.conf
echo "host    all             all             141.89.224.0/21         md5" >> /etc/postgresql/9.4/main/pg_hba.conf
echo "host    all             all             54.93.130.121/32         md5" >> /etc/postgresql/9.4/main/pg_hba.conf
sed "s/#listen_addresses = 'localhost'/listen_addresses = '\*'/g" /etc/postgresql/9.4/main/postgresql.conf -i
/etc/init.d/postgresql restart
exit
~~~

## Migration
[Tutorial](http://no0p.github.io/postgresql/2014/03/29/upgrading-pg-ubuntu.html)