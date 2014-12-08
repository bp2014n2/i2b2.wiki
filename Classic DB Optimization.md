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
|fsync               | on      | off      |
|synchronous_commit  | on      | off      |
|full_page_writes    | on      | off      |


| Query & machine -| PostgreSQL 9.4 RC1 (no changes) | general config changes |
|------------------|---------------------------------|------------------------|
| Level 1 (Ubuntu) | 115.4 / 107.6                   |                        |
| Level 2 (Ubuntu) | 1453.7 / 1182.5                 |                        |
| Level 3 (Ubuntu) | 1394.9 / 1098.2                 |                        |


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
