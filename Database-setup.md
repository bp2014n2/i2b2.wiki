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
echo "host    all             all             54.93.194.56/32         md5" >> /etc/postgresql/9.4/main/pg_hba.conf
echo "host    all             all             141.89.224.0/21         md5" >> /etc/postgresql/9.4/main/pg_hba.conf
echo "host    all             all             54.93.130.121/32         md5" >> /etc/postgresql/9.4/main/pg_hba.conf
sed "s/#listen_addresses = 'localhost'/listen_addresses = '\*'/g" /etc/postgresql/9.4/main/postgresql.conf -i
/etc/init.d/postgresql restart
exit
~~~

## Migration
[Tutorial](http://no0p.github.io/postgresql/2014/03/29/upgrading-pg-ubuntu.html)