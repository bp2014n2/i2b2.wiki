Clustering a table according to an index means that the table gets physically sorted by the index. That leads to fewer blocks that need to be read when querying the clustered table. In PostgreSQL we can easily cluster with the following command:

~~~sql
CLUSTER table USING index;
~~~

For our database we could cluster like that

~~~sql
CLUSTER i2b2demodata.observation_fact USING OF_IDX_ClusteredConcept;
~~~