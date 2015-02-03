## General information

The jdbc driver for HPCC is avaible [here](http://hpccsystems.com/products-and-services/products/plugins/JDBC-Driver).

## Importing data to HPCC

To start querying data via the jdbc driver there is a need to import this data first into the HPCC Cluster. For test purposes a virtual machine (avaibale [here](http://hpccsystems.com/download/hpcc-vm-image)) has been set up. Afterwards you start this machine and simultaneously open a web browser. Connect to the "server" (the standard address of the machine is http://192.168.56.101:8010/). In the top bar go to "Files" and then to "Landing zone". Upload your file ("~i2b2demodata" as a prefix!). **ATTENTION: Make sure that ~ is written before the prefix!!!**. Before you can query via jdbc you need to use the OUTPUT command. In the top bar go to "ECL" and then "Playground". Use the schema of the data and the OUTPUT command to create the meta data needed.

~~~SQL
#OPTION('outputlimit', 2000);

Layout_Obs := RECORD
 UNSIGNED5 encounter_num;
 UNSIGNED5 patient_num;
 STRING50 concept_cd;
 STRING50 provider_id;
 STRING25 start_date;
 STRING100 modifier_cd;
 UNSIGNED5 instance_num;
 STRING50 valtype_cd;
 STRING255 tval_char;
 DECIMAL18_5 nval_num;
 STRING50 valueflag_cd;
 DECIMAL18_5 quantity_num;
 STRING50 vunits_cd;
 STRING25 end_date;
 STRING50 location_cd;
 STRING observation_blob;
 DECIMAL18_5 confidence;
 STRING25 update_date;
 STRING25 download_date;
 STRING25 import_date;
 STRING50 sourcesystem_cd;
 UNSIGNED5 upload_id;
END;

allPeople := DATASET('~i2b2demodata::observation_fact.csv',Layout_Obs,CSV(separator('|')));
OUTPUT(allPeople,,'~i2b2demodata::observation_fact',OVERWRITE);
~~~

What can you see?

First the option 'outputlimit' needs to be set to the highest value (2000MB) to ensure that the data can be uploaded. HPCC has big trouble when uploading such a big data package like the observation fact table.
Second the schema for the observation fact table is set via the key word "RECORD" and is saved into a variable.
Third a data set is created from the file you uploaded.
Fourth the data set is written to disk.

## The jdbc driver itself

Assuming you have a running server with an HPCC cluster and data in it you can simply use the provided jdbc driver like every jdbc driver you know. 

**Example** (commented code)

~~~JAVA
/* Where can you find the driver */
Class.forName("org.hpccsystems.jdbcdriver.HPCCDriver");
Driver jdbcdriver = DriverManager.getDriver("jdbc:hpcc");

/* Create a new connection and properties for it */
HPCCConnection hpccConnection= null;
Properties connectionProperties = new Properties();
connectionProperties.put("ServerAddress", "192.168.56.101");
/* The EclResultLimit property is the property which limits the result set to a certain number (same as "LIMIT 100") */
connectionProperties.put("EclResultLimit", "100");
String jdbcURL = "jdbc:hpcc;ServerAddress=192.168.124.128";

/* Establish the connection to the server */
hpccConnection= (HPCCConnection) jdbcdriver.connect(jdbcURL , connectionProperties);

/* Create your SQL statement and execute it */
HPCCStatement sqlStatement= (HPCCStatement) hpccConnection.createStatement();			 
String query= "select * from i2b2demodata::observation_fact";
HPCCResultSet resultSet= (HPCCResultSet) sqlStatement.executeQuery(query);
~~~

## Troubles

* Compiling the driver is not that easy (currently a downloaded .jar is used)
* (Several) data types not (perfectly) supported yet
* Several driver functions not implemented yet

## Roadmap

1. Import all of the tables into HPCC

  i. _Fix NumberFormatException bug_

  ii. _Write a Script to get the ECL import code from our SQL scripts_

  iii. _Make it easier to upload files - maybe put it directly on the server?_
2. Run queries (L1 - L3) and compare the time needed with the PostgreSQL benchmark
3. If needed for the process above implement missing functions of the driver
4. Make compiling the driver easy