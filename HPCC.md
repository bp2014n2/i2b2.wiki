## Topics

- [[Federated database systems]] (Sven)
- [[jdbc driver for HPCC]] (Peter)
- [[HPCC ECL for i2b2]] (Marc)

## About

The High Performance Computing Cluster ([HPCC](http://hpccsystems.com/)) is a No-SQL database system developed by Lexis Nexis. Within this project we are going to use HPCC together with [[i2b2 | https://www.i2b2.org/]]. Queries that are sent to HPCC are written in ECL, a declarative and data centric programming language. Since i2b2 only supports queries written in SQL a translation is needed.

That translation is done by the [[JDBC driver |https://github.com/bp2014n2/hpcc-jdbc]] for HPCC, which is a fork of the [[original repository |https://github.com/hpcc-systems/hpcc-jdbc]]. Therefor a powerful parsing suite is added, which is based on the [[JSQLParser | https://github.com/JSQLParser/JSqlParser]]. The framework converts a given SQL to an easily traversable object tree. ([[more|Converting SQL Queries to object tree]]) The parser traverses the object tree and generates the appropriate ECL code. ([[more|Converting object tree to ECL]])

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