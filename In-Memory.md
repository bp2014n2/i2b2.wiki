##Setup

To create a ramdisk execute the following commands:
~~~
sudo mkdir /media/ramdisk #or where you want to mount your ramdisk
sudo mount -t tmpfs -o size=6000M tmpfs /media/ramdisk
sudo chown postgres /media/ramdisk #or your database root user
~~~
If you want to assure that there is no data written into swap use:
~~~
sudo mount -t ramfs ramfs /media/ramdisk
~~~
Afterwards log into psql i2b2 as postgres (or your database and user).
Execute the following SQL commands, to create a tablespace on the ramdisk and move the observation_fact table into ram:
~~~sql
CREATE TABLESPACE ramdisk LOCATION '/media/ramdisk';
ALTER TABLE i2b2demodata.observation_fact SET TABLESPACE ramdisk;
~~~
You can alter every tables' tablespace (/location) this way.

To move all tables/views/etc. of a certain schema, use the following code snippet.

~~~
for tbl in `psql -qAt -c "select tablename from pg_tables where schemaname = '${SCHEMA_NAME}';" ${DB_NAME}` \
           `psql -qAt -c "select sequence_name from information_schema.sequences where sequence_schema = '${SCHEMA_NAME}';" ${DB_NAME}` \
           `psql -qAt -c "select table_name from information_schema.views where table_schema = '${SCHEMA_NAME}';" ${DB_NAME}` ;
do  
    psql -c "alter table ${SCHEMA_NAME}.$tbl set tablespace ${NEW_TABLESPACE}" ${DB_NAME} ;
done
~~~
Of course you might want to replace the ${DB_NAME}, ${NEW_TABLESPACE} and ${SCHEMA_NAME} with things like i2b2, ramdisk and i2b2demodata.