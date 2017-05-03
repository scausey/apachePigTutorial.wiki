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

    grunt> movies = LOAD 'movies_data.csv' USING PigStorage(',') AS (id,name,year,rating,duration);

PigStorage(',') is a built-in function. It is used to parse text data with an arbitrary delimiter, in this case, a comma. 

Now let's check out our data using the DUMP command. DUMP is similar to print in other programming languages. 

    grunt> DUMP movies;
    
    HadoopVersion	PigVersion	UserId	StartedAt	FinishedAt	Features
    1.0.4	0.16.0	scausey	2017-05-02 22:17:47	2017-05-02 22:17:51	UNKNOWN

    Success!

    Job Stats (time in seconds):
    JobId	Maps	Reduces	MaxMapTime	MinMapTime	AvgMapTime	MedianMapTime	MaxReduceTime	
    MinReduceTimAvgReduceTime	MedianReducetime	Alias	Feature	Outputs
    job_local_0003	1	0	n/a	n/a	n/a	n/a	0	0	0	0	movies	
    MAP_ONLY	file:/tmp/temp-390076711/tmp-193006888,

    Input(s):
    Successfully read 27445 records from: "file:///home/scausey/movies_data.csv"

    Output(s):
    Successfully stored 27445 records in: "file:/tmp/temp-390076711/tmp-193006888"

...and after a few more lines it begins printing the movie data!

    (1,The Nightmare Before Christmas,1993,3.9,4568)
    (2,The Mummy,1932,3.5,4388)
    (3,Orphans of the Storm,1921,3.2,9062)
    (4,The Object of Beauty,1991,2.8,6150)
    (5,Night Tide,1963,2.8,5126)
    (6,One Magic Christmas,1985,3.8,5333)
    (7,Muriel's Wedding,1994,3.5,6323)
    (8,Mother's Boys,1994,3.4,5733)
    (9,Nosferatu: Original Version,1929,3.5,5651)

### Getting Rid of Duplicates

    grunt> movies = DISTINCT movies;

### Filtering the Data

Let's try finding the longest movie that a rating of 4. First filter the movies by rating, getting the movies with a rating greater than four.

    grunt> moviesFour = FILTER movies BY (float)rating>=4.0;

Then we order the movies by duration from longest to shortest

    grunt> longest_movies = ORDER moviesFour BY duration DESC;

After, get the first value.

    long_movies = LIMIT longest_movies 1;

Next dump that data and (hopefully) get this as output:

    (2505,Rang De Basanti,2006,4.1,9999)

### Group Data then Aggregate It (Sound familiar?)

List the ratings and the number of movies for each rating.

    grouped_by_rating = group movies by rating;

The `group` keyword rearranges movies with the same ratings to be next to each other.

    grunt> count_by_rating = FOREACH grouped_by_rating GENERATE  group, COUNT(movies);

Which results in this output where the first number is rating and the second is the number of movies with that rating.

    (1.8,9)
    (1.9,13)
    (2.0,10)
    (2.1,41)
    (2.2,35)
    (2.3,59)
    (2.4,67)
    (2.5,107)
    (2.6,103)
    (2.7,162)
    (2.8,207)
    (2.9,258)
    (3.0,328)
    (3.1,392)
    (3.2,412)
    (3.3,484)
    (3.4,482)
    (3.5,536)
    (3.6,620)
    (3.7,674)
    (3.8,573)
    (3.9,511)
    (4.0,360)
    (4.1,208)
    (4.2,166)
    (4.3,68)
    (4.4,13)
    (4.5,10)
    (,20537)