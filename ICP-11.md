# Apache Spark Streaming

## In Class Exercise

### 1. Spark Streaming using log file generator. 

**Code:**

First, run file.py file. This program will create log files in the specified location. Here it creates 30 log files one after the other with a time interval of 5 seconds and the content from the file lorem.txt is stored in these log files. 

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-11/Documentation/Screen%20Shot%202020-07-16%20at%2011.35.48%20AM.png)

Then, simultaneously run streaming.py file. This program will perform word count on the log file created.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-11/Documentation/Screen%20Shot%202020-07-16%20at%2011.35.59%20AM.png)

**Output:**

The following is the screenshot of the log files being created.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-11/Documentation/Screen%20Shot%202020-07-16%20at%2011.39.01%20AM.png)

This is the screenshot of the word count in a log file which has been created.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-11/Documentation/Screen%20Shot%202020-07-16%20at%2011.03.22%20AM.png)

### 2. Spark word count program of Spark Streaming received from a data server listening on a TCP socket.

**Code:**

Here, first we are creating streaming context with 2 threads, batch interval 5. A dstream is created which connects to hostname:port number. Here, lines are divided into words and then word count is performed in each batch and the corresponding output is printed in the terminal. First we will execute the python file wordcount.py and then simultaneously in the command prompt we should run the command "nc -l -p port number" and then we need to give input. Now the word count will be performed on the input which we enter and the corresponding output will be displayed.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-11/Documentation/Screen%20Shot%202020-07-16%20at%2011.35.54%20AM.png)

**Output:**

This is the screenshot of the command prompt where we will connect to the port 6000 and give input.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-11/Documentation/Screen%20Shot%202020-07-16%20at%2011.34.55%20AM.png)

These are the screenshots of the output which contains the word count of the input which we enter manually.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-11/Documentation/Screen%20Shot%202020-07-16%20at%2011.32.03%20AM.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-11/Documentation/Screen%20Shot%202020-07-16%20at%2011.31.49%20AM.png)

### Bonus:

### 3. Spark Streaming for Character Frequency using TCP Socket.

**Code:**

Here, first we are creating streaming context with 2 threads, batch interval 5. A dstream is created which connects to hostname:port number. Then it divides each line into a set of words and then calculates the word length of each word in each batch and the corresponding output is printed in the terminal. First we will execute the python file characterfreq.py and simultaneously in the command prompt we should run the command "nc -l -p port number". Then we need to give input. 

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-11/Documentation/Screen%20Shot%202020-07-16%20at%2011.35.44%20AM.png)

**Output:**

This is the screenshot of the command prompt where we will connect to the port 6000 and give input.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-11/Documentation/Screen%20Shot%202020-07-16%20at%2011.34.47%20AM.png)

This the screenshots of the output which contains the character frequency of the input which we enter manually.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-11/Documentation/Screen%20Shot%202020-07-16%20at%2011.34.30%20AM.png)
