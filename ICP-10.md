# Spark Data frames & SQL

## In Class Exercise:

### Part-1:

1. Import the dataset and create data frames directly on import. 

2. Save data to file.

Here, first we are importing the data from the csv file which is saved in a particular location in our local filesystem and creating a data frame. Then we are saving this to a file in our local file system. 

### Input CSV File:

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-10/Documentation/Screen%20Shot%202020-07-14%20at%201.24.00%20PM.png)

### Code:

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-10/Documentation/Screen%20Shot%202020-07-14%20at%201.23.19%20PM.png)

### Output:

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-10/Documentation/Screen%20Shot%202020-07-14%20at%201.23.34%20PM.png)

3. Check for Duplicate records in the dataset.

### Code:

This is the code to print the name of the country and the number of times the country name is duplicated.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-10/Documentation/Screen%20Shot%202020-07-14%20at%201.38.03%20PM.png)

### Output:

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-10/Documentation/Screen%20Shot%202020-07-14%20at%201.43.32%20PM.png)

4. Apply Union operation on the dataset and order the output by Country Name alphabetically. 

Union() method of the DataFrame is used to merge two DataFrame’s of the same structure/schema. If schemas are not the same it returns an error.

### Code:

This is the code which combines two data frames where the first data frame contains first 5 rows in the dataset and the second data frame contains first 10 rows in the dataset and then the output is ordered by the country name.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-10/Documentation/Screen%20Shot%202020-07-14%20at%201.37.44%20PM.png)

### Output:

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-10/Documentation/Screen%20Shot%202020-07-14%20at%201.43.19%20PM.png)

5. Use Group by Query based on treatment.

groupBy() function is used to collect the identical data into groups on DataFrame/Dataset and perform aggregate functions on the grouped data.

### Code:

This is the code to group the data by treatment and display the count.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-10/Documentation/Screen%20Shot%202020-07-14%20at%202.54.31%20PM.png)

### Output:

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-10/Documentation/Screen%20Shot%202020-07-14%20at%202.55.06%20PM.png)

### Part-2:

1. Apply the basic queries related to Joins and aggregate functions (at least 2).

Aggregate functions operate on a group of rows and calculate a single return value for every group. A join is basically combining 2 or more different data frames to get 1 set of the result based on some criteria.

### Code:

This is the code to return the age of a person who is oldest of all in the dataset and the average age of all persons. And also joining two data frames where the first data frame contains country, age, gender, state and timestamp. Whereas the second data frame contains treatment, family_history, self_employed and timestamp.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-10/Documentation/Screen%20Shot%202020-07-14%20at%201.39.09%20PM.png)

### Output:

This is the output of the aggregate function.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-10/Documentation/Screen%20Shot%202020-07-14%20at%201.43.56%20PM.png)

This is the output for joining two data frames.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-10/Documentation/Screen%20Shot%202020-07-14%20at%201.44.10%20PM.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-10/Documentation/Screen%20Shot%202020-07-14%20at%201.44.57%20PM.png)

2. Write a query to fetch 13th Row in the dataset.

### Code:

This is the code to retrieve the 13th row in the dataset.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-10/Documentation/Screen%20Shot%202020-07-14%20at%201.39.23%20PM.png)

### Output:

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-10/Documentation/Screen%20Shot%202020-07-14%20at%201.45.11%20PM.png)

### Part-3:

1. Write a parse Line method to split the comma-delimited row and create a Data frame.

### Code:

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-10/Documentation/Screen%20Shot%202020-07-14%20at%201.39.42%20PM.png)

### Output:

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-10/Documentation/Screen%20Shot%202020-07-14%20at%201.45.23%20PM.png)