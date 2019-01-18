# Filter
In the third exercise you are going to filter the data in the [DataFrame](http://spark.apache.org/docs/latest/api/python/pyspark.sql.html#pyspark.sql.DataFrame) to find out how many Bollywood movies are created after 1970. You can do this with the following steps.

<br/>

1. Rename the 'Origin/Ethnicity' column to 'Origin'.

   Since we are as lazy as Spark we don't want to type more than necessary, so let's rename the 'Origin/Ethnicity' column in de `movies_df` DataFrame to just 'Origin'. You can use the same function for this as you did with the 'Plot' column in [Exercise 2](https://github.com/jorisdevrede/pyspark-training/wiki/Training-Exercise-2).

<br/>

2. Count the Origins in the DataFrame.

   In the previous step you renamed the 'Origins/Ethnicity' column. To count how many different origins there are in the dataset you can select just this column from the DataFrame, get its unique values and count these.

<br/>

3. View the unique Origins.

   Now that you know that the list of unique origins is not that large your can display it in total to view its contents.

<br/>

4. Count the number of Bollywood movies.

   One of the origins is Bollywood. Filter the DataFrame to just these Bollywood movies and count how many there are.

   **HINT** Use the functions module from pyspark.sql to filter using <br/>`import pyspark.sql.functions as F`

<br/>

5. Cast the release year column to integer.

   Next you can filter the Bollywood movies you found by a certain year, but to do that the `Release Year` will need to be converted to integers instead of the strings that Spark created for you.

   **HINT** on the fly casting `df = df.withColumn("col_name", F.col("col_name").cast('integer'))`

<br/>

6. Count the number of Bollywood movies released after 1970.

   In the last step you prepared your data for a range filter. Use this to select only the Bollywood movies that were released after 1970 and count the result.

   **HINT** To do multiple selections in one filter action use `filter((F.col('col_name') == "value") & (F.col('col_name1') == "value1"))`

<br/>

<details>
<summary>Bonus (Optional)</summary>

<br/>

It is also possible to create a schema and use this to load the data into your DataFrame. This way the columns of the DataFrame will have the required datatype right away. Create a schema and import the data with that schema.

**HINT** You will need the `StructField`, `StructType`, `StringType` and `IntegerType` classes from the `spark.sql.types` package to create your schema.

</details>

<!--
<br/>[Solutions to Exercise 3](https://github.com/jorisdevrede/pyspark-training/wiki/Solutions-Exercise-3)<br/><br/>
-->