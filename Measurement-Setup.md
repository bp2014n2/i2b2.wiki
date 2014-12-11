### Measurement environment

Each measurement is performed in a virtual Ubuntu machine running on the BP workstations.
Make sure that there are no applications running in background (e.g. Chrome or other disk writing software).

VM settings:
- Ubuntu 14.04
- 2 Cores
- 4 GB RAM
- 128 GB HDD

**A running image named "StandardizedUbuntuSystem" is available on the S3 in the eha-hpcc bucket.**

### Measurement process

The following code line performs a single measurement, sums all seperate execution times and prints the overall execution time for a specific level.

Use get_times.sh from masterbranch to measure the query times of sql files.
~~~
Usage: (Example)
sudo sh get_times.sh level1.sql
~~~

Perform this measurement 10 times for each level and use the average value for comparisons.