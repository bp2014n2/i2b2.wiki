##In-Memory
The table we move to and kept in memory is `i2b2demodata.observation_fact`

|         | Standard | obs_fact IM      |
| ------- | -------- | ---------------- |
| Level 1 |  141.550 | 100.535 (-29.0%) |
| Level 2 | 1627.178 |  37.914 (-97.7%) |
| Level 3 | 3378.083 |  93.536 (-97.2%) |

![image](https://cloud.githubusercontent.com/assets/6913115/5626141/893a5fac-9587-11e4-97c6-43e2cdcf8dd1.png)

#AWS Messergebnisse

####Before Partitioning
* Running Query Level-1.sql
* Duration:  27549.146 ms
* Running Query Level-2.sql
* Duration:  55910.328 ms
* Running Query Level-3.sql
* Duration:  43915.823 ms

~~~
Running Level-1.sql
Duration:  104360.210 ms
Duration:  31482.515 ms
Duration:  30803.393 ms
Duration:  32165.747 ms
Duration:  31061.223 ms
Duration:  31430.518 ms
Duration:  31144.480 ms
Duration:  32123.580 ms
Duration:  31172.797 ms
Duration:  31198.095 ms
Running Level-2.sql
Duration:  11746.611 ms
Duration:  10966.906 ms
Duration:  10923.492 ms
Duration:  10912.742 ms
Duration:  10925.140 ms
Duration:  10892.514 ms
Duration:  10939.348 ms
Duration:  10904.231 ms
Duration:  10937.999 ms
Duration:  10943.183 ms
Running Level-3.sql
Duration:  43958.489 ms
Duration:  43763.743 ms
Duration:  43856.941 ms
Duration:  43817.063 ms
Duration:  43745.974 ms
Duration:  43695.576 ms
Duration:  43679.324 ms
Duration:  43630.685 ms
Duration:  43808.031 ms
Duration:  43714.649 ms
~~~

####With Partitions
~~~
Running Level-1.sql
Duration:  28350.050 ms
Duration:  27738.722 ms
Duration:  28348.261 ms
Duration:  27645.445 ms
Duration:  28813.637 ms
Duration:  27656.320 ms
Duration:  28778.314 ms
Duration:  27681.753 ms
Duration:  28287.040 ms
Duration:  27577.667 ms
Running Level-2.sql
Duration:  5102.555 ms
Duration:  5079.207 ms
Duration:  5111.450 ms
Duration:  5059.269 ms
Duration:  5100.793 ms
Duration:  5052.646 ms
Duration:  5097.637 ms
Duration:  5046.390 ms
Duration:  5106.061 ms
Duration:  5050.121 ms
Running Level-3.sql
Duration:  35263.495 ms
Duration:  35225.399 ms
Duration:  35262.535 ms
Duration:  35179.952 ms
Duration:  35199.469 ms
Duration:  35276.911 ms
Duration:  35283.138 ms
Duration:  35343.998 ms
Duration:  35267.453 ms
Duration:  35301.297 ms
~~~

####RAM Only
* Running Query Level-1.sql
* Duration:  30986.627 ms
* Running Query Level-2.sql
* Duration:  11095.785 ms
* Running Query Level-3.sql
* Duration:  43880.781 ms

####RAM & Partitions
~~~
Running Level-1.sql
Duration:  27809.572 ms
Duration:  27770.815 ms
Duration:  29299.344 ms
Duration:  27733.334 ms
Duration:  27649.369 ms
Duration:  27723.527 ms
Duration:  27781.578 ms
Duration:  27974.652 ms
Duration:  27716.698 ms
Duration:  27709.813 ms
Running Level-2.sql
Duration:  5181.244 ms
Duration:  5187.242 ms
Duration:  5173.686 ms
Duration:  5157.313 ms
Duration:  5160.848 ms
Duration:  5136.113 ms
Duration:  5163.470 ms
Duration:  5132.917 ms
Duration:  5185.085 ms
Duration:  5126.661 ms
Running Level-3.sql
Duration:  35418.063 ms
Duration:  35355.516 ms
Duration:  35333.326 ms
Duration:  35274.340 ms
Duration:  35362.986 ms
Duration:  35317.777 ms
Duration:  35405.749 ms
Duration:  35489.959 ms
Duration:  35321.218 ms
Duration:  35463.298 ms
~~~

## Results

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