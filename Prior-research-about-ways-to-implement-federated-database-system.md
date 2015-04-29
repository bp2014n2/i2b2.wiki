As foundation of implementing a federated database system different ways are evaluated and weighted. 

## Roadmap
1. Convert SQL to object tree
   - analyse SQL statements that are used
   - implement conversion using JSqlParser
2. Check compatibility of "linking i2b2 CRC cell to a remote database" with HPCC (if not compatible, a new JDBC Wrapper has to be implemented, would need a new estimation) (1 day after HPCC JDBC driver is ready)
   - currently just tested with two PostgreSQL databases
   - due to experiences with i2b2: should not be a problem
       - set IP
       - set JDBC driver

## Protocol

1. Option (develop own JDBC-Driver)

   - implement JDBC interface to offer API for i2b2
   - redirect queries to the appropriate table by checking for the schema (is schema equal to "i2b2demodata"?)
   - choose the fitting JDBC driver for PostgreSQL or HPCC and call the API methods
   - recognize deadlocks and other relevant problems

2. Option (setting database during deployment)

This option is tested by two databases running in two different virtual machines A and B, whereby one contains the schema i2b2demodata, whereas the other does not. The latter one is used to run the webclient, i2b2 and the JBoss Server. For implementing that approach there are two ways:
1. Moving the whole CRC cell to VM A
2. Only inserting the schema on VM A
In both cases the database location has to be set in the following two files of the CRC cell:
      
- `etc/jboss/crc-ds.xml`
- `etc/spring/CRCLoaderApplicationContext.xml`

a.    Moving the whole CRC
   - set database type in build.properties
   - JBoss is running on both VMs
b.    Only inserting the schema 
   - set the IP of second database in CRC cell 
   - JBoss is running only on VM A

### Intermediate result
Tested option #2 in a spike

configure in `i2b2/edu.harvard.i2b2.cc/etc/jboss/crc-ds.xml` the following:

- for data source "QueryToolDemoDS" the connection url has to be the IP-address of the remote database
- the remote database has to be accessible for external accesses

The system has been approved, when using two PostgreSQL databases. Next step would be testing, if the systems works with two different database systems. 
Skipped testing with Oracle DB because of the complexity setting up Oracle DB. Due to limited time other aspects are more relevant.