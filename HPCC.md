## Topics

- [[Federated database systems]] (Sven)
- [[jdbc driver for HPCC]] (Peter)
- [[HPCC ECL for i2b2]] (Marc)

## Additional Sections

- [[HPCC JDBC Driver Skeleton]]
- [[Converting SQL Queries to object tree]]
- [[Converting object tree to ECL]]
- [[How-to compile HPCC driver|Setting-up-von-HPCC-JDBC-Driver]] (in work)

## Setting up i2b2 with HPCC-JDBC driver 

1. Set the HPCC-JDBC Driver in `i2b2/edu.harvard.i2b2.cc/etc/jboss/crc-ds.xml` as follows:
    - for data source "QueryToolDemoDS" the connection url has to be the IP-address of the remote database
    - the remote database has to be accessible for external accesses

2. Additionally add the jar file to the folder "/edu.harvard.i2b2.server-common/lib/jdbc"
3. Add HPCC-JDBC Driver in build.xml of server-common cell. (target copy_jdbc_jar)