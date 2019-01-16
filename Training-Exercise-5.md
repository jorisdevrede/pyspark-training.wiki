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

3. Add the Release Year to remakes_df.

   To supplement the titles of the movies with the release year you can join the remakes_df with the Title and Release Year columns of movies_df using a left join on remakes_df. You can replace the remakes_df with this new combined data.

<br/>

4. Aggregate remakes_df to find the oldest releases.

   This remake_df DataFrame with Title and Release Year can be grouped by title to find the oldest release of each movie.


<br/>

<!--
<br/>[Solutions to Exercise 5](https://github.com/jorisdevrede/pyspark-training/wiki/Solutions-Exercise-5)<br/><br/>
-->