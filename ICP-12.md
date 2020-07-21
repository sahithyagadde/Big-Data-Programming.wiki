# Graph Frames and GraphX

## In Class Exercise

First Run below command for Scala

Spark-shell -–packages graphframes:graphframes:0.8.0-spark2.4-s_2.11

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-12/Documentation/1.png)

1. Import the dataset as a csv file and create data frames directly on import than create graph out of the data frame created.

Here we are importing the two datasets stations.csv and trips.csv and we are also creating dataframes directly.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-12/Documentation/2.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-12/Documentation/3.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-12/Documentation/4.png)

2. Concatenate chunks into list & convert to DataFrame

In this code we are concatinating two columns longitude and latitude of the station dataset.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-12/Documentation/12.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-12/Documentation/13.png)

3. Remove duplicates

Here in order to remove the duplicate data we are using the distinct function on the dockcount column of the station dataset. The distinct function here retrives the unique values for the particular column id and removes the duplicates present in the column. And by using DropDuplicates function we are removing the duplicates in the two dataframes.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-12/Documentation/5.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-12/Documentation/6.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-12/Documentation/7.png)

4. Name Columns

6. Create vertices

7. Show some vertices

8. Show some edges

We are renaming the columns in both the datasets. From below code we can see that the column 'name' of the station data is renamed to 'id' and from the trips table the columns 'start station' and 'end station' are renamed into 'src' and 'dest'. We are also creating vertices to the station dataset and edges to the trips dataset.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-12/Documentation/8.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-12/Documentation/9.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-12/Documentation/10.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-12/Documentation/11.png)

5. Output DataFrame

In this code we are displaying the Data Frames.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-12/Documentation/14.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-12/Documentation/15.png)

9.Vertex in-Degree

Here we are writing the code to display the in-degree in descending order with a limit 5.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-12/Documentation/16.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-12/Documentation/17.png)

10.Vertex out-Degree

Here we are writing the code to display the out-degree in descending order with a limit 5.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-12/Documentation/18.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-12/Documentation/19.png)

11.Apply the motif findings.

This code is for finding the motif. 

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-12/Documentation/20.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-12/Documentation/21.png)

12.Apply Stateful Queries. 

This code is to find the motif by carrying state along the path.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-12/Documentation/22.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-12/Documentation/23.png)

13.Subgraphs with a condition.

This is the code to retrieve all the data which has trip duration greater than 932.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-12/Documentation/24.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-12/Documentation/25.png)

Bonus

1.Vertex degree

This is the code to print the top 5 vertex degrees of the graph frame.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-12/Documentation/26.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-12/Documentation/27.png)

2.What are the most common destinations in the dataset from location to location?

This is the code to display the top 10 most common destinations.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-12/Documentation/28.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-12/Documentation/29.png)

3. What is the station with the highest ratio of in degrees but fewest out degrees. As in, what station acts as almost a pure trip sink. A station where trips end at but rarely start from.

This is the code to print the stations which have the highest ratio of in degrees but a very few out degrees.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-12/Documentation/30.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-12/Documentation/31.png)

4.Save graphs generated to a file.

In this the created graphs are saved into the csv file in a specified location.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-12/Documentation/32.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-12/Documentation/33.png)









