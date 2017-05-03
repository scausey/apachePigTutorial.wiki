### Installing Apache Pig

### Start the Grunt interactive shell.

    $ pig -x local
    17/05/02 22:06:24 INFO pig.ExecTypeProvider: Trying ExecType : LOCAL
    17/05/02 22:06:24 INFO pig.ExecTypeProvider: Picked LOCAL as the ExecType
    2017-05-02 22:06:24,980 [main] INFO  org.apache.pig.Main - Apache Pig version 0.16.0 (r1746530) compiled Jun 
    01 2016, 23:09:59
    2017-05-02 22:06:24,980 [main] INFO  org.apache.pig.Main - Logging error messages to: 
    /home/scausey/pig_1493777184978.log
    2017-05-02 22:06:24,997 [main] INFO  org.apache.pig.impl.util.Utils - Default bootup file 
    /home/scausey/.pigbootup not found
    2017-05-02 22:06:25,173 [main] INFO  org.apache.pig.backend.hadoop.executionengine.HExecutionEngine - 
    Connecting to hadoop file system at: file:///
    2017-05-02 22:06:25,212 [main] INFO  org.apache.pig.PigServer - Pig Script ID for the session: 
    2017-05-02 22:06:25,212 [main] WARN  org.apache.pig.PigServer - ATS is disabled since yarn.timeline-
    service.enabled set to false
    grunt> 

### Load the Data

Pick your favorite provided dataset. Us, we like the movies_data set, so we're going to use that one. If you choose to use a different, just replace movies_data.csv with your chosen dataset. 

    grunt> movies = LOAD '~/movies_data.csv' USING PigStorage(',') AS (id,name,year,rating,duration);

PigStorage(',') is a built-in function. It is used to parse text data with an arbitrary delimiter, in this case a comma. 

Now let's check out our data using the DUMP command. DUMP is similar to print in other programming languages. 