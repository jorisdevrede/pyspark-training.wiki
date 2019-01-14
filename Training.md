# Preparation
You can do the exercises of this Pyspark training using the Databricks Community environment. Take the following steps to get started.

<br/>

1. Create an account.

   Go to [https://community.cloud.databricks.com](https://community.cloud.databricks.com) and sign up for a free account. This will give you access to a prepared Spark environment.

<br/>

2. Upload the dataset.

   You can get the dataset for this training [here](https://www.dropbox.com/s/3b8bieckqxbjewv/wiki_movie_plots_deduped.csv?dl=0), or if you have a Kaggle account you can also get it [here](https://www.kaggle.com/jrobischon/wikipedia-movie-plots/home). Upload the `wiki_movie_plots_deduped.csv` file to your Databricks account.

<br/>

3. Create a cluster.

   Create and spin up a cluster in your Databricks account. Instructions can be found [here](https://docs.databricks.com/getting-started/quick-start.html#step-2-create-a-cluster). This cluster is needed to execute the code that you are about to make.

<br/>

4. Create a notebook.

   A notebook is where you can write and organize your code. Look [here](https://docs.databricks.com/getting-started/quick-start.html#step-3-create-a-notebook) for more information.

<br/>


# Exercise 1 - load
This training starts with getting the dataset that you uploaded into Spark so you can use it. 

<br/>

1. Load the dataset as a Spark SQL DataFrame.

   Spark can read different file formats using the `spark.read.load('file_name')` function. There are convenience functions for specific formats like `spark.read.parquet('/path/to/parquet_file')` for loading parquet files. See the description of the [DataFrameReader](http://spark.apache.org/docs/latest/api/python/pyspark.sql.html#pyspark.sql.DataFrameReader) in the Spark Python API for details on how to read the `wiki_movie_plots_deduped.csv` csv file.

   **HINT** the csv file has a header in the first line, uses multiple lines per record and uses a double quote (`"`) as escape character.

   **HINT** location where the file is stored in databricks `/FileStore/tables/wiki_movie_plots_deduped.csv`

<br/>[Solution to Exercise 1](https://github.com/jorisdevrede/pyspark-training/wiki/Solutions---Exercise-1)<br/><br/>

# Exercise 2 - explore
In this second exercise you will explore the data that you loaded into Spark to get a feel for its contents, using general functions that you can perform on a [DataFrame](http://spark.apache.org/docs/latest/api/python/pyspark.sql.html#pyspark.sql.DataFrame).  

<br/>

1. Display the contents of the DataFrame.

   You can tell a [DataFrame](http://spark.apache.org/docs/latest/api/python/pyspark.sql.html#pyspark.sql.DataFrame) to _show_ you its current contents. This function is very valuable and you will use it a lot to see the results of what your are doing. Try the different parameters to see what they do.

<br/>

2. View the definition of the DataFrame.

   Spark will infer the column names and data types when loading the dataset. You can display the columns, the columns and their data type, or even the full schema. Try these three different functions.

<br/>

3. Find the total number of rows in the DataFrame.

   One of the basic checks that you can perform on your DataFrame when you first load it and after you transformed it is to get the total number of rows or _records_. How many rows does the full dataset contain?

<br/>

4. Preview the first line of the DataFrame.

   Another way to view the contents of the DataFrame is to get its first row. The DataFrame has a convenience function just for this. Note that this function actually retrieves the contents of the underlying [RDD](http://spark.apache.org/docs/latest/api/python/pyspark.sql.html#pyspark.sql.DataFrame.rdd).


<br/>[Solutions to Exercise 2](https://github.com/jorisdevrede/pyspark-training/wiki/Solutions-Exercise-2)<br/><br/>


# Exercise 3 - filter
In the third exercise you are going to filter the data in the [DataFrame](http://spark.apache.org/docs/latest/api/python/pyspark.sql.html#pyspark.sql.DataFrame) to find out how many Bollywood movies are created after 1970. You can do this with the following steps.

<br/>

1. since we are as lazy as spark we don't like to type too much, so let's rename the "origin/ethnicity" column to just "origin"

</br>

2. Find out how many origins/ethnicities are in the dataset

   In the previous exercise you found out which column contains the origins of the movies. You can select just this column from the DataFrame, get its unique values and count these.

<br/>

3. View all unique origins/ethnicities in the dataset

<br/>

4. Count the number of Bollywood movies in the dataset <br>
   **HINT** Use the functions module from pyspark.sql to filter import pyspark.sql.functions as F

<br/>

5. Cast the release year column to integer to make it easier to filter on <br>
   **HINT** on the fly casting df = df.withColumn("col_name", F.col("col_name").cast('integer'))

<br/>

6. Count the number of Bollywood movies in the datadat created after 1970<br>
   **HINT** To do multiple selections in one filter action use filter((F.col('col_name') == "value") & (F.col('col_name1') == "value1"))

<br/>

<details>
<summary>Bonus</summary>
It is also possible to create a schema for the DataFrame before importing the data. This way the columns will have the required datatype right away. Create a schema and import the data with that schema.
</details>

<br/>[Solutions to Exercise 3](https://github.com/jorisdevrede/pyspark-training/wiki/Solutions-Exercise-3)<br/><br/>

# Exercise 4 - join
In this next exercise you are going to join two DataFrames. To this you will first create a new DataFrame from scratch and then join it with the movies DataFrame. The goal is to add a score to at least three of your favorite movies.

<br/>

1. Find the titles of the movies you want to score

   First find the exact titles of the movies that you want to score. You can use any of the functions that you learned in the previous exercises, like `select()`, `show()` and `first()`. You can even use the `like()` function which does the same as the SQL equivalent.

<br/>

2. Create a list of Rows with title and score

   To create a DataFrame by hand, you will first need a list of Row objects. Row objects are the basic elements that make up a DataFrame. The Row object is part of the `pyspark.sql` package.

<br/>

3. Create an RDD from your list

   When you have your list of Rows you will first need to create an [RDD](https://spark.apache.org/docs/latest/api/python/pyspark.html#pyspark.RDD) with it as a step up to a DataFrame.

<br/>

4. Create a DataFrame from your RDD

   Now it's time to create your own DataFrame from the RDD. See [toDF()](https://spark.apache.org/docs/latest/api/python/pyspark.sql.html#pyspark.sql.DataFrame) on how to do this.

<br/>

5. Join your score DataFrame with your movies DataFrame.

<details>
<summary>Bonus step (Optional)</summary>

extra opdracht joinen op titel en jaar vanwege remakes 
</details>


<br/>[Solutions to Exercise 4](https://github.com/jorisdevrede/pyspark-training/wiki/Solutions-Exercise-4)<br/><br/>

# Exercise 5 - aggregate
Find the oldest version of every movie that was remade at least once

1. Create a new dataframe called remakes_df that counts the number of appearances of every title in the database

   see [grouped data](https://spark.apache.org/docs/latest/api/python/pyspark.sql.html#pyspark.sql.GroupedData)

<br/>

2. Update the remakes_df by filtering on Titles that appear more than once and select only the titles

<br/>

3. update the remakes_df by joining the Release Year column from the movies_df

<br/>

4. now aggregate remakes_df to find the oldest version

<br/>

<br/>[Solutions to Exercise 4](https://github.com/jorisdevrede/pyspark-training/wiki/Solutions-Exercise-4)<br/><br/>

# Exercise 6 - complex types
Count the number of genres in the dataset
1. Count the disinct genres in the dataset like you did for the origins in exercise 1
2. Create a new dataframe genres_df where you split the genre column so that you get a list of strings per row for the genres instead of a single string
3. Create a new dataframe single_genres_df where you convert the list of genres into separate rows. Note here that the end results will have multiple rows per title if there are multiple genres
4. Now count the distinct genres in the single_genres_df 
 

<details>
<summary>
sum
</summary>
++Hier moet iets komen om de kolom genres om te zetten naar een lijst en deze te exploden zodat je per genre kunt zoeken++
</details>
als je iets tussen <> zet zie het alleen bij edit, misschien interactief de antwoorden erbij gooien?


# Exercise 7 - Machine Learning
 