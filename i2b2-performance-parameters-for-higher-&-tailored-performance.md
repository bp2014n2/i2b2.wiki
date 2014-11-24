###c_total_num (table i2b2metadata.eva_meta)

used to estimate the size of the temporary table created by the panels and optimize order of creation
value for every ontology (e.g. for gender male ~500 000 provided we have 1 million patients)

 
##crc.properties
###single patient data object (PDO) paging properties

edu.harvard.i2b2.crc.pdo.paging.observation.size=7500
edu.harvard.i2b2.crc.pdo.paging.iteration=100
edu.harvard.i2b2.crc.pdo.paging.inputlist.minpercent=20
edu.harvard.i2b2.crc.pdo.paging.inputlist.minsize=1  
   Paging method can be SUBDIVIDE_INPUT_METHOD / AVERAGE_OBSERVATION_METHOD
edu.harvard.i2b2.crc.pdo.paging.method=SUBDIVIDE_INPUT_METHOD

###analysis plug-in & queue properties
edu.harvard.i2b2.crc.analysis.queue.medium.timeoutmills=3000
edu.harvard.i2b2.crc.analysis.queue.medium.maxjobcount=4
edu.harvard.i2b2.crc.analysis.queue.large.timeoutmills=43200000
edu.harvard.i2b2.crc.analysis.queue.large.maxjobcount=1
edu.harvard.i2b2.crc.analysis.queue.medium.jobcheck.timemills=60000
edu.harvard.i2b2.crc.analysis.queue.large.jobcheck.timemills=60000

###setfinder query - timeout properties
edu.harvard.i2b2.crc.jms.small.timeoutsec=180
edu.harvard.i2b2.crc.jms.medium.timeoutsec=14400
edu.harvard.i2b2.crc.jms.large.timeoutsec=43200
setfinder query - temp table properties

edu.harvard.i2b2.crc.setfinderquery.skiptemptable.maxconcept=40


