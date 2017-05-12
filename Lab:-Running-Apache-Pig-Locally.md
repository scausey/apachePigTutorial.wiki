## Mini-lab: Running Apache Pig Locally

## Setting Up the Environment

First, open Terminal then ssh into hadoop01, replacing username with your username.
 
    ssh <username>@hadoop01.dyndns.org

Next, we need to route a path to the Apache Pig files in my account. In your account, we need to route a path to the Apache Pig. Open the bashrc file in the text editor:

    emacs -nw .bashrc

Then, add the following lines to the end of it.

    export PATH=$PATH:/home/scausey/pig-0.16.0/bin
    export PIG_HOME=/home/scausey/pig-0.16.0
    export PIG_CLASSPATH=$HADOOP_HOME/conf

    JAVA_HOME=/usr/lib/jvm/default-java
    export JAVA_HOME

Save and exit emacs. Now let's execute the contents of the bashrc file using the source command:

    source  .bashrc

Verify that you can use Pig:

    pig -version

Output:

    Apache Pig version 0.16.0 (r1746530) 
    compiled Jun 01 2016, 23:09:59

## Get a Copy of the Test Data

Let's get our test data next. Copy movies_data.csv from /scausey into your folder:

    cp ../scausey/movies_data.csv ~/

Make sure you have the data with the `ls` command -- we're going to need it for the next part.

## Running Pig

Let's try running some function on the data. Let's start Pig's interactive shell, Grunt:

    pig -x local

Output:

    17/05/03 20:14:40 INFO pig.ExecTypeProvider: Trying ExecType : LOCAL
    17/05/03 20:14:40 INFO pig.ExecTypeProvider: Picked LOCAL as the ExecType
    2017-05-03 20:14:40,914 [main] INFO  org.apache.pig.Main - Apache Pig version 0.16.0 (r1746530) compiled Jun 01 
    2016, 23:09:59
    2017-05-03 20:14:40,914 [main] INFO  org.apache.pig.Main - Logging error messages to: 
    /home/scausey/pig_1493856880913.log
    2017-05-03 20:14:40,930 [main] INFO  org.apache.pig.impl.util.Utils - Default bootup file /home/scausey/.pigbootup 
    not found
    2017-05-03 20:14:41,107 [main] INFO  org.apache.pig.backend.hadoop.executionengine.HExecutionEngine - Connecting 
    to hadoop file system at: file:///
    2017-05-03 20:14:41,142 [main] INFO  org.apache.pig.PigServer - Pig Script ID for the session: 
    2017-05-03 20:14:41,142 [main] WARN  org.apache.pig.PigServer - ATS is disabled since yarn.timeline-
    service.enabled set to false
    grunt> 

Pig scripts can be run locally or on Hadoop MapReduce. For sake of simplicity, we have not installed Hadoop, and this tutorial will be run locally. However, local mode will build a simulated MapReduce job running off of a local file on disk. In theory, this is equivalent to MapReduce even though it's not a "real" MapReduce job, and you shouldn't be able to tell the difference from a user perspective. Also, local mode is great for development. 

## Data Model Types

No need to enter anything into Grunt just yet. Here are examples of three of the data types we discussed in our presentation. 

Tuples are just like a row in a table and fields are separated by commas.

    (49539,'The Magic Crystal',2013,3.7,4561)

Bags are an unordered collection of tuples:
    
    { (49382, 'Final Offer'), (49385, 'Delete') }

