# Apache Spark MLIB

## In Class Exercise

* MLlib is Spark’s scalable machine learning library consisting of common learning algorithms and utilities, including classification, regression, clustering, collaborative filtering, dimensionality reduction, as well as underlying optimization primitives

* As organizations create more diverse and more user-focused data products and services, there is a growing need for machine learning, which can be used to develop personalizations, recommendations, and predictive insights. Traditionally, data scientists are able to solve these problems using familiar and popular tools such as R and Python. But as organizations amass greater volumes and greater varieties of data, data scientists are spending a majority of their time supporting their infrastructure instead of building the models to solve their data problems.

* To help solve this problem, Spark provides a general machine learning library -- MLlib -- that is designed for simplicity, scalability, and easy integration with other tools. With the scalability, language compatibility, and speed of Spark, data scientists can solve and iterate through their data problems faster

### 1.Classification:

This is the screenshot of the dataset which is used in the classification.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-14/Documentation/Screen%20Shot%202020-07-27%20at%2011.55.12%20PM.png)

**a. Naïve Bayes**

In machine learning we are often interested in selecting the best hypothesis (h) given data (d).

In a classification problem, our hypothesis (h) may be the class to assign for a new data instance (d).

One of the easiest ways of selecting the most probable hypothesis given the data that we have that we can use as our prior knowledge about the problem. Bayes’ Theorem provides a way that we can calculate the probability of a hypothesis given our prior knowledge. Bayes’ Theorem is stated as: P(h|d) = (P(d|h) * P(h)) / P(d).

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-14/Documentation/Screen%20Shot%202020-07-27%20at%2011.57.35%20PM.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-14/Documentation/Screen%20Shot%202020-07-28%20at%2012.01.30%20AM.png)

**b.Decision Tree**

A decision tree is a decision support tool that uses a tree-like model of decisions and their possible consequences, including chance event outcomes, resource costs, and utility. It is one way to display an algorithm that only contains conditional control statements.

Decision trees are commonly used in operations research, specifically in decision analysis, to help identify a strategy most likely to reach a goal, but are also a popular tool in machine learning.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-14/Documentation/Screen%20Shot%202020-07-28%20at%2012.02.18%20AM.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-14/Documentation/Screen%20Shot%202020-07-28%20at%2012.04.35%20AM.png)

**c.Random Forest**

Random forests or random decision forests are an ensemble learning method for classification, regression and other tasks that operates by constructing a multitude of decision trees at training time and outputting the class that is the mode of the classes (classification) or mean prediction (regression) of the individual trees.[1][2] Random decision forests correct for decision trees' habit of overfitting to their training set.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-14/Documentation/Screen%20Shot%202020-07-28%20at%2012.05.36%20AM.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-14/Documentation/Screen%20Shot%202020-07-28%20at%2012.06.23%20AM.png)

### 2. Clustering:

**a.K Means**

* k-means clustering is a method of vector quantification, originally from signal processing, that is popular for cluster analysis in data mining.
* k-means clustering aims to partition n observations into k clusters in which each observation belongs to the cluster with the nearest mean, serving as a prototype of the cluster. This results in a partitioning of the data space into Voronoi cells.
* k-Means minimizes within-cluster variances (squared Euclidean distances), but not regular Euclidean distances, which would be the more difficult Weber problem: the mean optimizes squared errors, whereas only the geometric median minimizes Euclidean distances.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-14/Documentation/Screen%20Shot%202020-07-28%20at%2012.10.28%20AM.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-14/Documentation/Screen%20Shot%202020-07-28%20at%2012.11.37%20AM.png)

### 3.Regression:

**a.Linear Regression**

In statistics, linear regression is a linear approach to modeling the relationship between a scalar response (or dependent variable) and one or more explanatory variables (or independent variables). The case of one explanatory variable is called simple linear regression.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-14/Documentation/Screen%20Shot%202020-07-28%20at%2012.06.58%20AM.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-14/Documentation/Screen%20Shot%202020-07-28%20at%2012.07.59%20AM.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-14/Documentation/Screen%20Shot%202020-07-28%20at%2012.08.10%20AM.png)

**b.Logistic Regression**

Logistic regression is a statistical model that in its basic form uses a logistic function to model a binary dependent variable, although many more complex extensions exist. In regression analysis, logistic regression (or logit regression) is estimating the parameters of a logistic model (a form of binary regression).

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-14/Documentation/Screen%20Shot%202020-07-28%20at%2012.08.35%20AM.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/ICP-14/Documentation/Screen%20Shot%202020-07-28%20at%2012.09.42%20AM.png)
