# Cassnadra

## Introduction

Cassandra is the choice when developers need a scalability and high availability for the end user(s). It is an open source and developed Database management system that has the ability to handle very vast data. The data can be distributed over servers; the main importance of the Cassandra is to provide service which has no failure point. Cassandra can operate strongly on multiple data centres which are distributed over the World, along with replication which gives the Cassandra the ability to operate on low latency servers.

## Features

* Best performance
* Fault tolerant
* No Single Point of Failure
* Data replication and can be clustered into multiple data centers.

## In Class Exercise

For this ICP, we have installed cassandra and in order to startup cassandra first we need to navigate to bin folder and then execute the command "sudo ./cassandra". 

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-7/Screen%20Shot%202020-06-29%20at%2010.16.11%20PM.png)

Now in order to connect to the server, and open cassandra shell we will use the command "./cqlsh".

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-7/Screen%20Shot%202020-06-29%20at%2010.22.12%20PM.png)

With the command "create keyspace keyspacename with replication={'class':'SimpleStrategy','replication_factor':1}; " we have created a keyspace. And then to check if the keyspace is created or not we can use the command " DESC KEYSPACE;". To connect to the created keyspace we will use the command "USE keyspacename;" and then we will create a table named 'employee' in this keyspace by executing the command "create table employee(employee_id int PRIMARY KEY, department text, lastname text,years_with_company int, hiredate text, jobtitle text, salary int, managerid int);" and then using the command "copy employee(employee_id, department, lastname, years_with_company, hiredate, jobtitle, salary, managerid) from '/Users/sahithyagadde/Downloads/employee/employee_entries.csv' WITH DELIMITER='|' AND HEADER=TRUE;" we will copy the data from local storage into the table which we have created in the above step.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-7/Screen%20Shot%202020-06-29%20at%2010.22.42%20PM.png)

1. List the empID, ename, jobtitle, and hiredate of employee from the employee table.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-7/Screen%20Shot%202020-06-29%20at%2010.23.24%20PM.png)

2. List the name, salary of the employees who are clerks.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-7/Screen%20Shot%202020-06-29%20at%2010.32.49%20PM.png)

3. List the name, job, salary of every employee joined on ‘february 18,2000’.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-7/Screen%20Shot%202020-06-29%20at%2010.34.39%20PM.png)

4. List name and annual salary of all the employees.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-7/Screen%20Shot%202020-06-29%20at%2010.41.14%20PM.png)

5. Display employees’ names, salary and manager values of those employees whose salary is 45000 from EMP table using SELECT statement.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-7/Screen%20Shot%202020-06-29%20at%2010.43.09%20PM.png)

## Bonus

We have created a new table with the name 'Books' in the same keyspace.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-7/Screen%20Shot%202020-06-30%20at%204.04.58%20PM.png)

1. Display the title and category of the books written by 'Tom Jones'.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-7/Screen%20Shot%202020-06-30%20at%204.05.07%20PM.png)

2. Display the tile, author, category and publisher details of all the books.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-7/Screen%20Shot%202020-06-30%20at%204.07.15%20PM.png)

3. Drop a column 'number_pages' from the table.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-7/Screen%20Shot%202020-06-30%20at%204.10.27%20PM.png)

4. Display the details of all the books published by 'Penguin'.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-7/Screen%20Shot%202020-06-30%20at%204.13.12%20PM.png)

5. Update the published date of a book whose book id is '4'.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-7/Screen%20Shot%202020-06-30%20at%204.16.52%20PM.png)