Maps are <key,value> pairs. Key and value are joined together using #. Below is a map that has two keys (name and year) that have values "The Magic Crystal" and 2013. 

    ['name'#'The Magic Crystal', 'year'#2013]

Now let's check out Grunt.

## Load the Data

Load the data:

    grunt> movies = LOAD 'movies_data.csv' USING PigStorage(',') AS (id,name,year,rating,duration);

PigStorage() is a built-in function. It is used to parse text data and takes an arbitrary delimiter. In our case our delimiter is a comma. 

Now let's check out our data using the DUMP command. DUMP is similar to print. 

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

...and after a few more lines it begins printing the movie data set!

    (1,The Nightmare Before Christmas,1993,3.9,4568)
    (2,The Mummy,1932,3.5,4388)
    (3,Orphans of the Storm,1921,3.2,9062)
    (4,The Object of Beauty,1991,2.8,6150)
    (5,Night Tide,1963,2.8,5126)
    (6,One Magic Christmas,1985,3.8,5333)
    (7,Muriel's Wedding,1994,3.5,6323)
    (8,Mother's Boys,1994,3.4,5733)
    (9,Nosferatu: Original Version,1929,3.5,5651)

## Filtering Functions

Let's look at two filtering functions, FILTER and DISTINCT. Feel free to call `DUMP variableName` to see the results of each filter function!

FILTER is used to remove unwanted rows from a relation. Let's try getting movies with a rating greater than 4:

    grunt> movies_rating_four = FILTER movies BY (float)rating>=4.0;

Let's use FILTER some more. Try filtering movies released between 1950 and 1960:

    grunt> movies_between_50_60 = FILTER movies by year>1950 and year<1960;

Or filter movies that start with an A:

    grunt> movies_starting_with_A = FILTER movies by name matches 'A.*';

Or movies that have a duration greater than 2 hours:

    grunt> movies_duration_2_hrs = FILTER movies by duration > 7200;

DISTINCT is used to remove duplicate rows from a relation:

    grunt> movies = DISTINCT movies;

### Debugging

Both the DESCRIBE and ILLUSTRATE commands are useful for debugging. DESCRIBE is used to view the schema of a relation/alias. 

    grunt> DESCRIBE movies;

ILLUSTRATE outputs the step-by-step execution of a series of statements.

    grunt> ILLUSTRATE movies_duration_2_hrs;    

The output:

    --------------------------------------------------------------------------------------------------------------
    --------------------------
    | movies     | id:bytearray     | name:bytearray                  | year:bytearray     | rating:bytearray     
    | duration:bytearray     | 
    --------------------------------------------------------------------------------------------------------------
    --------------------------
    |            | 206              | The Thief of Bagdad             | 1924               | 3.3                  
    | 8921                   | 
    |            | 444              | The Brother from Another Planet | 1984               | 3.2                  
    | 6567                   | 
    --------------------------------------------------------------------------------------------------------------
    --------------------------
    --------------------------------------------------------------------------------------------------------------
    -----------------------------
    | movies_duration_2_hrs     | id:bytearray     | name:bytearray      | year:bytearray     | rating:bytearray     
    | duration:bytearray     | 
    --------------------------------------------------------------------------------------------------------------
    -----------------------------
    |                           | 206              | The Thief of Bagdad | 1924               | 3.3                  
    | 8921                   | 
    --------------------------------------------------------------------------------------------------------------
    -----------------------------

Note how before we filter for movies with a duration greater than 7000 seconds, "The Brother From Another Planet" is included. After we filter, it is no longer included. 

## FOREACH

FOREACH gives a simple way to apply transformations based on columns. Movie durations are in seconds right now but let's try listing the movie names and durations in minutes:

    grunt> movie_duration = FOREACH movies GENERATE name, (double)(duration/60);

This generates a new alias that has the list of movies and it's duration in minutes. Check the results using the DUMP command.

## LIMIT

If you only want a limited number of results from a relation, use the LIMIT keyword:

    grunt> top_10_movies = LIMIT movies 10;
    grunt> DUMP top_10_movies;

## Grouping and Joining the Data

Let's try grouping the movies by rating, and then aggregating them by count (like when we used MapReduce to get word count of books!).

List the ratings and the number of movies for each rating:

    grouped_by_rating = GROUP movies BY rating;

The `group` keyword rearranges movies with the same ratings to be next to each other.

    grunt> count_by_rating = FOREACH grouped_by_rating GENERATE  group, COUNT(movies);

GENERATE makes the group (in this case the ratings) a new variable of the table count_by_rating. COUNT() counts the number of movies in each group using the FOREACH loop. When you dump count_by_rating, it should result in this output:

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

Can you find the longest movie that has a rating of less than 2 and dump just that row? Hint: use 
