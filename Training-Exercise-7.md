# User Defined Function (UDF)
Sometimes the standard functions of Spark cannot provide you with what you need to transform your data. That is when User Defined Function can help out. In the last exercise the genres were being a bit of a pain to count, so in this exercise you are going to group the genres the way that you want using a UDF. 

<br/>

1. Create a grouping function.

   Create a Python function named `group_genre` that takes a genre string as its input and returns one of these six main genres as output: `action`, `biography`, `comedy`, `drama`, `thriller`, `other`.

   **HINT** Don't overthink the function logic. A simple `if elif` will do just fine.

<br/>

2. Test the function.

   Run the notebook cell with the grouping function to load it and then manually call the function in a separate notebook cell to test it. Feed it different strings of genres and combination of genres to see if it works as expected.

<br/>

3. Run the function as a UDF.

   When you are happy with your function you can go ahead and define your function as a [UDF](https://spark.apache.org/docs/latest/api/python/pyspark.sql.html#pyspark.sql.functions.udf) with the correct Spark datatype as the return type. Use the UDF to add a new column named `grouped_genre` and count the movies per grouped genre.

<br/>

<details>
<summary>Bonus (Optional)</summary>
<br/>
Now it's time to overthink the group_genre function. Can you optimize the style of the function by replacing the if logic?
</details>

<br/>


<br/>[Solutions to Exercise 7](https://github.com/jorisdevrede/pyspark-training/wiki/Solutions-Exercise-7)<br/><br/>
