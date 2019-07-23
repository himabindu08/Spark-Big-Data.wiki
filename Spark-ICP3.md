### NAME: Hima Bindu Vatsavayi

### CLASS ID: 36

### AIM: 
TASK 1:

1.Import the dataset and create data framesdirectly on import. 
2.Save data to file.
3.Check for Duplicate records in the dataset.
4.Apply Union operation on the dataset and order the output by CountryName alphabetically. 
5.Use Groupby Query based on treatment.

TASK 2:

1.Apply the basic queries related to Joins and aggregate functions.
2.Write a query to fetch 13th Row in the dataset. 

BONUS:

1.Write a parseLinemethod to split the comma-delimited row and create a Data frame
2.Show difference between SQLcontext and HiveContext using data frames.Create hive table import the dataset to hive table and import the data as data frames.

### Tools and technologies used:
IntelliJ with scala plugin to execute the SQL Context Queries.

### TASK 1:

1.Import the dataset and create data frames directly on import.

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP3/Documentation/importcode.JPG)

Firstly considered the given dataset then created the data frame. 

2. Saving the data to the file.

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP3/Documentation/savingdata.JPG)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP3/Documentation/savedataoutput.JPG)

3. Check for Duplicate records in the dataset.

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP3/Documentation/duplicaterecords_code.JPG)

Since there are no duplicates in the dataset, no output is shown.

4. Apply Union operation on the dataset and order the output by CountryName alphabetically. 

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP3/Documentation/1.PNG)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP3/Documentation/2.PNG)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP3/Documentation/3.PNG)

Here, the column '13' is chosen. Initially, the entire table is selected and the condition 'C13 is YES' and 'C13 is NO' are checked which is then ordered by the countryname.

orberby CountryName output:

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP3/Documentation/4.PNG)

5. Use Groupby Query based on treatment.

Here C7 column is considered as the treatment in the query. Initially C7 is selected from the table with the count and then the group by is performed based on the treatment. 

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP3/Documentation/5.PNG)

### TASK 2:

1. Apply the basic queries related to Joins and aggregate functions.

For two dataframes , join query is peformed. Here survey1 is a dataframe which has "timestamp,age,gender...etc", and survey2 is another dataframe which has "timestamp,leave,coworkers etc...".Create or replace the dataframe and perform join operation on both replaced dataframes- data and info.

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP3/Documentation/9.PNG)

The output for inner join is as follows: 

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP3/Documentation/10.PNG)
 

Aggregate functions: Max and Avg of age column

Output: Max age

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP3/Documentation/7.PNG)

Output: Avg of max age

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP3/Documentation/8.PNG)

2. Write a query to fetch 13th Row in the dataset.

".last" will consider to display the last row of the first 13 records in the dataset.

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP3/Documentation/13throw.JPG)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP3/Documentation/6.PNG)

### BONUS:

1. Write a parseLinemethod to split the comma-delimited row and create a Data frame

In parseLine method three columns of dataset are taken and passed as  comma-delimited.Then by using map transformation and parsing to "toDF" to display as dataframe.

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP3/Documentation/bonuscode.JPG)

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP3/Documentation/12.PNG)

2. Print schema

 ![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP3/Documentation/11.PNG)






