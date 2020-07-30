# Big Data Programming

### Task 1:
Finding Facebook mutual friends using Spark through MapReduce implementation:

To find the total mutual friends number. In the mapper class, friends are split and grouped together based on the mutual pairs key value. Then in the reducer class, the grouped friends are aggregated into the mutual friends.

The output of reducer class is the list of mutual friends.

### Input:
![](https://github.com/bharaniy/BigDataProgramming/blob/master/Project-Exam%202/Documentation/input2.PNG)

### Output:
![](https://github.com/bharaniy/BigDataProgramming/blob/master/Project-Exam%202/Documentation/output2.PNG)

### Task 2

First we have added required library dependencies in the build.sbt file.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%207.13.51%20PM.png)

Then we have created a data frame and loading the dataset.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%207.14.06%20PM.png)

The following are the 12 SQL queries on data frames.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.16.55%20PM.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.17.03%20PM.png)

The following are the queries in Spark RDD's and Spark data frames.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.18.51%20PM.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.19.10%20PM.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.19.17%20PM.png)

These are the output screenshots of the schema of the three data frames.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.19.47%20PM.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.19.56%20PM.png)

This is the output for displaying the names of the winner along with the name of the country and the year in which they have won.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.20.03%20PM.png)

This is the output for displaying the number of teams qualified and the matches played by the country BRAZIL.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.20.16%20PM.png)

This is the output for displaying the cities that hosted highest world cup matches.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.20.24%20PM.png)

This is the output for displaying the teams with the most world cup final victories.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.20.32%20PM.png)

This is the output for displaying the Finalists in the year 1934

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.20.49%20PM.png)

This is the output for displaying the matches which are held by the coach CAUDRON Raoul (FRA)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.20.57%20PM.png)

This is the output for displaying the number of matches which are held in the san siro stadium in the year 1934.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.21.08%20PM.png)

This is the output for displaying the total number of matches which are held in Estadio Centenario stadium

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.21.15%20PM.png)

This is the output for displaying the country and the count of the number times world cup is hosted by each country.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.21.23%20PM.png)

This is the output for displaying the Stadium and the number of times world cup is hosted.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.21.34%20PM.png)

This is the output for displaying the name of the player where position= GK

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.21.41%20PM.png)

This is the output for displaying the Name of the home team, year and their stage by Years

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.21.49%20PM.png)

This is the output for displaying the Away Team Name and their stage by Years, stage and Away Team Name.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.21.55%20PM.png)

This is the screenshot of all the details of the countries with highest number of goals and displaying the details of the winner in the year 2006.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.22.06%20PM.png)

This is the output screenshot of displaying the details of the winner in the year 2006 using data frame.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.22.17%20PM.png)

This is the output for displaying the details of the winner in the year 2006 using Spark SQL.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.22.24%20PM.png)

This is the output screenshot of displaying the details when the winner is Italy in all the years using RDD.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.22.43%20PM.png)

This is the output screenshot of displaying the details when the winner is Italy in all the years using Data frame.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.22.51%20PM.png)

This is the output screenshot of displaying the details when the winner is Italy in all the years using Spark SQL.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.22.58%20PM.png)

This is the output for displaying details of the winner, year when the qualified teams count is greater than 16 using RDD.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.23.06%20PM.png)

This is the output for displaying details of the winner, year when the qualified teams count is greater than 16 using Data frame.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.23.13%20PM.png)

This is the output for displaying details of the winner, year when the qualified teams count is greater than 16 using Spark SQL.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.23.19%20PM.png)

This is the output for displaying the filtered output where the name of the country and the Fourth position is same using RDD and Data frames.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.23.26%20PM.png)

This is the output for displaying the filtered output where the name of the country and the Fourth position is same using Spark SQL.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.23.35%20PM.png)

Output for displaying the maximum matches played in the world cup using RDD.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.23.49%20PM.png)

Output for displaying the maximum matches played in the world cup using Data Frame.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.24.04%20PM.png)

Output for displaying the maximum matches played in the world cup using Spark SQL.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-2/Documentation/Screen%20Shot%202020-07-29%20at%209.24.04%20PM.png)

### Task 3:

Objective : Spark Streaming, to perform Word-Count on Twitter Streaming Data using Spark.
A project was created in Pycharm using Spark libraries. “tweepy” Packages was imported. Developer account of Twitter is required for the twitter stream.

The json.loads() method to find that “lang” key in the JSON version of the tweet. API is used to get tweets based on search terms. The tweets are collected and filtered based on keywords.

Here we have filtered based on the keyword "sports".

The final stream is displayed on the console and is given to the localhost awaiting client connection.

WordCount.py is run thus establishing connection to server.

### Input Code:
![](https://github.com/AneeshAnne/BDP/blob/master/lab%202/Documentation/2.PNG)

![](https://github.com/AneeshAnne/BDP/blob/master/lab%202/Documentation/3.PNG)

### Output:
![](https://github.com/AneeshAnne/BDP/blob/master/lab%202/Documentation/4.PNG)

![](https://github.com/AneeshAnne/BDP/blob/master/lab%202/Documentation/5.PNG)

![](https://github.com/AneeshAnne/BDP/blob/master/lab%202/Documentation/6.PNG)

## Task 4:

Graph processing is an important aspect of analysis that applies to a lot of use cases. Fundamentally graph theory and processing are about defining relationships between different nodes and edges. Nodes or vertices are the units while edges define the relationships between nodes. This works great for social network analysis and running algorithms like PageRank to better understand and weigh relationships.

Some business use cases include looking at central people in social networks (identifying who is most popular in a group of friends), ranking the importance of papers in bibliographic networks (which papers are most referenced), and of course ranking web pages.

DATASET LINK : https://www.kaggle.com/stkbailey/nashville-meetup

creating a spark dataframes by importing 'group-edges.csv' and 'meta-groups.csv' dataset.

![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Lab2/Images/1.PNG)

Creating edges and vertices from the datagram. Creating graphs of edges and vertices.

![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Lab2/Images/2.PNG)

### Page rank algorithm:

a) PageRank is a link analysis algorithm and it assigns a numerical weighting to each element of a hyperlinked set of documents, such as the World Wide Web, with the purpose of "measuring" its relative importance within the set. The algorithm may be applied to any collection of entities with reciprocal quotations and references. The numerical weight that it assigns to any given element E is referred to as the PageRank of E and denoted by {\displaystyle PR(E).} PR(E). A PageRank results from a mathematical algorithm based on the webgraph, created by all World Wide Web pages as nodes and hyperlinks as edges.

Here we are performing page rank on 'id', which retrieves the ids and their ranks(probability among all the ids). For each iteration the Probability is updated.

![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Lab2/Images/3.PNG)

![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Lab2/Images/4.PNG)

![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Lab2/Images/5.PNG)

![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Lab2/Images/6.PNG)

![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Lab2/Images/7.PNG)

b) It is one of the powerful techniques in Spark which gives the ranking of each vertices in the graph by determining which vertexes have the most edges.It is a wonderful technique which can be applied on any type of graph within few steps of code.


