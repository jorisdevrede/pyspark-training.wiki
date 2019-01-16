# Aggregate
In this exercise you are going to give aggregations a try. Using aggregations you can find the oldest version of every movie that was remade at least once.

<br/>

1. Count the appearances of each title.

   By grouping the data on one (or more) column(s) you can get aggregations per [group](https://spark.apache.org/docs/latest/api/python/pyspark.sql.html#pyspark.sql.GroupedData). In this case you need the total of rows per title. Create a new `remakes_df` DataFrame based on the `movies_df` DataFrame that has a Title column and a count column containing the number of times the tile appears.

<br/>

2. Select titles that appear more than once.

   Now that you have the number of appearances per title you can select those that appear more than once. Store the new DataFrame containing only a Title column in the same `remakes_df` variable.

   **HINT** Use `F.col('column_name')` to specify a column in your selection.

<br/>

3. update the remakes_df by joining the Release Year column from the movies_df

<br/>

4. now aggregate remakes_df to find the oldest version

<br/>

<!--
<br/>[Solutions to Exercise 5](https://github.com/jorisdevrede/pyspark-training/wiki/Solutions-Exercise-5)<br/><br/>
-->