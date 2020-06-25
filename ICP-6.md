# Big Data Programming

# ICP 6

## In Class Exercise

1. Execute any 5 queries on the film dataset. 
* Keyword matching
* Wildcard matching
* Proximity matching
* Range searches
* Fuzzy logic

### Configuration

First we will create a config file with a predefined template using the command " solrctlconfig --create logs_config predefinedTemplate -p immutable=false " where logs_config is the name of the config file. Then we will generate a template of the  instance directory in the config file which we have created using the command "solrctl instancedir --generate $HOME/logs_config " and we will create a collection using "solrctl collection --create logNew2 -c logs_config" where logNew2 is the name of the collection. Then we will generate another instance directory for creating a schema config using the command "solrctl instancedir --generate  /tmp/films" and now we should edit the schema config file. With the command "gedit /tmp/films/conf/schema.xml" we can open the file schema.xml and add new fields. Now using the command "solrctl instancedir --create films /tmp/films" we will push a copy of the instance directory from the local file system to the solrcloud. And then we will create a new collection "solrctl collection --create films ". And now if we make any further changes to the schema.xml file we can reload the collection using the command "solrctlcollection --reload films".

The following are the corresponding screenshots.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-6/Documentation/Screen%20Shot%202020-06-25%20at%203.41.14%20PM.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-6/Documentation/Screen%20Shot%202020-06-25%20at%204.59.31%20PM.png)

This is the screenshot of the schema file where we have added fields related to films dataset.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-6/Documentation/Screen%20Shot%202020-06-24%20at%206.49.40%20PM.png)

This is the screenshot of solr webpage where we can add data to the collection. 

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-6/Documentation/Screen%20Shot%202020-06-24%20at%207.51.52%20PM.png)

i. Keyword Matching

This type of search is used when we want to search for a specific keyword in a field.

A query to display all the movies which belongs to the genre 'Musical'. 

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-6/Documentation/Screen%20Shot%202020-06-24%20at%208.18.56%20PM.png)

A query to display all the movies which are directed by 'Michael Davis'.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-6/Documentation/Screen%20Shot%202020-06-24%20at%208.21.23%20PM.png)

ii. Wildcard Matching

This type of search is used when we want to search for any word that starts with a specified set of letters in a field.

A query to display all the movie names which start with 'The'.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-6/Documentation/Screen%20Shot%202020-06-24%20at%2011.12.42%20PM.png)

iii. Proximity Matching

Proximity Matching is used when we want to find the words or letters that are within a specific distance from one other. 

A query to display all the names of the movies which contains words 'and', 'of' within a distance 4 from each other.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-6/Documentation/Screen%20Shot%202020-06-24%20at%2011.16.15%20PM.png)

iv. Range Searches

Range Queries allows one to match documents whose field(s) values are between the lower and upper bound specified by the Range Query. Range Queries can be inclusive or exclusive of the upper and lower bounds. Sorting is done lexicographically.

A query to display the movies which are released in between 2005-04-24 and 2006-11-30.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-6/Documentation/Screen%20Shot%202020-06-24%20at%208.11.42%20PM.png)

v. Fuzzy logic

Fuzzy searches discover terms that are similar to a specified term without necessarily being an exact match. 

A query to display the names of the movies which contain words rhyming to the word 'Band'.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-6/Documentation/Screen%20Shot%202020-06-24%20at%2011.24.19%20PM.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-6/Documentation/Screen%20Shot%202020-06-24%20at%2011.24.36%20PM.png)

2. Execute any 5 queries on the books dataset. 

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-6/Documentation/Screen%20Shot%202020-06-24%20at%2011.43.32%20PM.png)

i.

Query to display all the books written by the author 'George R.R. Martin'.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-6/Documentation/Screen%20Shot%202020-06-24%20at%2011.45.25%20PM.png)

ii.

Query to display all the books which are of the genre science fiction but not fantasy.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-6/Documentation/Screen%20Shot%202020-06-24%20at%2011.52.41%20PM.png)

iii.

Query to display all the names of the books which contains words 'a' and 'of'.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-6/Documentation/Screen%20Shot%202020-06-24%20at%2011.57.45%20PM.png)

iv.

Query to display all the books which are in the price range 5.99$ to 6.99$.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-6/Documentation/Screen%20Shot%202020-06-24%20at%2011.50.24%20PM.png)

v.

Query to display the author of the book 'Game of Thrones'.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-6/Documentation/Screen%20Shot%202020-06-24%20at%2011.59.09%20PM.png)

vi.

Query to display the names of the series starting with 'the' or 'The'.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-6/Documentation/Screen%20Shot%202020-06-25%20at%2012.16.54%20AM.png)













