# GraphX & Graph Frame

GraphFrames is a package for Apache Spark which provides DataFrame-based Graphs. It provides high-level APIs in Scala, Java, and Python. It aims to provide both the functionality of GraphX and extended functionality taking advantage of Spark DataFrames. This extended functionality includes motif finding, DataFrame-based serialization, and highly expressive graph queries.

## In Class Exercise:

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-13/Documentation/1.png)

1.Import the dataset as a csv file and create data frames directly on import than create graph out of the data frame created.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-13/Documentation/2.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-13/Documentation/3.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-13/Documentation/4.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-13/Documentation/5.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-13/Documentation/6.png)

2.Triangle Count.

Triangle count do compute the number of triangles passing through each vertex. The algorithm for the triangle cout is as follows:

* First, Computes set of neighbors for each vertex
* For each edge it computes intersection of sets and sends the count to both vertices.
* Then Compute the sum at each vertex and then we divide by two since each triangle is counted twice. In this below code we have used trianglecount.run() to remove if any duplicates or any self edges are there.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-13/Documentation/7.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-13/Documentation/8.png)

3.Find Shortest Paths w.r.t. Landmarks.

Shortest path algorithms are usually greedy in nature. at the first step calculate the distance between current node to next node. move the pointer with weight added to all neighbor nodes. keep doing the same until the result node is arrived. having sum of values between all nodes, we should be able to find out shortest of all paths until the last node is met.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-13/Documentation/9.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-13/Documentation/10.png)

4.Apply Page Rank algorithm on the dataset.

Page rank algorithm is the algorithm used by google search to rank weights in their search engines and this is named after larry page. PageRank works by counting the number and quality of links to a page to determine a rough estimate of how important is the website.In this below code we run the page rank until convergence to tolerance and then displaying the final results.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-13/Documentation/11.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-13/Documentation/12.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-13/Documentation/13.png)

5.Save graphs generated to a file.

In this below code the created graphs are saved into the csv files 

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-13/Documentation/14.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-13/Documentation/15.png)

### Bonus:

1.Apply Label Propagation Algorithm.

It is a semi-supervised algorithm that assigns labels to previously unlabeled data points. That is what we call as Label Propagation. Initially, a (generally small) subset of the data points has labels. Afterwards, those labels propagate to further unlabeled points throughout the algorithm.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-13/Documentation/16.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-13/Documentation/17.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-13/Documentation/17.1.png)

2.Apply BFS algorithm.

Breadth-first search is an algorithm for traversing tree or graph data structures and it starts at the tree root, and explores all of the neighbor nodes at the present depth prior to moving on to the nodes at the next depth level. The below code in which we have executed the bfs tree on the id column.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-13/Documentation/18.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-13/Documentation/19.png)
