# Explore
In this second exercise you will explore the data that you loaded into Spark to get a feel for its contents, using general functions that you can perform on the `movies_df` [DataFrame](http://spark.apache.org/docs/latest/api/python/pyspark.sql.html#pyspark.sql.DataFrame).  

<br/>

1. Display the contents of the DataFrame.

   You can tell a [DataFrame](http://spark.apache.org/docs/latest/api/python/pyspark.sql.html#pyspark.sql.DataFrame) to _show_ you its current contents. This function is very valuable and you will use it a lot to see the results of what your are doing. Try the different parameters to see what they do.

<br/>

2. View the definition of the DataFrame.

   Spark will infer the column names and data types when loading the dataset. You can display the columns, the columns and their data type, or even the full schema. Try these three different functions.

<br/>

3. Rename the plot column

   As you might have noticed, the name of the last column is 'Plot\r', not all functions display this name properly, so let's rename this column to 'Plot'. Write your new DataFrame to the same `movies_df` variable.


<br/>

4. Find the total number of rows in the DataFrame.

   One of the basic checks that you can perform on your DataFrame when you first load it and after you transformed it is to get the total number of rows or _records_. How many rows does the full dataset contain?

<br/>

5. Preview the first line of the DataFrame.

   Another way to view the contents of the DataFrame is to get its first row. The DataFrame has a convenience function just for this. Note that this function actually retrieves the contents of the underlying [RDD](http://spark.apache.org/docs/latest/api/python/pyspark.sql.html#pyspark.sql.DataFrame.rdd).

<!--
<br/>[Solutions to Exercise 2](https://github.com/jorisdevrede/pyspark-training/wiki/Solutions-Exercise-2)<br/><br/>
-->