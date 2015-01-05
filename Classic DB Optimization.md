##Configuration

##Partitioning
The table we partitioned is `i2b2demodata.observation_fact`

|         | Standard | start_date       | concept_cd       |
| ------- | -------- | ---------------- | ---------------- |
| Level 1 |  141.550 | 184.479 (+30.3%) | 257.153 (+81.7%) |
| Level 2 | 1627.178 |  10.312 (-99.4%) |  54.636 (-96.6%) |
| Level 3 | 3378.083 |  45.965 (-98.6%) | 434.474 (-87.1%) |

![image](https://cloud.githubusercontent.com/assets/2177801/5612305/086dfb40-94d3-11e4-9522-561af0aa02ba.png)

##Clustering

|         | Standard | OF_IDX_ClusteredConcept |
| ------- | -------- | ----------------------- |
| Level 1 |  141.550 | 147.768  (+4.4%)        |
| Level 2 | 1627.178 | 136.505 (-91.6%)        |
| Level 3 | 3378.083 |  39.901 (-98.8%)        |

![image](https://cloud.githubusercontent.com/assets/2177801/5612310/17309cd2-94d3-11e4-88b0-e674ce508040.png)

##PostgreSQL 9.4

|         | Standard | PostgreSQL 9.4    |
| ------- | -------- | ----------------- |
| Level 1 |  141.550 |  117.371 (-17.1%) |
| Level 2 | 1627.178 | 1214.269 (-25.4%) |
| Level 3 | 3378.083 | 2301.551 (-31.7%) |

![image](https://cloud.githubusercontent.com/assets/3071446/5612967/42efc33e-94dd-11e4-9a62-247630c57770.png)

##Total

|         | Standard | Configuration | Partitioning     | Clustering       | PostgreSQL 9.4    | Merged          |
| ------- | -------- | ------------- | ---------------- | ---------------- | ----------------- | --------------- |
| Level 1 |  141.550 |               | 184.479 (+30.3%) | 147.768  (+4.4%) |  117.371 (-17.1%) | 59.045 (-58.3%) |
| Level 2 | 1627.178 |               |  10.312 (-99.4%) | 136.505 (-91.6%) | 1214.269 (-25.4%) |  5.674 (-99.7%) |
| Level 3 | 3378.083 |               |  45.965 (-98.6%) |  39.901 (-98.8%) | 2301.551 (-31.7%) | 31.937 (-99.1%) |

![image](https://cloud.githubusercontent.com/assets/2177801/5612566/600ef418-94d7-11e4-975c-34158b35b286.png)