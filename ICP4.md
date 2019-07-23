### NAME: Hima Bindu Vatsavayi

### CLASS ID: 36

### AIM: 

1.Spark Streaming using Log File Generator.
2.Spark Streamingfor TCP Socket: Write a spark word count program of Spark Streaming received from a data server listening on a TCP socket.

### Tools and technologies used:   Pycharm IDE(i.e., Pyspark), Netcat

### Explaination:

TASK 1:

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP4/documentation/files_code.JPG)

In 'file.py', i have the code for generating the dynamic log files from 'lorem.txt.txt'. Here i have mentioned the count of the log files to be 30.So the whole text from lorem.txt.txt is divided or split into 30 log text files. The writefile() function is used to write into a log file from 'lorem.txt.txt' file.Each new log file will be generated for every five seconds.

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP4/documentation/logfilesstreaming_code.JPG)

Input is "lorem.txt.txt"

Output: 

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP4/documentation/Logfilesoutput.png)

streaming data, Word count is displayed

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP4/documentation/streamingoutput.png)

### TASK 2:

Here netcat is used for live streaming of input text. We can know if it is running properly by giving the command 'nc' in the command prompt. Then the port number have to be specified for running the code. The command for running is ' ns -l -p 5000 '. Here 5000 is the port number.

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP4/documentation/networkwordcount_code.JPG)

Input:

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP4/documentation/streaminginput.PNG)

Output:

spark streaming displayed the Word count for the input given in command prompt

![](https://github.com/himabindu08/Spark-Big-Data/blob/master/ICP4/documentation/networkcountoutput.PNG)

Limitations:

Faced few System errors and after changing the loop in file.scala able to generate the log files and able to get the streaming data











