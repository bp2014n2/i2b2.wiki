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

There are different ways to implement a federated database system, which I would describe if it becomes necessary. Before implementing the federated system research was needed in order to find an appropriate way, which can be looked up [[here | Prior research about ways-to implement federated database system]].

## Using HPCC-JDBC driver with i2b2

1. Set the HPCC-JDBC Driver in `i2b2/edu.harvard.i2b2.cc/etc/jboss/crc-ds.xml` as follows:
    - for data source "QueryToolDemoDS" the connection url has to be the IP-address of the remote database
    - the remote database has to be accessible for external accesses

2. Additionally add the jar file to the folder "/edu.harvard.i2b2.server-common/lib/jdbc"
3. Add HPCC-JDBC Driver in build.xml of server-common cell. (target copy_jdbc_jar)

## Additional information

- [Dissertation as book about federated databases (German)](http://www.amazon.de/F%C3%B6derierte-Datenbanksysteme-Datenintegration-Stefan-Conrad/dp/3540631763/ref=sr_1_1?ie=UTF8&qid=1421934731&sr=8-1&keywords=f%C3%B6derierte+datenbanksysteme)
- JDBC Driver HPCC: [Source Code](https://github.com/hpcc-systems/hpcc-jdbc) &
[Download](http://hpccsystems.com/products-and-services/products/plugins/JDBC-Driver)
- JDBC Driver PostgreSQL: [Source Code](https://github.com/pgjdbc/pgjdbc) &
[Download](https://jdbc.postgresql.org/)