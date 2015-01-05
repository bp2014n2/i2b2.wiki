##Configuration

##Partitioning
The table we partitioned is `i2b2demodata.observation_fact`

|         | Standard | start_date       | concept_cd       |
| ------- | -------- | ---------------- | ---------------- |
| Level 1 |  141.550 | 184.479 (+30.3%) | 257.153 (+81.7%) |
| Level 2 | 1627.178 |  10.312 (-99.4%) |  54.636 (-96.6%) |
| Level 3 | 3378.083 |  45.965 (-98.6%) | 434.474 (-87.1%) |

##Clustering

|         | Standard | OF_IDX_ClusteredConcept |
| ------- | -------- | ----------------------- |
| Level 1 |  141.550 | 147.768  (+4.4%)        |
| Level 2 | 1627.178 | 136.505 (-91.6%)        |
| Level 3 | 3378.083 |  39.901 (-98.8%)        |

##PostgreSQL 9.4

|         | Standard | PostgreSQL 9.4    |
| ------- | -------- | ----------------- |
| Level 1 |  141.550 |  117.371 (-17.1%) |
| Level 2 | 1627.178 | 1214.269 (-25.4%) |
| Level 3 | 3378.083 | 2301.551 (-31.7%) |

##Total

|         | Standard | Configuration | Partitioning     | Clustering       | PostgreSQL 9.4    | Merged          |
| ------- | -------- | ------------- | ---------------- | ---------------- | ----------------- | --------------- |
| Level 1 |  141.550 |               | 184.479 (+30.3%) | 147.768  (+4.4%) |  117.371 (-17.1%) | 59.045 (-58.3%) |
| Level 2 | 1627.178 |               |  10.312 (-99.4%) | 136.505 (-91.6%) | 1214.269 (-25.4%) |  5.674 (-99.7%) |
| Level 3 | 3378.083 |               |  45.965 (-98.6%) |  39.901 (-98.8%) | 2301.551 (-31.7%) | 31.937 (-99.1%) |

***
#OLD

### [Explanaition of settings](https://github.com/bp2014n2/i2b2/wiki/Postgres.conf-Settings-Explanaition)

## 1. PostgreSQL 9.3 vs PostgreSQL 9.4

| Query & machine -| PostgreSQL 9.3 (no changes) | PostgreSQL 9.4 beta 3 (no changes) | PostgreSQL 9.4 RC1 (no changes) |
|------------------|-----------------------------|------------------------------------|-----------------|
| Level 1 (Ubuntu) | 115.4 / 107.6               | 97.6 / 97.0                        | 94.0 / 78.1     |
| Level 2 (Ubuntu) | 1453.7 / 1182.5             | 1531.7 / 1275.5                    | 13.8 / 6.6      |
| Level 3 (Ubuntu) | 1394.9 / 1098.2             | 3688.2 / 3195.2                    | 23.6 / 22.7     |



## 2. general config changes

| Value              | Default | Adjusted |
|--------------------|---------|----------|
|shared_buffers      | 128MB   | 2GB      |
|temp_buffers        | unset   | 32MB     |
|work_mem            | unset   | 2GB      |
|maintenance_work_mem| unset   | 16MB     |
|max_stack_depth     | unset   | 7680kB   |

* unset in PostgreSQL 9.4 RC1: fsync, synchronous_commit, full_page_writes


| Query & machine -| PostgreSQL 9.4 RC1 (no changes) | general config changes |
|------------------|---------------------------------|------------------------|
| Level 1 (Ubuntu) | 94.0 / 78.1                     |                        |
| Level 2 (Ubuntu) | 13.8 / 6.6                      |                        |
| Level 3 (Ubuntu) | 23.6 / 22.7                     |                        |


## 3. shared buffer

| Value              | Default | Adjusted |
|:-------------------|:-------:|:--------:|
|shared_buffers      | 128MB   | 8GB      |
|work_mem            | unset   | 8GB      |

#####Query 1
- 54.9 sec

#####Query 2
- 55.0 sec
- 63.9 sec


## 3. 4GB / Direct SQL

| Value              | Default | Adjusted |
|:-------------------|:-------:|:--------:|
|shared_buffers      | 128MB   | 4GB      |
|work_mem            | unset   | 4GB      |

#####Query 2
- 18.6

#####Query 3
- 74.5 sec

## 3. 4GB / Yearly Partitions

#####Query 2 ([modified](https://github.com/bp2014n2/i2b2/wiki/Modified-Level-2))
- 222.7s