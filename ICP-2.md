### NAME: Hima Bindu Vatsavayi

### Class ID: 36

### TASK 1:

### AIM:
Write a Map Reduce program to perform Merge Sort Algorithm.

### Tools and technologies:
* Intellij IDE
* Scala

### Procedure:
Merge sort algorithm follows divide and conquer type of mechanism. Firstly, it divides the given input array into two halves,calls itself for the two halves and then merges the two halves which are already sorted. In the code, the merge() function is used to merge both the halves.The merge (arr, l, m, r) is key process that assumes that arr[l..m] and arr[m+1..r] are sorted and merges the two sorted sub-arrays into one.

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP2/Documentation/ICP2_mergesort.JPG)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP2/Documentation/ICP2_mergesort1.JPG)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP2/Documentation/ICP2_mergesort2.JPG)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP2/Documentation/ICP2_mergesort3.JPG)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP2/Documentation/ICP2_mergesort4.JPG)

### Output:

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP2/Documentation/ICP2_mergesortoutput.JPG)

### TASK 2:

### AIM:
Write a program to perform the Breadth First Search (BFS) Algorithm.

### Procedure:
In this a graph is given in the form of lists. When the nodes are marked as visited, there is no need the nodes which are already marked as visited.We define a function BFS is defined with several parameters - starting vertex as well as the entire graph. BFS0 is defined with elements of each list as well a visited list containing the vertices that are already visited. FilterNot() function is used to unfilter all the visited nodes. If the adjacent space is empty, it assumes that to be a node which is already visited.

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP2/Documentation/ICP2_BFS_code.JPG)

### Output:

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP2/Documentation/ICP2_BFS_output.JPG)

### TASK 3:

### AIM:
Write a program to perform Depth First Search (DFS) Algorithm.

### Procedure:
A function DFS is defined with several parameters - starting vertex as well as the entire graph.
DFS0 is defined with elements of each list as well a visited list containing the vertices that are already visited.
Result varies depending upon the starting vertex. For this program I gave the vertex '2' as starting vertex.

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP2/Documentation/ICP2_DFS_code.JPG)

### Output:

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP2/Documentation/ICP2_DFS_output.JPG)