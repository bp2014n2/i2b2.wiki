##In-Memory Setup

To create a ramdisk execute the following commands:
~~~
sudo mkdir /media/ramdisk #or where you want to mount your ramdisk
sudo chown postgres /media/ramdisk #or your database root user
sudo mount -t tmpfs -o size=6000M tmpfs /media/ramdisk
~~~
If you want to assure that there is no data written into swap use:
~~~
sudo mount -t ramfs ramfs /media/ramdisk
~~~
Afterwards log into psql i2b2 as postgres (or your database and user).
Execute the following SQL commands, to create a tablespace on the ramdisk and move the observation_fact table into ram:
~~~
create tablespace ramdisk location '/media/ramdisk';
alter table i2b2demodata.observation_fact set tablespace ramdisk;
~~~
You can alter every tables' tablespace (/location) this way.

To move all tables/views/etc. of a certain schema, use the move_all_tables-script.

~~~
move_all_tables.sh

#!/bin/bash
 
usage()
{
cat << EOF
usage: $0 options
 
This script sets tablespace for all tables, sequences and views for a given database
 
OPTIONS:
   -h      Show this message
   -d      Database name
   -t      Tablespace
EOF
}
 
DB_NAME=
NEW_TABLESPACE=
 
while getopts ":h:d:t:" OPTION 
do
    case $OPTION in
        h)  
            usage
            exit 1
            ;;  
        d)  
            DB_NAME=$OPTARG
            ;;  
        t)  
            NEW_TABLESPACE=$OPTARG
            ;;  
    esac
done
 
if [[ -z $DB_NAME ]] || [[ -z $NEW_TABLESPACE ]]
then
     usage
     exit 1
fi
 
for tbl in `psql -qAt -c "select tablename from pg_tables where schemaname = 'i2b2demodata';" ${DB_NAME}` \
           `psql -qAt -c "select sequence_name from information_schema.sequences where sequence_schema = 'i2b2demodata';" ${DB_NAME}` \
           `psql -qAt -c "select table_name from information_schema.views where table_schema = 'i2b2demodata';" ${DB_NAME}` ;
do  
    psql -c "alter table i2b2demodata.$tbl set tablespace ${NEW_TABLESPACE}" ${DB_NAME} ;
done
~~~