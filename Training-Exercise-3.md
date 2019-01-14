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
