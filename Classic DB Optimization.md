### Test machines

| citeria | machine 1             | machine 2             |
|---------|-----------------------|-----------------------|
| OS      | Mac OS 10.10          | Ubuntu 14.04 (64 bit) | 
| CPU     | 2,8 GHz Intel Core i7 | 3,2 GHz Intel Core i5 |
| RAM     | 16 GB 1600 MHz DDR3   | 4 GB DDR3             |
| DISK    | SSD                   | SATA HDD              |

### Results

| Query & machine -| machine 1             | machine 2             |
|------------------|-----------------------|-----------------------|
| Level 1 (Mac)    | | | 
| Level 1 (Ubuntu) | | |
| Level 2 (Mac)    | | |
| Level 2 (Ubuntu) | | |
| Level 3 (Mac)    | | |
| Level 3 (Ubuntu) | | |

#####Query 1
- 72.1 sec
- 64.6 sec

#####Query 2
- 71.8 sec
- 76.9 sec

###Updating postgresql.conf

| Value              | Default | Adjusted |
|:-------------------|:-------:|:--------:|
|shared_buffers      | 128MB   | 2GB      |
|temp_buffers        | unset   | 32MB     |
|work_mem            | unset   | 2GB      |
|maintenance_work_mem| unset   | 16MB     |
|max_stack_depth     | unset   | 7680kB   |
|fsync               | on      | off      |
|synchronous_commit  | on      | off      |
|full_page_writes    | on      | off      |

#####Query 1
- 55.0 sec
- 50.3 secs

#####Query 2
- 68.2 sec
- 68.0 sec


###Updating postgresql.conf

| Value              | Default | Adjusted |
|:-------------------|:-------:|:--------:|
|shared_buffers      | 128MB   | 8GB      |
|work_mem            | unset   | 8GB      |

#####Query 1
- 54.9 sec

#####Query 2
- 55.0 sec
- 63.9 sec

