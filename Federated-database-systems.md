## About
Federated database systems are used to integrate existing, independent sources of data in order to allow an abstract access.

In general there is a global database scheme (in our case the existing one, but mostly a new one) that hides the different underlying database systems.

Federated database systems normally arise out of the fusion of different database systems, which often results in e.g. structural conflicts. (Relational vs. object-oriented ones)
However, we are currently not affected of such problems.

Which problems may occur using federated database systems?
- no global transactions
- missing Deadlock-recognition
- problem of integrating different data sources?
- need different languages to access the databases?

necessary to solve these problems:
- scheduling
- synchronisation
- recovery mechanisms

There are different ways to implement a federated database system, which I would be if it becomes necessary.

## Roadmap

1. Implement HPCC-conform SQL-syntax in i2b2 (min. 3 days)
   - understanding the i2b2 code and find all pieces where sql queries are generated
   - refactor current sql generation for PostgreSQL
   - based upon implementation for PostgreSQL
2. Query Optimizing? (open end)
   - all temp tables needed?
   - better joining?
   - making syntax clearer?
   - easier query parsing for translation to ECL
   - build a query tree in to optimise db accesses
   - build ECL from query/object tree?
3. Check compatibility of "linking i2b2 CRC cell to a remote database" with HPCC (if not compatible, a new JDBC Wrapper has to be implemented, would need a new estimation) (1 day after HPCC JDBC driver is ready)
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

## Additional information

- [Dissertation as book about federated databases (German)](http://www.amazon.de/F%C3%B6derierte-Datenbanksysteme-Datenintegration-Stefan-Conrad/dp/3540631763/ref=sr_1_1?ie=UTF8&qid=1421934731&sr=8-1&keywords=f%C3%B6derierte+datenbanksysteme)
- JDBC Driver HPCC: [Source Code](https://github.com/hpcc-systems/hpcc-jdbc) &
[Download](http://hpccsystems.com/products-and-services/products/plugins/JDBC-Driver)
- JDBC Driver PostgreSQL: [Source Code](https://github.com/pgjdbc/pgjdbc) &
[Download](https://jdbc.postgresql.org/)