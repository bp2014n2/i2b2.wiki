#ToDo: Format
AWS:

####Before Partitioning
* Running Query Level-1.sql
* Duration:  27549.146 ms
* Running Query Level-2.sql
* Duration:  55910.328 ms
* Running Query Level-3.sql
* Duration:  43915.823 ms

####After Partitioning
Running Query Level-1.sql
Duration:  13.822 ms
Running Query Level-2.sql
Duration:  36.170 ms
Running Query Level-3.sql
Duration:  23913.348 ms

####RAM Only
* Running Query Level-1.sql
* Duration:  30986.627 ms
* Running Query Level-2.sql
* Duration:  11095.785 ms
* Running Query Level-3.sql
* Duration:  43880.781 ms

# Results

Test Environment: VM: Ubuntu 14.04.1, 5GB RAM, 2x3.2GHz Intel i5  on reduced observation_fact with 1 million entries.

[Spreadsheet](https://docs.google.com/spreadsheets/d/1mlsHQOflY6mUNtBJH6cyqcQ1GiTwOog_lpaQomGbj0c/edit?usp=sharing)

Average of 5 runs per level, default cache settings

| | no in-memory | in-memory using 3GB tempfs ramdisk| 
| --- | --- |  --- |
| Level 1 | 2038ms  | 1961ms  |
| Level 2 | 1401ms | 809ms |
| Level 3 | 31471ms | 27000ms|

## Details

### Level 1
![image](https://cloud.githubusercontent.com/assets/7074913/5264096/1a81b1ec-7a38-11e4-86ef-052627643b47.png)

### Level 2
![image](https://cloud.githubusercontent.com/assets/7074913/5264125/604fc1be-7a38-11e4-9eef-c9612016a4d3.png)

### Level 3
![image](https://cloud.githubusercontent.com/assets/7074913/5264134/6ab2879a-7a38-11e4-8743-b58c6dc3a265.png)

### Comparison
![image](https://cloud.githubusercontent.com/assets/7074913/5264137/743556c6-7a38-11e4-91e6-f6339e93ec86.png)



#Queries

Queries are made according to [test queries](https://github.com/bp2014n2/i2b2/wiki/Test-Queries) with small changes due to bugs in the webclient. Level 2 and 3 are simplified to ensure to not get 0 as a patient_count to prevent supposed mechanisms in i2b2 that would cancel a query before it is finished because it found 0 results.
Result type is always number of  patients.

Level 1 used with Fachgruppe 4: Anästhesiologie
Level 2 used as described dropping the constraint of Orthopädie treatment because it excludes the only patient.