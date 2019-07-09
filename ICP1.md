### NAME: Hima Bindu Vatsavayi

### Class ID: 36

### TASK 1:

### AIM: 
To write a spark program using text data as input,with at least two spark transformations and two spark actions for word count program.

### Tools and technologies:
* Scala 
* Intellij IDE

### Procedure:

Firstly, the two spark transformations used are flatmap() and map()
* flatmap() can be used for one to many transformation 
* map() can only be used for one to one transformation

The two spark actions used are:
* foreach()- It does not return any value. It is used to store output list. 
* take()- returns an array of elements.

The input is given as a text file for the word count program. The numbers of times each word is repeated in a sentence is counted and the words along with count are seen in the output file.

### Input: 

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP1/Documentation/ICP1_in1.JPG)

### Output:

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP1/Documentation/ICP1_out1.JPG)

### TASK 2:

### AIM:
Write a spark program to perform Secondary Map Reduce.

### Procedure:
In the secondary sorting, the regular Map Reduce is being performed along with the partitioning and sorting of data. Splitting of the file is done with the regex character ','.Then the mapping is performed after splitting the data. Then the partitioning and sorting will be done using the two methods present in the code. Initially, grouping is done based on the composite key and then sorting will be performed.

### Input: 

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP1/Documentation/ICP1_in2.JPG)

### Outputs:

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP1/Documentation/ICp1_out2_1.JPG)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP1/Documentation/ICP1_out2_2.JPG)

### BONUS TASK:

### AIM:
Write a program to count the frequency of characters and implement it using the character count with Map Reduce algorithm.

### Procedure:
This is similar to the TASK 1, the only difference is that in the first part we split the data into words, but here the input data is split into individual characters with the flatmap condition as "".

### Input:

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP1/Documentation/ICP1_in1.JPG)

### Output:

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP1/Documentation/ICP_bonus_out.JPG)

