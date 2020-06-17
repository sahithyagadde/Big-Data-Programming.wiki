# Big Data Programming 
# ICP 3

## In Class Exercise

Create a Map-Reduce Program to perform the task of matrix multiplication in IntelliJ

## Configurations

I have installed IntelliJ in the Cloudera and opened the application using the command './idea.sh' and then I have created a Maven Project. Then I have updated the pom.xml file in the project which I have created with the required dependencies and downloaded them. 

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-3/Documentation/Screen%20Shot%202020-06-16%20at%205.21.46%20PM.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-3/Documentation/Screen%20Shot%202020-06-16%20at%205.22.09%20PM.png)

Then I have created a class with the name matrixmultiplication and entered my code. After that I have run the code in order to check if there are any errors and then in order to extract a JAR file of the project first go to file> project structure> artifact and then click on plus symbol which is on the top, then select JAR and select the specific main class name for which you want to create a JAR file and then click OK. After that Build> Build Artifact and then build the JAR file. The jar file will be saved in a particular location within the folder IdeaProject created by the IntelliJ Application.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-3/Documentation/Screen%20Shot%202020-06-16%20at%205.22.35%20PM.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-3/Documentation/Screen%20Shot%202020-06-16%20at%205.23.07%20PM.png)

### Code:

In the mapper class the input which we have given is divided into key value pairs and in the reducer class we have created two temporary arrays in which the  M matrix and N Matrix elements are stored and the multiplication is being performed on these elements and the corresponding matrix multiplication output is stored in a respective output file in the form of key value pairs where key contains the location of the element in matrix and value contains the product of two matrices .

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-3/Documentation/Screen%20Shot%202020-06-16%20at%204.32.27%20PM.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-3/Documentation/Screen%20Shot%202020-06-16%20at%204.32.52%20PM.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-3/Documentation/Screen%20Shot%202020-06-16%20at%204.33.13%20PM.png)

### Output:

This is the input file which contains two matrices M and N.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-3/Documentation/Screen%20Shot%202020-06-16%20at%206.48.51%20PM.png)

Using the command Hadoop jar jar filename input file output file we will execute the code which is present in the Jar file which considers input from the input file and stores the corresponding output in output file.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-3/Documentation/Screen%20Shot%202020-06-16%20at%204.41.22%20PM.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-3/Documentation/Screen%20Shot%202020-06-16%20at%204.41.41%20PM.png)

This is the resulting output in Terminal which is obtained by using the command hadoop fs -cat outputfilename.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-3/Documentation/Screen%20Shot%202020-06-16%20at%204.41.54%20PM.png)

This is the resulting output in Hadoop User Interface

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-3/Documentation/Screen%20Shot%202020-06-16%20at%204.49.55%20PM.png)



