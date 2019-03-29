# Complex Types
In this exercise you are going to play with complex types. The `Genre` column is a complex type and you will need to reformat it to count the number of genres in the dataset.

<br/>

1. Count the genres.

   Count the distinct genres in the `movies_df` DataFrame, just like you did for the origins in [Exercise 3](https://github.com/jorisdevrede/pyspark-training/wiki/Training-Exercise-3).

   Note the high number of genres. If you select the `Genre` column and show its contents, you will see that the values are comma separated entries in themselves.

<br/>

2. Convert the Genre column to a list.

   The Genre column contains a single string with commas in it `"genre_1, genre_2"`. You will first need to split this into separate entries, creating a list of genres `["genre_1", "genre_2"]` per row. Convert the Genre column from a string to a list of strings in a new DataFrame named `genres_df`.

   **HINT** The `pyspark.sql.functions` package has just the function to accomplish this.

<br/>

3. Convert the list of genres into separate rows.

   The genres are still difficult to count in the list format that you created in step 2. To fix this you can convert a single row with a list of genres into multiple rows with each one genre. Create a new `single_genres_df` DataFrame that has a separate row for each genre, based on your `genres_df` DataFrame. 

   **HINT** The `pyspark.sql.functions` package has a special function for this too. 

<br/>

4. Count the genres again.

   When you count the distinct genres again in your `single_genres_df` DataFrame you will see that the total number of genres is much less than it was in step 1.

<br/>

<details>
<summary>Bonus (Optional)</summary>
<br/>
After splitting the Genre column on comma's you still get a large amount of genres. When you look at the genres in the single_genres_df DataFrame using the show() function, you will see why this is. Can you split the current values further to get an even better result?
</details>

<br/>


<br/>[Solutions to Exercise 6](https://github.com/jorisdevrede/pyspark-training/wiki/Solutions-Exercise-6)<br/><br/>
