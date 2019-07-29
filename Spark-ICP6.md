### NAME: HIMA BINDU VATSAVAYI

### CLASS ID: 36

### AIM: 
TASK 1:
1.Import the dataset as a csv file and create data frames directly on import than create graph out of the data frame created.
2.Triangle Count
3.Find Shortest Paths w.r.t. Landmarks
4.Apply Page Rank algorithm on the dataset.
5.Save graphs generated to a file.

BONUS:
1.Apply Label Propagation Algorithm
2.Apply BFS algorithm

### Tools and technologies used: Intellij IDEA

### TASK 1:
1.Import the dataset as a csv file and create data frames directly on import than create graph out of the data frame created.

The datasets stations.csv and trips.csv are downloaded already and saved them on local. Then those datasets are loaded and data frame is created.

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP6/Documentation/importcode.png)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP6/Documentation/import1.png)

OUTPUT:

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP6/Documentation/3.PNG)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP6/Documentation/4.PNG)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP6/Documentation/2.PNG)

2.Triangle Count

Using the Triangle count algorithm, we can determine the number of triangles passing through each node in the graph. This can be done using a count variable and the pre-defined function 'trianglecount'.

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP6/Documentation/trianglecountcode.png)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP6/Documentation/5.PNG)

3. Find Shortest Paths w.r.t. Landmarks

This query displays the shortest distance for the given vertices.

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP6/Documentation/shortestpathcode.png)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP6/Documentation/6.PNG)

4. Apply Page Rank algorithm on the dataset.

Page Rank query displays the quality of the page/line/vertex among the network.

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP6/Documentation/pagerank.png)

For vertices:

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP6/Documentation/7.PNG)

For edges:

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP6/Documentation/8.PNG)

5. Save graphs generated to a file.

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP6/Documentation/savingfile.png)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP6/Documentation/saveoutput1.png)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP6/Documentation/saveoutput2.png)

BONUS:
1.Apply Label Propagation Algorithm

This query displays the label for community/cluster of nodes in a network.

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP6/Documentation/lpa.png)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP6/Documentation/13.PNG)

2. Apply BFS algorithm

Breadth First Search for a graph is similar to Breadth First Traversal of a tree. The only catch here is, unlike trees, graphs may contain cycles, so we may come to the same node again. To avoid processing a node more than once, we use a boolean visited array. For simplicity, it is assumed that all vertices are reachable from the starting vertex.

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP6/Documentation/bfs.png)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP6/Documentation/14.PNG)






