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

First, we will enter the MySQL shell using the commands "sudo service mysqld start" and "mysql -uroot -pcloudera". Then we should create a database using the command "create database databasename;" and for using the database we have just created we will use the command "use databasename;." Now we can create a table and insert values into the table using the commands create table "tablename(columnname1, columnname2);" and "insert into tablename values(column1 value1, column2 value1);"

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-5/Documentation/Screen%20Shot%202020-06-22%20at%207.47.17%20PM.png)

Using the command "sqoop import --connect jdbc:mysql://localhost/databasename --username root --password cloudera--table tablename --m 1" we will import table from DBMS to HDFS.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-5/Documentation/Screen%20Shot%202020-06-22%20at%207.48.59%20PM.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-5/Documentation/Screen%20Shot%202020-06-22%20at%207.49.33%20PM.png)

Now in order to display the table which is imported in the above step, we will use the command "hadoop fs -cat tablename/*".

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-5/Documentation/Screen%20Shot%202020-06-22%20at%207.50.15%20PM.png)

In order to export a table from HDFS to DBMS first we will create an empty table in MySQL with the name tablename1 and then using the command "sqoop export --connect jdbc:mysql://localhost/databasename --username root --password cloudera --table tablename1 --export-dir tablename/part-m-00000"

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-5/Documentation/Screen%20Shot%202020-06-22%20at%207.53.47%20PM.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-5/Documentation/Screen%20Shot%202020-06-22%20at%207.53.28%20PM.png)

By using the command "Select * from tablename1" we can view the data which is exported from HDFS and stored in the empty table which we have created in the previous step.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-5/Documentation/Screen%20Shot%202020-06-22%20at%207.54.15%20PM.png)

2. Create Hive Tables through HQL Script, Use Sqoop to export tables from hive to Relational Database.

First using the command "sudo hive" we will open the hive shell and then, we will create a table in hive using the command " Create table tablename2 (columnname1, columnname2) row format delimited fields terminated by ',' lines terminated by '\n' stored as textfile;" and then we will load data which we have imported into HDFS in the previous steps into this table using the command "load data inpath '/user/cloudera/tablename' into table tablename2;"

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-5/Documentation/Screen%20Shot%202020-06-22%20at%207.58.33%20PM.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-5/Documentation/Screen%20Shot%202020-06-22%20at%207.59.27%20PM.png)

Now in order to export the table from hive to RDBMS first we will create an empty table in MySQL with the name tablename3 and then we will use the command "sqoop export --connect jdbc:mysql://localhost/databasename --username root --password cloudera --table tablename3 --export-dir/user/hive/warehouse/tablename2 -m 1;" to export data from Hive to RDBMS

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-5/Documentation/Screen%20Shot%202020-06-22%20at%208.00.00%20PM.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-5/Documentation/Screen%20Shot%202020-06-22%20at%208.00.26%20PM.png)

This is the screenshot of the data which is exported from hive and stored in an empty table in the Database.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-5/Documentation/Screen%20Shot%202020-06-22%20at%208.00.51%20PM.png)

3. Choose one of the given dataset. Then create a table in SQL and import it into Hive and then write queries to perform word count, statistics and identifying pattern on the selected dataset.

Here, first we are creating a table in database with the name tablename4 and only one column data which is of type Character and then we are loading the dataset into this table using the command "load data local infile 'filepath' into table tablename4;"

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-5/Documentation/Screen%20Shot%202020-06-22%20at%208.01.52%20PM.png)

Now using the command " sqoop import --connect jdbc:mysql://localhost/databasename --username root --password cloudera --table tablename4 -m 1 --hive-import --create-hive-table;" we will import the table from Database to Hive;

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-5/Documentation/Screen%20Shot%202020-06-22%20at%208.07.09%20PM.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-5/Documentation/Screen%20Shot%202020-06-22%20at%208.05.47%20PM.png)

By executing the following command in hive shell, "analyze table tablename4 compute statistics;" we will get the statistics of the table.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-5/Documentation/Screen%20Shot%202020-06-22%20at%208.08.53%20PM.png)

Now in order to perform WordCount on the dataset we will use the command " Select word,count(1) as count from( select explode(split(column name,'//s')) as word from tablename4) template group by word order by word;" 

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-5/Documentation/Screen%20Shot%202020-06-22%20at%208.09.56%20PM.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-5/Documentation/Screen%20Shot%202020-06-22%20at%208.10.56%20PM.png)

The Command which we have used for identifying pattern is "Select * from tablename4 where data like '%ed.%' limit 10;"

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-5/Documentation/Screen%20Shot%202020-06-22%20at%208.12.15%20PM.png)