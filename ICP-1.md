# Big Data Programming

# Introduction:

•Cloudera,  provides a software platform for data engineering, data warehousing, machine learning and analytics that runs in the cloud or on premises.

# Installations:

The following are the screenshots of Cloudera Setup File and Oracle VirtualBox Manager where Cloudera Environment was setup. 

### Cloudera Setup File
![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-1/Screenshots/Screen%20Shot%202020-06-09%20at%202.48.50%20PM.png)

### Cloudera Environment Setup
![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-1/Screenshots/Screen%20Shot%202020-06-09%20at%202.54.44%20PM.png)

# In Class Exercise:

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-1/Screenshots/Screen%20Shot%202020-06-09%20at%205.11.28%20PM.png)

•So, here in order to load the dataset Shakespeare.txt into hdfs we have used the command Hadoop fs -put /home/cloudera/Dowloads/Shakespeare.txt and then in order to append the second dataset word_list.txt to the first dataset we have used the command Hadoop fs -appendToFile /home/cloudera/Downloads/word_list.txt Shakespeare.txt.

•In order to view the first and the last 5 lines of the merged dataset and store them in a file we have used the commands hadoop fs -cat shakespeare.txt | head -n 5 | hadoop fs -put - first5lines.txt and hadoop fs -cat shakespeare.txt | tail -n 5 | hadoop fs -put – last5lines.txt 

•And all the three datasets are of the form .txt, the following command appends all .txt files and then the appended data is stored in a HDFS file outputfinalfile.txt

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-1/Screenshots/Screen%20Shot%202020-06-09%20at%203.27.43%20PM.png)

# Output:

# Hadoop User Interface:

This is the screenshot of the dataset Shakespeare.txt to which word_list.txt has been appended.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-1/Screenshots/Screen%20Shot%202020-06-09%20at%203.36.32%20PM.png)

This is the screenshot of the file which contains the first 5 lines of the dataset in which both the datasets Shakespeare.txt and word_list.txt are merged.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-1/Screenshots/Screen%20Shot%202020-06-09%20at%203.36.59%20PM.png)

This is the screenshot of the file which contains the last 5 lines of the dataset in which both the datasets Shakespeare.txt and word_list.txt are merged.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-1/Screenshots/Screen%20Shot%202020-06-09%20at%203.37.18%20PM.png)

This is the screenshot of the file in which all the three datasets are merged.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-1/Screenshots/Screen%20Shot%202020-06-09%20at%203.38.57%20PM.png)






