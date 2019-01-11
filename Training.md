# Preparation
You can do this Pyspark training using the Databricks Community environment. Perform the following steps to get started.

1. Create an account on [Databricks](https://community.cloud.databricks.com)
2. Upload [dataset](https://www.dropbox.com/s/3b8bieckqxbjewv/wiki_movie_plots_deduped.csv?dl=0)
3. Create and start a [cluster](https://docs.databricks.com/getting-started/quick-start.html#step-2-create-a-cluster)
4. Create a [notebook](https://docs.databricks.com/getting-started/quick-start.html#step-3-create-a-notebook)

or go to the [pyspark training share](https://www.dropbox.com/sh/m0sf2hw3d39va1q/AAAWnrdV--Uu67VUaC2vlMkfa?dl=0) to perform the exercises on a virtualbox machine. 


# Exercise 1 - load
1. Load the dataset
```
movies_df = spark.read.csv( "/FileStore/tables/wiki_movie_plots_deduped.csv", multiLine=True, header=True, escape='"')
```
see: [csv function](http://spark.apache.org/docs/latest/api/python/pyspark.sql.html#pyspark.sql.DataFrameReader.csv)

# Exercise 2 - explore

1. Get a preview of the dataset

see: [Python API](http://spark.apache.org/docs/latest/api/python/pyspark.sql.html)

```
movies_df.show()
```

2. View the datatypes of each column in the dataset
```
movies_df.printSchema()
```

3. Find the number of rows in the table
```
movies_df.count()
```

4. Get the underlying RDD and print the first line
see: [rdd function](http://spark.apache.org/docs/latest/api/python/pyspark.sql.html#pyspark.sql.DataFrame.rdd) and [first function](http://spark.apache.org/docs/latest/api/python/pyspark.html#pyspark.RDD.first)
```
movies_df.rdd.first()
```


# Exercise 3 - filter

1. find out how many Bollywood movies are created after 1970
 a. Find out how many origins/ethnicities are in the dataset
```
movies_df.select(F.col('Origin/Ethnicity')).distinct().count()
```
 b. View all unique origins/ethnicities in the dataset
```
movies_df.select(F.col('Origin/Ethnicity')).distinct().show(24)
```
 c. Count the number of Bollywood movies in the dataset <br>
**HINT Use the functions module from pyspark.sql to filter import pyspark.sql.functions as F**
```
movies_df.filter(F.col("Origin/Ethnicity") == "Bollywood").count()
```
 d. Cast the release year column to integer to make it easier to filter on <br>
**HINT on the fly casting df = df.withColumn("col_name", F.col("col_name").cast('integer'))**
```
movies_df = movies_df.withColumn("Release Year", F.col("Release Year").cast('integer'))
```
 e. Count the number of Bollywood movies in the datadat created after 1970<br>
**HINT To do multiple selections in one filter action use filter((F.col('col_name') == "value") & (F.col('col_name1') == "value1"))**
```
movies_df.filter((F.col("Origin/Ethnicity") == "Bollywood") & (F.col("Release Year") > 1999)).count()
```

# Exercise 4 - join

join()
union()

# Exercise 5 - aggregate
1. Find the oldest version of every movie that was remade at least once<br>
a. Create a new dataframe called remakes_df that counts the number of appearances of every title in the database
```
remakes_df = movies_df.groupBy("Title").count()
```
see [grouped data](https://spark.apache.org/docs/latest/api/python/pyspark.sql.html#pyspark.sql.GroupedData)<br>
b. Update the remakes_df by filtering on Titles that appear more than once and select only the titles
```
remakes_df = remakes_df.filter(F.col("Title") > 1).select("Title")
```
c. update the remakes_df by joining the Release Year column from the movies_df
```
remakes_df = remakes_df.join(movies_df.select(F.col("Release Year"), F.col("Title")), "Title", "left")
```
d. now aggregate remakes_df to find the oldest version
```
remakes_df.groupBy(F.col("Title")).min("Release Year").show()
```

# Exercise 6 - edit
<Hier moet iets komen om de kolom genres om te zetten naar een lijst en deze te exploden zodat je per genre kunt zoeken>
als je iets tussen <> zet zie het alleen bij edit, misschien interactief de antwoorden erbij gooien?

# Exercise 7 - Machine Learning
 