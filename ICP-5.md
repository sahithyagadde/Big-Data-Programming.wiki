# Big Data Programming
# ICP 5

## Sqoop

* Designed for efficiently transferring bulk data between Hadoop and structured data stores such as relational databases Sqoop imports data from external structured databases into HDFS or related data stores like Hive.
* Sqoop can also used to export from Hadoop to external structured databases.
* Sqoop works with relational databases such as : Teradata, Oracle, MySQL, PostgreSQL and etc..
* It provides scalable processing environment for structured and unstructured data.
* Sqoop act like ETL tool used to copy data between HDFS and SQL databases.

## In- Class Exercise:

1. Create table in MySQL and Import into HDFS through Sqoop and Export table from HDFS to MySQL.

First, we will enter the MySQL shell using the commands sudo service mysqld start and mysql -uroot -pcloudera. Then we should create a database using the command create database databasename; and for using the database we have just created we will use the command use databasename;. Now we can create a table and insert values into the table using the commands create table tablename(columnname1, columnname2); and insert into tablename values(column1 value1, column2 value1);

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-5/Documentation/Screen%20Shot%202020-06-22%20at%207.47.17%20PM.png)

Using the import command we will import table from DBMS to HDFS.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-5/Documentation/Screen%20Shot%202020-06-22%20at%207.48.59%20PM.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-5/Documentation/Screen%20Shot%202020-06-22%20at%207.49.33%20PM.png)