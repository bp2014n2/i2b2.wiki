### [Explanaition of settings](https://github.com/bp2014n2/i2b2/wiki/Postgres.conf-Settings-Explanaition)

## Test machines

| citeria | machine 1             | machine 2             |
|---------|-----------------------|-----------------------|
| OS      | Mac OS 10.10          | Ubuntu 14.04 (64 bit) | 
| CPU     | 2,8 GHz Intel Core i7 | 3,2 GHz Intel Core i5 |
| RAM     | 16 GB 1600 MHz DDR3   | 4 GB DDR3             |
| DISK    | SSD                   | SATA HDD              |

## 1. PostgreSQL 9.3 vs PostgreSQL 9.4

| Query & machine -| PostgreSQL 9.3 (no changes) | PostgreSQL 9.4 (no changes) |
|------------------|-----------------------------|-----------------------------|
| Level 1 (Ubuntu) | 115.4 / 107.6               | 97.6 / 97.0                 |
| Level 2 (Ubuntu) | 1453.7 / 1182.5             | 1531.7 / 1275.5             |
| Level 3 (Ubuntu) | 1394.9 / 1098.2             |                             |


Query Execution Plan 9.3 vs. 9.4 (Query 1): 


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


| Query & machine -| PostgreSQL 9.3 (no changes) | general config changes |
|------------------|-----------------------------|------------------------|
| Level 1 (Mac)    | 72.1 / 64.4                 | 55.0 / 50.3            | 
| Level 1 (Ubuntu) | 115.4 / 107.6               |                        |
| Level 2 (Mac)    | 71.8 / 76.9                 | 68.2 / 68.0            |
| Level 2 (Ubuntu) | 1453.7 / 1182.5             |                        |
| Level 3 (Mac)    | 176.3                       |                        |
| Level 3 (Ubuntu) |                             |                        |
| Diff Level 1     |                             |                        |
| Diff Level 2     |                             |                        |
| Diff Level 3     |                             |                        |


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
- 1.4s

#####Query 3
- 50.4 sec
