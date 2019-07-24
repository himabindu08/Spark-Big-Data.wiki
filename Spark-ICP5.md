### NAME: HIMA BINDU VATSAVAYI

### STUDENT ID: 36

### AIM:

TASK 1:

1.Import the dataset as a csv file and create data framesdirectly on importthan create graph out of the data frame created.
2.Concatenate chunks into list & convert to DataFrame
3.Remove duplicates
4.Name Columns
5.Output DataFrame
6.Create vertices
7.Show some vertices
8.Show some edges
9.Vertex in-Degree
10.Vertex out-Degree
11.Apply the motif findings.

BONUS:
1.Vertex degree
2.what are the most common destinations in the dataset from location to location.
3.what is the station with the highest ratio of in degrees but fewest out degrees. As in, what station acts as almost a pure trip sink. A station where trips end at but rarely start from.
4.Save graphs generated to a file.

### Tools and technologies used: Intellij IDEA

### Code and output:

1. Import the dataset as a csv file and create data frames directly on import then create graph out of the data frame created.

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP5/Documentation/importcode.PNG)

First we are downloading the given datasets stations.csv and trips.csv and saved them on my local. Then i have loaded it and then created the data frame.

Schema:

https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP5/Documentation/schemacode.PNG

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP5/Documentation/1.PNG)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP5/Documentation/2.PNG)

2. Concatenate chunks into list & convert to DataFrame

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP5/Documentation/concatcode.PNG)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP5/Documentation/concatoutput.jpg)

Concatenation operation is performed on two columns named - lat,long from the dataframe named 'Stations').

3. Remove duplicates

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP5/Documentation/removeduplicatescode.PNG)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP5/Documentation/3.PNG)

For removing the duplicates the function called "distinct()" is used. 

4. Name Columns

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP5/Documentation/renamingcolumnscode.PNG)

In this, the name of columns in stations table from "Start Station" to "src" and "End Station" to "dst" have been changed.

5. Output DataFrame

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP5/Documentation/outputdataframe.PNG)

It can also create graphs from the edges and vertices. Then output dataframe is created. 

6. Create vertices

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP5/Documentation/create.PNG)

7. Show some  vertices
The vertices can be displayed using the show() function as shown below.

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP5/Documentation/createvertices.PNG) 

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP5/Documentation/4.PNG)

8. Show some edges

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP5/Documentation/createedges.PNG)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP5/Documentation/5.PNG)

9. Vertex in-Degree

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP5/Documentation/vertex%20in-degree.PNG)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP5/Documentation/6.PNG)

The Vertex in-Degree refers to the total number of arcs directed towards the vertex.

10. Vertex out-Degree

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP5/Documentation/vertex%20out-degree.PNG)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP5/Documentation/7.PNG)

The Vertex out-Degree refers to the total number of arcs directed away from the vertex.

11.  Apply the motif findings.

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP5/Documentation/motif.PNG)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP5/Documentation/8.PNG)

The motif findings is a search for structural pattern in a graph.

### BONUS:

1. Vertex degree

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP5/Documentation/bonus-vertex.PNG)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP5/Documentation/9.PNG)

The combination of in-degree and out-degree(degree) of the each and every vertex.

2. what are the most common destinations in the dataset from location to location.

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP5/Documentation/bonus2.PNG)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP5/Documentation/11.PNG)

3. what is the station with the highest ratio of in degrees but fewest out degrees. As in, what station acts as almost a pure trip sink. A station where trips end at but rarely start from.

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP5/Documentation/bonus3.PNG)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP5/Documentation/12.PNG)

4. Save graphs generated to a file.

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP5/Documentation/bonus4.PNG)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP5/Documentation/bonus4out1.png)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP5/Documentation/bonus4out2.png)




