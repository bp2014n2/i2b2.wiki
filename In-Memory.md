# Results

Test Environment: VM: Ubuntu 14.04.1, 5GB RAM, 2x3.2GHz Intel i5  on reduced observation_fact with 1 million entries.

## No In-Memory 
Level 1 (Anästhesiologie):  2.1 secs  
Level 2:  17,7  
Level 3:  

## In-Memory (with 3GB RAM drive)
Level 1:   
Level 2:  
Level 3:  

#Queries

Queries are made according to [test queries](https://github.com/bp2014n2/i2b2/wiki/Test-Queries) with small changes due to bugs in the webclient. Level 2 and 3 are simplified to ensure to not get 0 as a patient_count to prevent supposed mechanisms in i2b2 that would cancel a query before it is finished because it found 0 results.
Result type is always number of  patients.

Level 1 used with Fachgruppe 4: Anästhesiologie
Level 2 used as described dropping the constraint of Orthopädie treatment because it excludes the only patient.
