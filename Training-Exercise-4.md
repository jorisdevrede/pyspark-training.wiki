# Join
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

   Now it's time to create your own `scores_df` DataFrame from the RDD. See [toDF()](https://spark.apache.org/docs/latest/api/python/pyspark.sql.html#pyspark.sql.DataFrame) on how to do this.

<br/>

5. Join your score DataFrame with your movies DataFrame.

   The new `scores_df` DataFrame and the initial `movies_df` DataFrame can be joined on their Title. Create a left join on the `scores_df` DataFrame, adding all relevant information to your scored movies. 

<br/>

<details>
<summary>Bonus (Optional)</summary>

<br/>

You joined your scores on only on Title, but what if you want to score a Title of a particular Release Year? Go through the steps of this exercise again, only this time, create a scores_df with a Title, Release Year and Score column. When you have created the new scores_df you can join it with the movies_df on both Title and Release Year. 

</details>

<!--
<br/>[Solutions to Exercise 4](https://github.com/jorisdevrede/pyspark-training/wiki/Solutions-Exercise-4)<br/><br/>
-->