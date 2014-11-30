[Originial] (http://citusdata.com/downloads)

This guide aims on Single Node setup

## Installation
Download CitusDB [here] (http://packages.citusdata.com/readline-6.0/citusdb-3.0.1-1.amd64.deb)  
`wget http://packages.citusdata.com/readline-6.0/citusdb-3.0.1-1.amd64.deb`

Install via  
`sudo dpkg --install citusdb-3.0.1-1.amd64.deb`

Setup worker nodes via (here 2)
~~~
/opt/citusdb/3.0/bin/initdb -D /opt/citusdb/3.0/data.9700
/opt/citusdb/3.0/bin/initdb -D /opt/citusdb/3.0/data.9701
~~~
You can add as many as you want. Configure the port with the number at the end

Now we need to tell the master about our worker nodes  
Open the config file  
`vi /opt/citusdb/3.0/data/pg_worker_list.conf`  
And add something like that for every worker node
~~~
# HOSTNAME     [PORT]     [RACK]
localhost 9700
localhost 9701
~~~
Save and close the file

We can now start the CitusDB Cluster
~~~
/opt/citusdb/3.0/bin/pg_ctl -D /opt/citusdb/3.0/data -l path/to/log/logfile start
/opt/citusdb/3.0/bin/pg_ctl -D /opt/citusdb/3.0/data.9700 -o "-p 9700" -l path/to/log/logfile.9700 start
/opt/citusdb/3.0/bin/pg_ctl -D /opt/citusdb/3.0/data.9701 -o "-p 9701" -l path/to/log/logfile.9701 start
~~~

##Usage
We can use a standard psql shell with CitusDB  
We need to create every schema and database we use on master **and** worker nodes
We can only stage data in default schema but can alter it later via `ALTER TABLE my_table SET SCHEMA my_schema`  
You can access psql via  
`/opt/citusdb/3.0/bin/psql -h localhost -d postgres`

To create distibuted tables, we can use the standard PostgreSQL syntax for `CREATE TABLE` but need to append  
`DISTRIBUTE BY APPEND (my_coloumn);`

Afterwards we can only load data with the `\STAGE` command. Its syntax is equal to PostgreSQL's `COPY`