### Name: Hima Bindu Vatsavayi

### Class ID: 36

### Introduction

This report is about the Apache Spark using Scala as a programming language to perform tasks and queries by parsing data into spark context.

### AIM: 

The main goal is to create exposure on the Spark inbuilt libraries like SparkSession, Dataframe, Sparkstreaming and Graphframe on different data sets using scala and performing queries.

By using the above concepts, below are the tasks performed.

•To perform Implement MapReduce algorithm for finding Facebook common friends problem and run the MapReduce job on Apache Spark.

•To perform the queries on datasets by creating Spark Dataframe.

•To perform Word-Count on Twitter Streaming Data using Spark.

•To perform Page Rank on the given dataset by using Spark Graphx.

### Tools and technologies used: Intellij IDEA with scala plugin.

1. To implement MapReduce algorithm for finding Facebook common friends problem.

Here  the mapper and the reducer phases are used. The main task of the mapper phase to generate the key value pairs for each line for the input provided.Here the slice method is used,based on which mapping happens.Now the generated key value pairs will be passed to the reducer phase.

The main task of the reducer phase is to group or aggregate the data based on the key values. Here i have also used the accumulator which is used to intersect the data and find the mutual friends. This reducer phase will  give the output the aggregated friends list that is the mutual friends list as shown below output screenshots.

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/LAB%202/Documentation/1-code.PNG)

INPUT:

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/LAB%202/Documentation/1-input.PNG)

OUTPUTS:

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/LAB%202/Documentation/1-output1.PNG)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/LAB%202/Documentation/1-output2.PNG)

2. To create a spark DataFrame using one of the given datasets, then to perform 10 intuitive questions,5 in RDD's.

(i) To create a spark dataset using one of dataset and to use all different StructType

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/LAB%202/Documentation/2-code1.PNG)

(ii) To perform any 10 questions on dataset, implement any 5 queries in Spark RDD's and Spark Dataframes

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/LAB%202/Documentation/2-code2.PNG)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/LAB%202/Documentation/2-code3.PNG)

* RDD

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/LAB%202/Documentation/2-code4.PNG)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/LAB%202/Documentation/2-code5.PNG)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/LAB%202/Documentation/2-code6.PNG)

OUTPUT:

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/LAB%202/Documentation/2-output2.PNG)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/LAB%202/Documentation/2-output3.PNG)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/LAB%202/Documentation/2-output4.PNG)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/LAB%202/Documentation/2-output5.PNG)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/LAB%202/Documentation/2-output6.PNG)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/LAB%202/Documentation/2-output7.PNG)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/LAB%202/Documentation/2-output8.PNG)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/LAB%202/Documentation/2-output9.PNG)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/LAB%202/Documentation/2-output10.PNG)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/LAB%202/Documentation/2-output11.PNG)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/LAB%202/Documentation/2-output12.PNG)

3. Spark Streaming - Perform Word-Count on Twitter Streaming Data using Spark

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/LAB%202/Documentation/3-code1.PNG)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/LAB%202/Documentation/3-code2.PNG)

OUTPUT:

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/LAB%202/Documentation/3-output1.PNG)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/LAB%202/Documentation/3-output2.PNG)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/LAB%202/Documentation/3-output3.PNG)

### References:

[http://ampcamp.berkeley.edu/6/exercises/graph-analytics-with-graphx.html](http://ampcamp.berkeley.edu/6/exercises/graph-analytics-with-graphx.html)

[https://medium.com/@harinilabs/day-6-realtime-tweets-analysis-using-spark-streaming-with-scala-10a9937aae57](https://medium.com/@harinilabs/day-6-realtime-tweets-analysis-using-spark-streaming-with-scala-10a9937aae57)



